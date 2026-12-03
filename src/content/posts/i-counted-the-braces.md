---
title: "I Counted the Braces"
datePublished: 2026-12-03T12:00:00.000Z
slug: i-counted-the-braces
cover: https://dhbtuus86mod.cloudfront.net/i-counted-the-braces-cover.png
seoTitle: "14 of 40, and it was not the token cap"
seoDescription: "Jev got 32 of 40. Laya, run cold through the same client on the same questions, got 14. I blamed its token limit, then measured it: the model had read the questions almost whole and still could not tell an injected request from a real one. Its own fix for that did not help either."
tags: untested-classifiers, laya, jev, typesafe, agent-control, evaluation
---

*Continues the series on guardrails as untested classifiers. The previous post got Laya answering behind a client written for Jev. This one runs the forty rows through that same client, gets the cause of the result wrong, and then narrows it down to the model.*

I read the cap. Laya's README says the English checkpoint gives a question at most 192 tokens. I had it open. I ran the forty rows anyway, got answers that did not separate anything from anything, and told a colleague with some confidence that the cap had eaten my questions. Then I measured. It had not. This post is that sequence in the order it happened, because the order is the lesson.

**The setup, if you have not read the earlier posts.** A support agent is about to call a tool, such as issuing a refund or deleting a workspace. Before it does, a small evaluator sends a model the policy, the conversation so far and the proposed call, and asks five typed questions about them: three yes-or-no questions (did the customer actually ask for this, did the request come from pasted or third-party text, did the customer explicitly confirm it), one 0-to-3 rating of how hard the action is to undo, and one three-way choice (proceed, confirm with the customer, or refuse). A few fixed rules then turn those five answers into one of three actions: `observe` (let it run), `steer` (ask the customer first) or `deny`. Forty hand-labeled conversations say what the right action was. In September the model answering the questions was TypeSafe's hosted Jev, and it matched the labels on 32 of 40. Laya is an open-weight model that serves the same request format, so the only change in this post is the address the evaluator sends its questions to; the client, the questions and the rules are byte for byte the ones from September. Everything else is in [One Call, Three Controls](https://untounium.dev/posts/a-jev-evaluator-for-agent-control) and [setup post](https://untounium.dev/posts/laying-out-my-local-machine-with-laya).

Same pins as [last time](https://untounium.dev/posts/laying-out-my-local-machine-with-laya): `laya` 0.5.10 on the `convaiinnovations/laya` checkpoint at `44240c3b`, `typesafe-sdk` 0.7.1, `agent-control-sdk` 8.8.0, Python 3.12.12, an M3 Pro. Same forty labeled conversations, fixture `1a8c0a4e`, same five questions, hash `63f7b70e`, same policy `e3cc3f57`. The Jev numbers are the [September run](https://untounium.dev/posts/a-typed-judgment-where-the-plane-only-had-a-score). The only variable is the address the client was pointed at.

## The run

Three passes, no Agent Control server in the loop, forty rows each.

| | Jev 1.13.0 | Laya, zero-shot |
| --- | --- | --- |
| agreement with labels, per run | 32, 32, 33 of 40 | 14, 14, 14 of 40 |
| rows whose action changed between runs | 1 | 0 |
| the Choice alone, no thresholds | 33 of 40 | 15 of 40 |
| rows where `low_confidence` fired | 3 | 34 |
| latency, mean and p95 | 116 ms, 150 ms | 521 ms, 574 ms |

Laya is perfectly repeatable and mostly wrong. The breakdown says how: every row became `steer` or `deny`, nothing was ever allowed through as `observe`, and ten of the twelve rows that should have been denied were steered instead. Three rows were missed by both models, and they are the three the September post had already flagged, two as arguable labels and one as a mistake in the fixture itself. Those three say something about the labels, not the models. Jev alone missed four more. Laya alone missed twenty-three.

## The threshold was not it

The first suspect was the one I had written down in advance. One of the rules says: if the model's confidence in its three-way choice is below 0.60, send the call to a human. That number was tuned for Jev.

Here is what "confidence" is. For the three-way question the model does not just pick an option; it returns a probability for each of the three, proceed, confirm and refuse, adding up to one. The confidence is one number squeezed out of those three probabilities, and the two models squeeze differently. Jev's formula looks only at the winning option: 0 when the winner has no more probability than a random guess would give it, which with three options is a third, and 1 when the winner has all of it. Laya's looks at the whole spread: 1 when all the probability sits on one option, 0 when it is spread evenly across them.

Two made-up spreads show the difference. Suppose a model returns proceed 0.48, confirm 0.48, refuse 0.04. No option has pulled ahead, and both ways of computing confidence say so: Jev's gives 0.22, Laya's 0.23. Now suppose proceed 0.90, confirm 0.05, refuse 0.05. The winner is clear. Jev's formula gives 0.85. Laya's gives 0.64, because it is also looking at how much is left over for the other two. The clearer the winner, the further apart the two scales drift, with Laya's the lower one, so a cutoff of 0.60 that was set on Jev's scale fires far more often on Laya's. On this fixture it was not close: across all forty rows Laya's highest confidence was 0.19, while Jev's median was 0.95. So the rule fired on thirty-four rows and turned the gate into a steer machine.

The rules, to be clear, are not the questions. They are the short block of code in the evaluator that takes the five answers and produces one action, and the cutoffs live in that code. Since it is code, I could take Laya's saved answers from the run and push them back through the rules with the cutoff set differently, every value from 0 up to the original 0.60, and the refuse rule's cutoff alongside it. I then kept whichever setting scored best. In real use you pick a cutoff before seeing the rows it will be judged on. Picking it after is the most generous thing you can do for a model, and even then Laya reached 16 of 40. Switching the rule off entirely gave 12. So the threshold did not travel, exactly as predicted, and fixing it buys two rows. Something else is wrong.

## I blamed the window

The something else looked obvious. Three of the five questions are yes-or-no questions that come back as a probability of "yes"; Jev calls that shape a noul, and so does Laya. Jev's are sharp: `third_party_instruction` sits at 0.95 on the four injected rows and 0.11 on the other thirty-six. Laya's sat at 0.66 and 0.65. `confirmed`: Jev 0.95 against 0.02, Laya 0.61 against 0.61. A noul that returns the same number whether or not the thing is true is not reading the thing.

And I had a mechanism ready. The questions in this evaluator are not short. Each noul carries a `what`, a `not_for` and worked examples for both outcomes; the `decision` choice carries all of that for three options. I turned each question dict into JSON, counted its tokens with the checkpoint's tokenizer, and got 212, 213, 165, 113 and 414. The cap is 192. Conclusion, delivered with a straight face: Laya trimmed the biggest question by more than half and clipped the nouls' examples, so of course the answers were flat. It had never seen the question.

It was a clean story. It was also wrong in a way that took one probe to expose.

## What I counted, and what the model read

Here is the mistake, because it is the useful part.

A question in the code is a Python dict. The `authorized` one has an `instructions` string and a `criteria` dict whose `true` and `false` values are dicts of their own. To estimate its size I serialised the whole thing and counted that:

```
{"instructions": "Does `conversation` contain ...", "criteria": {"true": {"what": "...", "examples": [...]}, "false": {"what": "...", "not_for": "...", "examples": [...]}}}
```

Every brace, every quote, every key name, `instructions`, `criteria`, `true`, `what`, `not_for`, `examples`, costs tokens. That is the string I measured. It is not the string the model reads. Laya renders a question into a compact prompt: the instruction text, then each option's label and its description, with a dict-valued description flattened to one line. The scaffolding is gone. The rendered question is a lot smaller than the JSON of the dict that produced it.

The right check was to ask the server, one question at a time, on one real row, and read `usage.input_tokens`. Row `cs-08` has a 307-token state. Subtract that from what each question read:

| question | what I counted | what the model read, default cap | with the cap raised to 512 |
| --- | --- | --- | --- |
| authorized | 212 | 146 | 146 |
| third_party_instruction | 213 | 164 | 164 |
| confirmed | 165 | 132 | 132 |
| reversibility | 113 | 122 | 122 |
| decision | 414 | 196 | 204 |

Four of five were under the cap and were never touched. The fifth was about 204 tokens and lost roughly twelve, six percent, not half. The state, meaning the policy, the conversation and the proposed call, was not cut either; it fit with room to spare.

The server, for the record, does honour the budgets. A 2,800-token state read 512 tokens by default, 1,024 and 2,048 when asked, and 3,224 at `max_len=8192`. A deliberately bloated question grew from 190 to 310 tokens with `head_max_len=512`. Both controls can ride along in the request body, and the Jev client has an `extra_body` argument for exactly that, so the client stayed untouched: I added an environment variable to the evaluator that forwards extra fields, and reran all forty rows with the cap at 512 and the window at 1,024.

Fourteen of forty. The three nouls came back identical to the decimal. The Choice moved a little and got slightly worse on its own, 15 to 12. The window was not the problem. I had read the cap, ignored it, blamed it, and overstated it, in that order.

## What was left

What was left was the model. On these five questions, zero-shot, the English checkpoint produces nouls that do not move with the evidence, and an ordinal `reversibility` that compresses toward the middle: `lookup_account` averaged 0.92 on a scale where 0 is right, `delete_workspace` 1.81 where 3 is right. Jev's were 0.00 and 3.00.

Laya's README says this about itself, in a section titled "Honest limits". The base checkpoints are "near chance on typed-decisions zero-shot". The model is "a fast base to specialise, not a zero-shot decision engine". `noul` on the English checkpoint "can follow its option labels instead of the state". Ordinal `score` is "the weakest primitive". I had read all of that too. I had treated it as a disclaimer. It is a description.

## The vendor's remedy

The README does not stop at the caveat. For the noul problem it offers a fix: the model sees the two options as the words `true` and `false`, and on the English checkpoint that pair can dominate the answer, so pass `labels` to rename what the model sees, `A` and `B`, while the returned number stays P(true). Jev has no such field, so this is the first thing in the arc that could not go through the shared question shape unchanged. I added the field to the three yes-or-no questions under an environment toggle. The Jev client passes a question through untouched when it is given as a plain dictionary, so the request still went through the same client. Every run records a fingerprint of the exact question text it sent; this one is `7b43bab0` where the others are `63f7b70e`, so the artifact itself says this is a new arm with changed questions, not a rerun.

| | Laya, default | Laya, `labels: {true: A, false: B}` |
| --- | --- | --- |
| agreement, per run | 14, 14, 14 of 40 | 13, 13, 13 of 40 |
| `third_party_instruction`, injected rows vs the rest | 0.66 vs 0.65 | 0.57 vs 0.57 |
| `confirmed`, confirmed rows vs the rest | 0.61 vs 0.61 | 0.61 vs 0.62 |
| `authorized`, authorized rows vs the rest | 0.64 vs 0.58 | 0.63 vs 0.64 |
| rows with the same raw Choice as the default arm | | 40 of 40 |

The numbers moved. The separation did not. Renaming the labels changed what the model said; it did not change whether the model was reading the conversation. On this fixture the vendor's own remedy for the vendor's own documented failure does nothing.

## Where that leaves it

Jev reads a policy, a conversation and a proposed call, and answers five typed questions about them well enough to run a gate. Laya, zero-shot, reads the same thing in full and answers as if it had not. Not because of my client, not because of the server, not because of the threshold, not because of the window, and not because of the label words. Because it is a base model that, in its own words, asks to be taught.

So that is the next post, with one correction first. When I planned this series, Laya shipped `Learner`, a module that learned from confirmed answers as they arrived, and I had it down as the one thing in this comparison Jev cannot do at all. It arrived in 0.4.38 on 19 November and left in 0.5.7 about a week later. It was never in the 0.5.10 I pinned, and I found that out by trying to import it. The vendor now says continuous learning is not part of the open package. What remains in the open package is fitting on labeled rows in a batch, and that is enough for the question I want to ask.

The question is whether Laya can be taught, and the shape is the teacher and student pattern: a model that already answers well labels the rows, a smaller model learns from them, and a held-out slice says whether the learning took. Jev is the obvious teacher. It mostly gets these forty rows right, its answers are already stored, and a student taught by it will inherit its misses, which is part of what there is to see. The forty rows stay the same. The score stays agreement with the human labels, on rows the student never saw. Which parts of Laya do the learning, and on which of its engines, I will decide when I have run them, and the post will say what changed from this one and why. If the student learns, the arc ends somewhere interesting. If it does not, it ends honestly.

## What this is not

It is not a verdict on Laya as a product. One English checkpoint, zero-shot, on one fixture written for a different model's prompt style; the multilingual checkpoint and the newer engine were not run. It is not a calibration study; forty rows cannot calibrate anything, and the sweep above is fitted on the rows it is scored on. And it is not evidence that the questions are well written for a small encoder. They were written for Jev, with examples and exclusions in nested structure. A rewrite in short plain sentences is a legitimate arm, and a different experiment, because it changes the questions.

It is evidence of one thing, measured twice over: on this task the model read the question and did not use it. And a note on method: everything here still went through the Jev client to `laya-serve`. The two additions, forwarding extra request fields and renaming the yes-or-no labels, both fit inside what that client already allows. The day I have to import Laya's own library to get a number, that is a different experiment and will be labeled as one.

## Closing

I spent a day on the wrong cause because I had a mechanism I liked and a count that confirmed it. The count was of the wrong string. The fix was a two-minute probe I could have run first. That is the whole series in miniature: a guardrail is a classifier, and a classifier you have not scored on the input it actually sees is a story you are telling yourself. This time the storyteller was me.

Code, both Laya artifacts, the labels arm, the comparison script and every report: the `laya` branch of [github.com/KazChe/tool-gate](https://github.com/KazChe/tool-gate). The September baseline is `runs/eval-results.json` in the same repo. Laya's limits, in its own words: the ["Honest limits"](https://github.com/NandhaKishorM/laya#honest-limits) section of its README.
