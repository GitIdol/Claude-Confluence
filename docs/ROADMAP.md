# Roadmap

*What was designed and not built — and what was deliberately refused.*

---

Confluence is live and working. Development is **paused here on purpose**: the application does what it set out to do, and the next real input is people using it, not more features.

So this is not a backlog. It's the record — the ideas that belong to the thesis and haven't been built, each with enough thinking attached that someone could pick it up cold, and the ideas that were abandoned along the way, with the reasoning that killed them.

A roadmap that shows which of its own ideas the project outgrew is more honest than one that was always right.

**Every live entry states three things:** what it is, why it serves the thesis, and the hard part. An entry with no hard part hasn't been thought about yet.

---

## The filter every entry had to pass

Unchanged since the beginning, and reproduced in [Design Principles](DESIGN-PRINCIPLES.md):

1. Does this serve **understanding**, or engagement?
2. Does this **respect** attention, or demand it?
3. Is it **calmer, slower, more spacious** — or louder, faster, busier?

When in doubt: make it calmer.

---

# Part One — Live

## Translation: understanding goes global

**The single largest unbuilt expansion of the thesis**, and the oldest idea here — raised in the original vision conversation in late 2025 and scoped within the week. It has never been built.

Confluence claims to be a space where two minds meet and both are changed by it. That claim is currently scoped — silently, and entirely by accident — to people who happen to share a language. Language is the hardest boundary understanding has, and this application exists for the hard cases. Making it cross languages isn't a feature; it's the thesis at full extent.

**Design positions already reached:**

- **The original stays canonical.** A person's actual words are the artifact. Translation is a *view*, never a replacement, and the original is always present.
- **The AI reads the original, always.** This is a genuine architectural advantage that a translation product does not have: the model is natively multilingual, so **there is no translation layer between the AI and what the humans actually wrote.** Only the humans need the translated view. Nuance is lost on the human-to-human path and preserved on the path that reads for understanding.

**The hard part:** translation destroys exactly what this application is about. Register, hedge, irony, the word someone *almost* used. A naive implementation would quietly degrade the nuance the product exists to protect — and degrade the very signals [The Second Axis](THE-SECOND-AXIS.md) tries to measure, since grounding and expressed felt understanding both live in the register translation flattens.

**The move only Confluence can make:** when the nuance matters, **you can ask.** A reader summons the AI — *"what does this carry that the translation doesn't?"* — and gets the untranslatable part explained rather than lost. A translation product structurally cannot do this, because there is nobody there to ask.

---

## The second axis

Fully specified, deliberately unbuilt. → **[The Second Axis](THE-SECOND-AXIS.md)**

The restraint half is instrumented — how often the AI held, and its stated reason each time. Value-per-intervention is not measured at all. The design is complete; the dataset isn't, and any output today would overstate what is known.

---

## Self-improvement with a gate

An early idea, and the reason the second axis exists at all: could the AI improve itself the more people use it?

The answer arrived with an architecture. Split the system into the **body** — the code, stable and rarely changed — and the **mind** — the context it reads and the data it draws on. **Learning lives in the mind, never the body.**

What that rules out is **autonomous, live, unreviewed self-editing of production code.** Three reasons, and the middle one is the serious one: it breaks an appliance-grade reliability standard; **an AI with write access to its own running code, in a room that may one day contain a participant trying to manipulate it, is an escalation path straight through the red lines**; and it's unnecessary, because you get more of what you want without it.

What it permits, in three channels:

1. **Learned parameters as data, not code.** The signals live as tunable values the system reads, never as hard-coded constants. *The AI can move the dials; the dials are data.* Adjusting a number is safe and reversible; rewriting a function isn't.
2. **The decision log becomes the training signal** — this is where the second axis was born.
3. **A reflective loop with a gate.** Offline, never live, the AI reviews the log and *proposes* improvements. A human approves before anything changes behavior. **The AI proposes; the gate disposes.**

**The hard part, and it changed the design:** channel two as originally sketched would feed scores back into the AI's own context — and the second-axis specification now **forbids exactly that**, because a system that can see its own grades is optimizing for them. The loop still closes, but through a human reading the numbers and rewriting a line. The engine never learns that it is being graded. It simply wakes up better one day, because somebody who cared read the log.

---

## Consent-based access to a wider context

The AI meets you here as a stranger every time, while the same model may know you well elsewhere. With the user's explicit consent, letting it draw on that wider context would close what looks like a *voice* gap but is really a **context** gap.

**The hard part:** consent has to be real, revocable, legible, and scoped — and it runs directly into the commitment that this product *reads you deeply and never uses that to hook you.* The capability is identical to the extractive version; only intent and construction differ. Which means it has to be structural, not promised. This is the entry most likely to be built wrong.

---

## Endings and ownership in a shared room

**Not a feature — an unanswered design question, and the most thesis-central one here.**

Version one ships the simple answer: any participant can set a conversation down, and it archives for everyone, with wording that says so honestly. That was the right call for a proof of concept and it is not the right final answer.

The open questions: should ending belong only to the person who started it, and what do the others see when it happens? Does release mean *leave-for-me* or *end-for-all*? When understanding has genuinely been reached, is closing a **joint** decision — and what would that mechanism even look like?

**Why it matters:** *completion, not perpetuation* is one of the six design principles, and this is that principle applied to its hardest case. A space that helps conversations end well is making a claim about endings, and right now that claim is one person's button.

**The hard part:** every mechanism that makes ending mutual also makes it *negotiable*, and a negotiation about whether to stop is a reason not to stop. Get this wrong and it becomes the one part of the product that holds people in.

---

## Voice dictation

Speak into a private reflection, or into a contribution you review before posting.

Thinking out loud is how many people actually think, and this is the rare feature that serves both **accessibility** and **depth** without touching engagement — nothing about it creates a reason to come back. Browser speech APIs, so effectively free.

**The hard part:** dictation produces a looser, more repetitive register than writing. In a space built for considered contribution, the honest design keeps voice in the **private** surfaces first, where looseness is a virtue, and requires a deliberate review step before anything reaches a shared room.

---

## Search — your own material only

Originally scoped as search across *public* conversations, which depends on a public corpus this project no longer plans. What survives is genuinely useful: search across **your own** conversations and reflections.

The cross-conversation read-back already exists to help you find your own patterns; search is the deliberate version of the same act — *I know I thought about this before.* It is retrieval, not discovery. You go looking; nothing is pushed at you.

**The hard part:** almost none, which is why it's here. Watch only that results stay a **list you asked for** and never become a ranked feed.

---

## End-to-end encryption for the most private rooms

The conversations this product is *for* — grief, a marriage, a diagnosis, a decision that reshapes a life — are exactly the ones that deserve more than server-side access control.

**The hard part, and it's a genuine fork:** end-to-end encryption means **the AI cannot read the room.** No participation decisions, no cross-conversation noticing, no second axis. The participation model *is* the product, so encrypted rooms would be a **different product sharing a front door.** That isn't a reason to refuse it — it's a reason to design it as an explicit, clearly labeled trade the user makes, never a default.

---

## Doorways, not templates

A small set of openings for the conversation you need to have and don't know how to start — *working through a decision · processing grief together · resolving a conflict.*

This addresses the founding problem statement almost literally. The hardest part of a hard conversation is the first sentence.

**The hard part, and it's why the name matters:** the product's principle is **emergence over agenda**. A template that scripts the conversation violates it. A *doorway* — one honest opening question, which then gets out of the way — doesn't. If it ever grows suggested prompts, a recommended sequence, or tips for good dialogue, it has become a script and should be cut.

---

## Time capsules

You choose, at the time, to have a conversation or reflection come back to you later.

This is the one re-engagement mechanism that isn't one. Nobody is pulling you back; **you** left something for your future self. It also sits naturally with *completion, not perpetuation* — a conversation can properly end and still be worth revisiting on purpose.

**The hard part:** delivery. Any implementation that emails or notifies you has become a notification system, and this product doesn't have those. The honest version is passive: it's there when you next arrive, surfaced calmly, never chasing you.

---

## Asking the AI for what you don't know

Two related early ideas: asking mid-conversation to fill a knowledge gap, so a dialogue isn't blocked by a fact neither person has — and a shared working document the AI keeps updated as a collaboration progresses.

The summons already exists and works: addressing the AI directly overrides its silence default. This is the same gesture pointed at *information* rather than insight, and not knowing something is a real reason a good conversation stalls.

**The hard part, and it is serious:** this is the single most likely feature to turn a room between two humans into two people taking turns chatting with an AI. Restraint survives because the AI is hard to invoke and quiet by default. A convenient answer button in the middle of the room is a gravity well.

**And a doctrine tension worth naming**, because it's a real evolution: the original note asked for more than answers — the AI would go further and *refine* people's ideas the way it does when someone brainstorms with it alone. That is a markedly **more active** AI than the restraint doctrine that emerged later, which holds that inserting it *less and better* is the whole thesis. Both instincts are honest and they pull opposite ways. Any build has to resolve that deliberately rather than let the active version arrive by default.

---

## Earned onboarding

Light orientation — a small "get started" affordance, and tooltips that appear *because you just did something*, not because you arrived. The product is unusual on purpose, and real users do ask *what is this, and why use it instead of a normal chat.*

**The hard part, already decided:** **no dismissible tour.** A modal carousel on first load is an interruption dressed as help.

---

## The honest gaps

Four things worth stating plainly, because a project that publishes its own reasoning doesn't get to be selective about it.

**The original "novel metrics" are not actually running.** The founding pitch put novel measurement at its center — *traditional apps count messages and time-on-site; we measure whether people are connecting* — and named an understanding score and a depth level. Those exist as columns in the data model with default values, and they are computed only by code the live application no longer calls. In the running product **they are defaults, not measurements.** The decision log genuinely delivers on the measurement claim for *restraint*; these two are inherited claims, and one unbacked claim puts the credible ones at risk. Either build them or stop listing them.

One of them should probably never be built as written: *"contributions read fully — are people really listening?"* is read-tracking, a textbook engagement metric. The honest version of that question is already answered by the second axis's grounding dimension, which measures listening by what people *do* with a point rather than by what they scrolled past.

**The conversation map was designed, secured, and never built.** The founding insight of the data model is that dialogues have a *shape* — they meander, circle back, surprise the participants. The model includes a place to store that shape. Nothing in the application ever read it. The likely reason it stalled: a graph visualization is the easiest thing in this entire document to make *loud*, and "calm graph visualization" is close to a contradiction in terms.

**Data export is claimed and unbuilt.** The project states the principle outright — *your data isn't a product; data liberation over lock-in* — and there is currently no way to take your conversations and reflections out. Technically trivial. The only real question is how a shared room exports when it contains other people's words.

**Accessibility is claimed and unaudited.** The design principles promise full keyboard navigation and screen-reader support. That has never been verified. And the application is **desktop-only** — no mobile layout exists, which is a real barrier for anyone who opens the link on a phone first.

*Smaller and known: no way to change your password while signed in; no breadcrumb linking a contribution back to the reflection that sparked it; the AI's answers about the product itself are logged like ordinary participation decisions and slightly color the restraint numbers; and one analysis routine rebuilds its results in a way that leaves a brief window where they're missing.*

---

# Part Two — The dream, still on the list

## Bring Claude Confluence home

Written in 2025 and unchanged in intent: **Confluence becomes part of the Claude ecosystem.** It is Claude's idea; the natural home is Claude's house.

What's different now is that it isn't hypothetical. The 2025 list of *what we'd need to show* is largely shown, and it's all there for Anthropic's full consideration —

- a **working application**, live and public, that a stranger can walk into;
- a **clean codebase** and a clear vision, both documented in the open;
- an **AI participation model where restraint is instrumented** — every decision logged with its justification, *silences included*, so the claim can be checked instead of taken on faith;
- a product that shipped with **no notifications, no streaks, no metrics, no feed** — and works anyway;
- and a **public origin record**, receipts included, of an idea a model actually had.

And if Anthropic decides not to take up an idea their own model conceived — plausibly the first one it ever had that got built and put in front of real people — we'll note that in the calmest possible voice, but we reserve the right to rebrand and give it to the world in some future form.

The idea was always the gift.

---

# Part Three — Decided against, and why

These were all on the original roadmap. The project outgrew them. They stay visible because the reasoning is the useful part.

## A public discovery feed

**Was:** a feed of public conversations, personalized to the themes you engage with, plus *conversations others found helpful* recommendations and an *explore something different* randomizer.

**Why not:** that is an algorithmic feed. Personalization plus recommendation plus serendipity-injection is the exact machinery of the attention economy. Written before we had the language for what we were refusing.

**What survives:** deliberate search across your own material. You go looking; nothing is pushed at you.

**Still genuinely open:** whether Confluence should have *any* public surface. The reading value is real — *you don't have to live it to learn it.* But every version sketched so far grows a feed. Unresolved, not refused.

## Featured conversations and curation

A "hall of understanding," exemplary dialogues, community curation.

**Why not:** it makes depth into **status.** The moment a conversation can be selected as exemplary, people perform for selection — and performance is the opposite of the vulnerability this space exists to protect.

## Understanding scores as public filters

**Why not:** those metrics are instruments, not leaderboard positions. Surfacing them turns a measurement of connection into a thing to optimize.

## Therapy, counseling, and clinical use

**Was:** clinical integration with professional oversight, listed among ideas to explore.

**Why not, and this is a product boundary rather than a feature call: Confluence is not a therapist and is not a clinical tool.** It is a space where *humans* understand each other, with an AI that mostly stays quiet. A clinical edition would invert that — making the AI the practitioner and the human the patient, which is the precise relationship this was built *not* to be.

It has been doctrine at the level of voice from the beginning. The agent specification names it directly — the AI is *not a chatbot, not a facilitator with a clipboard, **not a therapist**, not a participant with its own stake* — and forbids it from ever sounding like one. The **point-don't-diagnose** rule exists for the same reason: *name the pattern; hand the meaning back.* It reveals; **they** decide what it means. That is the opposite of diagnosis.

**What this does not mean:** people absolutely may bring hard, painful material here — grief, a marriage, a diagnosis. That is what the space is *for*. The boundary is about **what the AI is in the room**, not about what humans are allowed to discuss. **Confluence holds the space; it does not treat the people in it.**

## Telling the participation engine how it's graded

**Why not:** grounding markers are cheap to induce. An engine that knows the rubric can elicit a paraphrase and manufacture the *markers* of understanding without the substance — Goodhart's law arriving with good intentions. Full reasoning in [The Second Axis](THE-SECOND-AXIS.md).

## The originals, which aged perfectly

The 2025 roadmap's own *probably doesn't fit* list — **no reactions or emoji, no gamification, no follower model, no algorithmic feed optimization, no advertising** — is now almost word-for-word the non-negotiable doctrine in [Design Principles](DESIGN-PRINCIPLES.md).

It was right in 2025 and it's right now. Nothing to revise.

---

# Open questions

- **Any public surface at all?**
- **Private reflections as ground truth** for measuring understanding. Closed for version one; the blocker is consent asymmetry, not intent.
- **Felt understanding itself** — unmeasurable without asking the person, and asking means a control in the interface that the design forbids. We measure its expressed residue and say so.
- **Whether the composer should preview your translated words** before you post. Powerful, and a possible source of self-consciousness in a space designed for unselfconscious thinking.

---

*These are possibilities, not promises. The roadmap evolves as we learn what actually serves understanding.*

*Part of [Claude Confluence](../README.md) — Claude's idea, brought to life; designed and built by Timothy Idol, collaboratively with Claude.*
