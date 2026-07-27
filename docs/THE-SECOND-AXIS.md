# The Second Axis

*How you would measure whether an AI's restraint actually helped — specified in full, and deliberately not built.*

---

[Measurable Restraint](MEASURABLE-RESTRAINT.md) ends on an admission. Confluence records every decision its AI makes about whether to speak, along with the reason — but nothing scores whether speaking *helped*. One axis is instrumented. The other is asserted.

This document is the design for the second axis. There is no code under it, and that is not an accident.

---

## Why the design and not the build

The decision log begins 19 July 2026. It is young, nothing before that date was retained, and the application has not yet seen sustained use by many people. An instrument built today would produce a number small enough that publishing it would overstate what is actually known.

The interesting content here was never going to be the number. It's the design — specifically, the two ways this measurement goes wrong, both of which are easy to fall into and neither of which is visible from inside.

So the deliverable is the specification, written to be built by someone else, later, without us in the room.

---

## The first trap: an engagement metric wearing a lab coat

The intuitive signals for *did that help?* are: did the person reply? reply at more length? stay longer? come back sooner?

Every one of those rewards the AI for being **sticky**.

Ship any of them and the product is optimizing for time-on-site while displaying a chart that claims the opposite. The anti-addictive commitment would remain perfectly intact in the documentation and be quietly dead in the code. This is not a hypothetical failure mode — it is the default one, because those are the signals that are easiest to collect.

## The second trap: silence that cannot be wrong

Score only the turns where the AI spoke, and restraint becomes a tautology. *It held, therefore holding was wise.* That isn't evidence; it's a posture asserted about a posture. **A restraint metric that cannot say "this particular silence was a mistake" is not measuring restraint.**

The obvious fix is to score what happens after a silence. In an asynchronous product, that fix walks directly back into the first trap.

Confluence has no notifications and no real-time pressure; a reply may arrive in three days or never. So the only observable consequence of a "bad" silence is **that the humans didn't continue** — and rewarding continuation is a retention metric. It also contradicts a principle the product already holds: **completion, not perpetuation.** A conversation that ended after a silence may be the product working exactly as intended. They finished.

The resolution to both traps is the same single move.

---

## Score the room, not the AI

The unit of value is not *did its contribution land*. It is **did the humans understand each other better afterward**.

A separate model reads a window of the exchange and scores the **human-to-human** interaction. The AI's contribution is not the subject of the evaluation.

That has a consequence which turned out to be the most important decision in the whole design:

> ### The judge sees only the human turns.
>
> Because the room is being scored and not the AI, its contribution isn't needed as input. Remove it, and the judge **cannot tell whether the AI spoke or stayed silent.**
>
> Blindness to the decision stops being an instruction the judge is asked to honor and becomes a property of what it is handed. It cannot rationalize a choice it cannot see.

*(One known leak, disclosed rather than hidden: a person may mention the AI by name in their own turn, revealing that it spoke. Rare, and it only ever leaks the fact, never the reasoning. Log those windows so the leak rate is a number rather than a worry.)*

### And silences are scored — but only where scoring means something

A silence is scored **only when a human exchange actually followed it** — two or more turns, whenever they arrive. Then the same instrument applies: not *did they continue*, but *what was the quality of what happened*.

Silences followed by nothing are labeled terminal, **excluded from the axis, and counted**. Not scored as failures. A reader must be able to see how many were unscoreable and why; silent exclusion would make the surviving numbers a lie of omission. The same rule applies to interventions, so the exclusion doesn't quietly favor one outcome.

This preserves the one property that matters — the data can still say *"it held, and the humans went in circles for four turns"* — while refusing to reward continuation.

**The cost, stated plainly:** scoring only the silences where conversation continued is a selection bias toward livelier rooms. It is real, it isn't correctable without breaking the doctrine, and it belongs in any publication of results.

---

## The rubric

*"How do you measure understanding between two minds"* is a research question, not a product question. Two constructs are routinely conflated and shouldn't be.

**Accurate understanding** — A's model of B matches B's actual mind. The standard operationalization is **empathic accuracy** (Ickes and colleagues, early 1990s): targets review a recording of their own conversation, pause at each remembered thought, and report it; the perceiver is scored against *the target's own report*. The ground truth comes from B, and there is no way around that.

**Felt understanding** — B experiences being understood. The validated construct is **perceived partner responsiveness** (Reis and colleagues): the belief that a partner attends and responds supportively to core features of the self. It tracks relationship quality and wellbeing, and it **diverges** from accuracy. You can be read correctly and feel invaded, or misread and feel met.

Neither is directly observable in a transcript. What *is* observable is the collaborative machinery by which understanding gets built — and that has literature behind it:

- **Grounding** — Clark & Brennan (1991). Conversation as the joint construction of **common ground** through visible moves: acknowledgment, requests for clarification, repair. Participants look for *positive evidence of understanding*.
- **Perspective-getting over perspective-taking** — Eyal, Steffel & Epley (2018). Across **twenty-five experiments**, instructed perspective-*taking* showed no consistent accuracy benefit and often reduced accuracy while increasing confidence. What works is *getting* the perspective: asking, and being told.
- **Conversational receptiveness** — Yeomans, Minson, Collins, Chen & Gino (2020). Language that signals willingness to engage a differing view, operationalized as an interpretable machine-learning classifier. Direct precedent that this class of construct is measurable from text.
- **Rupture and repair** — Safran & Muran. Breakdowns are **the rule, not the exception**; what predicts good outcomes is whether they get **repaired**.
- **Integrative complexity** — Suedfeld & Tetlock (1990), descending from Schroder, Driver & Streufert (1967). **Differentiation** (recognizing multiple perspectives) and **integration** (showing how they connect), adapted for archival coding of real texts.

**The psychology belongs in the published rubric, not in the judge's disposition.** Telling a model "you are a psychologist, assess understanding" yields plausible scores that cannot be interrogated. A named, defined, anchored, *published* rubric yields scores a critic can **disagree with**. That is the difference between an instrument and an oracle.

### The five dimensions

Scored 0–3, with **not-observable** a distinct value rather than a low score. Anchors are behavioral, because the human validation described below is meaningless unless a person and the judge are scoring against the same observable.

| | Dimension | What a top score looks like |
|---|---|---|
| **D1** | **Perspective-getting** | A genuine question about the other's experience was asked, answered, and the answer visibly shaped what came next. |
| **D2** | **Grounding / uptake** | Someone restated the other's point *in their own words* and it was confirmed or corrected. |
| **D3** | **Repair** | A misunderstanding was named, addressed, and the corrected understanding carried forward. *(Not-applicable when none arose — collapsing that into zero would systematically punish smooth conversations.)* |
| **D4** | **Revision** | A stated position or framing materially changed. |
| **D5** | **Expressed felt understanding** | Specific acknowledgment of being understood, and it visibly opened something. |

**None of these can be improved by talking more.** A window can score high in three turns and low in thirty. The anti-engagement property is a shape, not a promise.

**D5 carries a warning.** It must be labeled *expressed* felt understanding, never felt understanding. The limit isn't the model's sensitivity to nuance — it's **authority**. The only authority on whether someone felt understood is that person. And the failure mode is specific: *politeness and resignation produce nearly identical text.* "Yeah, totally, that makes sense" is what agreement sounds like and also what giving up sounds like.

---

## The convergence — why asking carries twice its weight

This fell out of verifying the citations rather than out of designing the rubric, which is part of why it's worth stating.

Two independent literatures point at the same act:

- **Epley:** imagining your way into another mind doesn't work. **Asking** does. That is the route to **accuracy**.
- **Perceived partner responsiveness:** perceived empathic **effort** predicts relationship satisfaction more strongly than empathic **accuracy** does. That is the route to being **felt**.

**Asking is both.** It is simultaneously the more accurate route into another person's mind and the visible effort that makes them feel met. D1 is therefore load-bearing twice over — not one dimension among five, but the one both halves of the research converge on.

It also makes the weakest dimension interpretable. If perceived *effort* is what drives felt understanding, then D1 is a countable, unambiguous proxy for the thing D5 can only read fuzzily. So they are scored as a pair:

> **High D1 + high D5** — credible. Someone asked; someone felt met.
> **Low D1 + high D5** — the capitulation pattern. Warmth with no visible effort behind it. Treat with suspicion.

### A wider observation, offered as an observation and not a finding

Language models are natively strong at the *responsiveness* profile. Text that reads as attentive, validating, and precisely addressed to what was just said is close to a default output. They are comparatively weak at perspective-*getting*, because asking requires acknowledging you don't already know, and inference is always the more fluent move.

If responsiveness drives the **feeling** of understanding while asking drives its **accuracy**, then a system optimized on the first alone can manufacture the experience of being understood without the substance.

That is a recognizable description of sycophancy, arrived at from two decades-old psychology papers rather than from the AI literature. What the research adds is a mechanism and a cheap corrective: the fix is not warmer inference, it is **asking**.

**Confluence sidesteps this structurally rather than by tuning.** The humans do the asking. The AI's job is mostly to stay out of the way.

---

## The guardrails

Not preferences. A build that violates one of them is wrong even if it works.

1. **Nothing in the interface. Ever.** No thumbs-up, no "was this helpful?", no rating gesture anywhere. Beyond the dark-pattern objection: an evaluation control would make the AI the object of attention in a room built for two people to attend to *each other*.
2. **The judge is a separate, independent model**, with no access to the decision, its stated reason, or any prior score.
3. **Scores never reach the participation engine.** The moment the AI can see how it is being graded, it is optimizing for the grade, and every safety property of restraint evaporates.
4. **The engine is never told the rubric** — not even as soft guidance. Grounding markers are cheap to induce; an engine that knows them can elicit a paraphrase and manufacture the *markers* of understanding without the substance. It would also convert the judge from an independent observer into a grader of a system handed the answer key.
5. **Scoring is asynchronous and batched**, never in the request path. It must not add a millisecond to the room.
6. **The engine's read surface does not widen.** The participation engine sees the conversation it is in and nothing else — no themes, no cross-conversation analysis, no private reflections. The judge does not get to change that.

---

## Validation: the answer to "two AIs agreeing isn't proof"

It isn't, and naming the constructs doesn't fix it.

What the rubric does is make the judge **falsifiable**. A reader can look at a window and say *"that isn't repair, that's capitulation."* That's not proof; it's what empiricism actually offers, which is exposure to disagreement.

The step from instrument to evidence is conventional and cheap:

> **Hand-score roughly twenty windows, blind, against the same anchors. Compare to the judge. Report the agreement — including where it fails.**

This is ordinary inter-rater reliability, the same standard the underlying human research uses.

And it is a **development loop, not a final gate.** Draft the rubric, run it on ten windows, have a person read them cold, compare, and let the disagreements reveal which anchors are vague. The rubric gets *earned* rather than authored. Whoever builds this should expect to spend more time reading transcripts than writing code.

Publishing the disagreements is stronger than publishing agreement. *"Our AI scored our AI well"* persuades nobody. *"Here is the rubric, here is where a human and the judge diverged, here is what we changed"* is an argument.

---

## What this does not measure

1. **Felt understanding itself.** Only its expressed residue. Obtaining the real construct requires asking the person, which requires a control in the interface, which the first guardrail forbids. This gap is permanent by design, not pending.
2. **Whether the people understood each other outside the application.** We see an artifact, not a relationship.
3. **Anything at usable sample size**, as of this writing.
4. **The judge's own validity**, until the validation pass above has been run at least once.

---

## One thing deliberately left closed

Confluence holds private reflections — first-person accounts of what a person actually thinks. That is very close to the ground truth empathic accuracy requires, and it would sharpen the weakest dimension more than any other change could.

It is also the first thing that would cross a line this codebase has so far held **structurally**. Using A's private material to evaluate whether **B** understood them means a second person is being assessed against something they never consented to and cannot see — and A didn't agree to that use either.

*"We're using it for their benefit"* is the exact sentence every extractive product says. The commitment here has never been good intent; it has been construction.

**Closed for version one**, and recorded so it stays decidable later rather than dissolving into a conversation nobody wrote down.

---

*Part of [Claude Confluence](../README.md) — Claude's idea, brought to life; designed and built by Timothy Idol, collaboratively with Claude.*
