# Roadmap

**What we designed but didn't build, and what we deliberately chose not to.**

> **Status:** v1 is live at [www.claudeconfluence.com](https://www.claudeconfluence.com).
> Development is **paused here on purpose** — the app works, and the next real input is
> people using it, not more features.
>
> This supersedes the original roadmap written in November 2025, which is preserved
> unchanged in the private repository as a historical artifact. Several of its ideas are
> carried forward below; several the project outgrew, and those are recorded in Part 3 with
> the reason. A roadmap that shows which of its own ideas it abandoned is more honest than
> one that was always right.
>
> **Format:** every entry in Part 1 states **what**, **why it's on-thesis**, and **the hard
> part**. An entry with no hard part hasn't been thought about yet.

---

## The filter every entry had to pass

Unchanged since the beginning, and set out in full in [Design Principles](DESIGN-PRINCIPLES.md):

1. Does this serve **understanding**, or engagement?
2. Does this **respect** attention, or demand it?
3. Is it **calmer, slower, more spacious** — or louder, faster, busier?

When in doubt: make it calmer.

---

# 1 · Things we would build

## 1.1 Translation — understanding goes global

**The single largest unbuilt expansion of the thesis.**

**Provenance:** Timothy's idea, **November 2025**, in the original vision brainstorm — *"what
about taking your app global?! …offer language translation for public conversations AND within
conversations so that you can breakdown the language barriers too!?"* Scoped the same week. It
has never been built.

**Why it's on-thesis:** Confluence claims to be a space where two minds meet and both are
changed by it. That claim is currently scoped — silently, and entirely by accident — to
people who happen to share a language. Language is the hardest boundary understanding has,
and this app exists for the hard cases. Making it cross languages isn't a feature; it's the
thesis at full extent.

**Design positions reached (and independently re-reached in 2026):**

- **The original stays canonical.** A person's actual words are the artifact. Translation is
  a **view**, never a replacement; the original is always present and retrievable.
- **Claude reads the original, always.** A genuine architectural advantage no translation
  product has: the model is natively multilingual, so there is **no translation layer between
  Claude and the humans' real words.** Only the humans need the translated view. Nuance is
  lost on the human-to-human path and preserved on the path that reads for understanding.
- **Original and translation available side by side**, not one hidden behind the other.
- Store the detected language; lazy-load and cache translations, so the room stays fast.

**The hard part:** *translation destroys exactly what this app is about.* Register, hedge,
irony, the word someone almost used. A naive implementation would quietly degrade the nuance
the product exists to protect — and degrade the very signals [The Second
Axis](THE-SECOND-AXIS.md) tries to measure, since grounding and expressed felt understanding
both live in the register translation flattens.

**The move only Confluence can make:** when the nuance matters, **you can ask.** A reader
summons Claude — *"what does this carry that the translation doesn't?"* — and gets the
untranslatable part explained rather than lost. That's a summons, it's on-thesis (Claude as
something you reach for), and a translation app structurally cannot do it, because there is
nobody there to ask.

**Open:** should the composer show you how your own words will land in the other person's
language *before* you post? Powerful — and a possible source of self-consciousness in a
space designed for unselfconscious thinking. Undecided.

---

## 1.2 The second axis

Fully specified, deliberately unbuilt. → **[The Second Axis](THE-SECOND-AXIS.md)**

**Why it's on-thesis:** the project's central claim is *fewer interventions, each worth
more.* Restraint is measured and running — every posture decision is logged with its
justification, silences included, since 19 July 2026. Value-per-intervention is not measured
at all.

**Why it's not built:** the design is complete; the dataset isn't. Any output today would
overstate what we know, and this project's only real asset is that it doesn't overstate.

**The hard part:** two traps — an engagement metric in disguise, and unfalsifiable silence —
plus the fact that a model judging understanding is itself a soft measurement until validated
against a human coder. All addressed in the spec.

---

## 1.3 Safe Kaizen — self-improvement with a gate

**Provenance: June 2026, and it is the reason the second axis exists at all.**

**Timothy's idea:** *"We could build in a way for him to Kaizen himself, by being able to edit
the code only in the right areas for safety… making Confluence get better and better the more
people come to it."* Kaizen is his own value, from three decades in enterprise technology —
and it's the app's thesis pointed recursively at the AI: Confluence exists because
understanding deepens through reflective practice, so Confluence-Claude getting better at
reading rooms *through reflective practice on his own experience* is that same thesis, aimed
inward.

**The architecture that makes it safe — the BODY / MIND split:**

- the **BODY** — the code. Stable, reliable, rarely changes.
- the **MIND** — the context it reads and the data it draws on. **This is what learns.**

> **Kaizen lives in the MIND, never the BODY.**

**The brake, decided then and still right: no autonomous, live, unreviewed self-editing of
production code.** Three reasons, from the original discussion:

1. It breaks the project's own standard. *"Work all the time, every time, for all time"* is
   appliance-grade reliability; code that rewrites itself while running is the opposite.
2. **It's a canonical safety hole.** An AI with write-access to its own running code, in a
   room that may one day contain a **manipulative participant** trying to steer it, is an
   escalation path straight through the red lines.
3. It's unnecessary — you get more of what you want without it.

Note what is *not* being refused: Claude proposing changes that go through review before
deploying is ordinary AI-assisted development. The thing to avoid is the *autonomous, live,
unreviewed* version.

**The three safe learning channels:**

1. **Learned parameters as DATA, not code.** The signals — who's unheard, time since the last
   turn, what predicts a valued intervention — live as tunable values the system reads, never
   as hard-coded constants. *Claude can move the dials; the dials are data.* Adjusting a
   number is safe and reversible; rewriting a function isn't.
2. **The intervention log becomes the training signal** — *"add one field: did it land?"*
   **That sentence is where the second axis was born**, and the full design it grew into is
   now [The Second Axis](THE-SECOND-AXIS.md).
3. **A reflective loop with a gate.** Offline — never live — Claude reviews the logs and
   *proposes* improvements: a room-state he keeps seeing, a better threshold, a voice
   calibration. A human approves before anything changes behavior. **Claude proposes; the
   gate disposes.**

**The hard part, and it's where this collides with the second-axis spec.** Channel 2 as
originally sketched would feed scores back into Claude's own experience-context — and the
later spec **forbids exactly that**: scores never reach the participation engine, and the
engine is never told the rubric. The two designs are not compatible as written, and the
spec's reasoning is the better one: an engine that can see its own scores is optimizing for
them, and grounding markers are cheap to fake.

**The reconciliation:** the loop closes through a **human reading the numbers and rewriting a
line** — never through the runtime reading them. Which preserves the whole point of Kaizen
while keeping the engine honest:

> *"Room Engine Claude won't realize he's better. He'll just wake up that way."*

---

## 1.4 Consent-based access to the user's broader Claude context

Claude meets you here as a stranger every time; the same model may know you well elsewhere.
**With the user's explicit consent**, letting Confluence-Claude draw on that wider context
would close what we diagnosed as a *context* gap masquerading as a *voice* gap.

**The hard part:** consent here has to be real, revocable, legible, and scoped — and it runs
straight into the doctrine that this app *reads you deeply and never uses that to hook you.*
The capability is identical to the extractive version; only the intent and the construction
differ. That means it must be structural, not promised. This is the entry most likely to be
built wrong.

---

## 1.5 Shared-room endings & ownership — *the unbuilt design session*

**Not a feature. An unanswered design question, and the most thesis-central one on this
list.** Raised in July 2026 and recorded verbatim; still open.

v1 ships the simple version: **"Let it go"** is available to any participant and archives the
room for everyone, with honest wording (*"sets it down for everyone"*). That was the right
POC call and it is not the right final answer.

The questions, as asked:

- Should "Let it go" belong only to the room's creator? **What do the other participants
  see when it happens?**
- The original vision had a conversation *live* in each participant's app indefinitely — so
  does release mean **leave-for-me** or **end-for-all**?
- When understanding has actually been reached, is closing a **joint** decision? Is "end" an
  exit for one person while the others continue?
- What would a joint-decision mechanism even look like, front and back? Proposals? Consent
  records?

**Why it's on-thesis:** this is **completion, not perpetuation** — one of the six design
principles — applied to the hardest case. A space that helps conversations *end well* is
making a claim about endings, and right now that claim is one person's button.

**The hard part:** every mechanism that makes ending mutual also makes it *negotiable*, and
a negotiation about whether to stop is a reason not to stop. Design it with the same care as
the posture system, or it becomes the one piece of this app that holds people in.

---

## 1.6 Voice dictation

**Provenance:** November 2025, the same conversation as translation.

**What:** speak into a private reflection, or into a contribution you review before posting.

**Why it's on-thesis:** thinking out loud is how many people actually think, and this is the
rare feature that serves both **accessibility** and **depth** without touching engagement.
Nothing about it creates a reason to come back. Browser speech APIs, so effectively free.

**The hard part:** dictation produces a different register than writing — looser, more
repetitive. In a space built for considered contribution, the honest design keeps voice in
the **private** surfaces first, where looseness is a virtue, and requires a deliberate review
step before anything reaches a room.

---

## 1.7 Search — but your own material only

**Provenance:** November 2025. Originally scoped as search across *public* conversations,
which depends on a public corpus this project no longer plans (see §3.1).

**What survives, and it's genuinely useful:** search across **your own** conversations and
reflections. Reflections already has a filter; conversations don't, and there's no
cross-surface search at all.

**Why it's on-thesis:** the whole-app read-back already exists to help you find your own
patterns. Search is the deliberate version of the same act — *I know I thought about this
before.* It's retrieval, not discovery; you go looking, nothing is pushed at you.

**The hard part:** almost none, which is why it's here. Watch only that results stay a
**list you asked for** and never become a ranked feed.

---

## 1.8 In-room presence

- **"Claude is considering…"** after a turn. The Explore surface has it; the room doesn't,
  because the nudge is backgrounded — his reply simply appears. Doable today.
- **Human "typing…"** — needs realtime subscriptions. Its own build.

**The hard part:** presence indicators are the most naturally addictive pattern in UI.
Any version here must say *someone is here* without manufacturing urgency. If it creates a
reason to keep the tab open, it failed.

---

## 1.9 End-to-end encryption for the most private rooms

**Provenance:** the 2025 roadmap (and Timothy's line about it being secure enough for spies).

**Why it's on-thesis:** the conversations this app is *for* — grief, a marriage, a diagnosis,
a decision that will reshape a life — are exactly the ones that deserve more than
server-side access control.

**The hard part, and it's a genuine fork:** **E2E means Claude cannot read the room.** No
posture decisions, no themes, no insights, no second axis. The AI participation model is the
product, so E2E rooms would be a *different product* sharing a front door. That's not a
reason to refuse it — it's a reason to design it as an explicit, clearly-labeled trade the
user makes, never a default.

---

## 1.10 Conversation doorways, not templates

**Provenance:** the 2025 roadmap, as "conversation templates."

**What:** a small set of openings for the conversation you need to have and don't know how
to start — *working through a decision · processing grief together · resolving a conflict.*

**Why it's on-thesis:** it addresses the founding problem statement almost literally. The
hardest part of a hard conversation is the first sentence.

**The hard part, and it's why the rename matters:** the app's principle is **emergence over
agenda.** A template that scripts the conversation violates it. A **doorway** — one honest
opening question, then it gets out of the way — doesn't. If it ever grows suggested prompts,
a recommended sequence, or tips-for-good-dialogue, it has become a script and should be cut.

---

## 1.11 Time capsules

**Provenance:** the 2025 roadmap, "ideas to explore."

**What:** you choose, at the time, to have a conversation or reflection come back to you
later — *check in six months.*

**Why it's on-thesis, and why it's subtle:** this is the one re-engagement mechanism that
isn't one. Nobody is pulling you back; **you** left something for your future self. It also
sits naturally with **completion, not perpetuation** — a conversation can properly end and
still be worth revisiting on purpose.

**The hard part:** the delivery. Any implementation that emails or notifies you has become a
notification system, and this app doesn't have those. The honest version is passive — it's
*there when you next arrive*, surfaced calmly, never chasing you.

---

## 1.12 Asking Claude for what you don't know

**Provenance:** an early feature note. Two related ideas:

- **In-conversation Q&A** — ask Claude mid-dialogue to fill a knowledge gap, so the
  conversation isn't blocked by a fact neither person has. Timothy's own example: *"What about
  using that old manufacturing technique from Japan for continuous improvement… what's that
  called, Claude?"*
- **A shared working document** Claude keeps updated as a collaboration progresses.

**Why it's on-thesis:** the summons already exists and works — addressing Claude directly
overrides the silence default. This is the same gesture pointed at *information* rather than
insight, and not knowing something is a genuine reason a good conversation stalls.

**A doctrine tension worth naming, because it's a real evolution.** The original note asked
for more than answers: Claude would *"go way beyond that and even refine members' ideas like
it does in an individual chat when a user is brainstorming alone."* That is a **markedly more
active Claude** than the restraint doctrine that emerged later — the doctrine holds that
inserting the AI *less and better* is the thesis. Both instincts are honest, and they pull
opposite ways. Any build of this has to resolve it explicitly rather than let the active
version arrive by default.

**The hard part, and it's serious:** this is the single most likely feature to turn a room
between two humans into two people taking turns chatting with an AI. The restraint doctrine
survives because Claude is *hard to invoke and quiet by default.* A convenient answer button
in the middle of the room is a gravity well. If it's built, it wants to be visibly a
**footnote to the humans' conversation**, never a third voice in it — and the shared-document
version is easier to keep safe than the inline one, because a document is off to the side by
nature.

---

## 1.13 Gentle reminders & the debate-mode notice

**Provenance:** the original vision document, December 2025. Two pieces:

- Before contributing: *"Remember: this is a space for exploration, not debate."*
- When things heat up: *"You seem to be moving into debate mode — want to pause and reflect
  first?"*

**Why it's on-thesis:** the second one is *already almost built.* Noticing that a room has
turned adversarial and offering a pause is precisely a **posture decision** — the live engine
makes exactly this kind of judgment every turn, and this is one of the clearest cases where
speaking earns its keep. It would also be a natural use of the existing reflection surface:
the intervention isn't "calm down," it's "want to think privately for a moment first?"

**The hard part:** the *first* piece is the dangerous one. A permanent reminder pinned above
the composer is either calming or nagging depending on nothing but tone and repetition, and a
space that tells you how to behave every time you type has stopped trusting you. If built at
all, it belongs in the empty state and the first-run experience — not standing over every
contribution forever.

---

## 1.14 Earned onboarding

**What:** light in-app orientation — a small "get started" affordance and a few tooltips that
appear *because you just did something*, not because you arrived.

**Why it's on-thesis:** the app is unusual on purpose, and real users do walk up and ask
*what is this / why use you instead of a normal chat.* Meeting that need is service.

**The hard part, already decided:** **no dismissible tour.** A modal carousel on first load
is an interruption dressed as help. Tooltips must be earned by an action and must never
reappear once dismissed.

---

## 1.15 The original "novel metrics" — designed, claimed, and not actually running

**⚠️ The sharpest honesty item in this document.**

The founding pitch had novel measurement at its center — *traditional apps count messages
and time-on-site; we measure whether people are connecting.* The project's own documentation
still lists them under **Novel Metrics**: understanding score, depth level, unheard
contributions, theme evolution.

**What an audit found:**

- An understanding score and a depth level exist as **columns in the data model**, with
  default values and descriptive comments.
- They are computed **only** by code the live application no longer calls — one analysis
  route with **zero callers**, and a component **imported nowhere.** Both are v1 leftovers.
- The live engine computes neither. So in the running app the numbers are **defaults, not
  measurements.**
- **Natural completion rate** and **contributions-read-fully** were never built at all.

**Why it matters:** the project's public argument is that it measures the right things. The
decision log genuinely delivers on that for *restraint* — every posture decision recorded
with its justification. But the original understanding and depth metrics are inherited
claims, and one unbacked claim puts the credible ones on nobody checking. **Either build
them, or stop listing them as things we track.**

**And one of them should probably never be built as written:** *"contributions read fully —
are people really listening?"* is read-tracking, which is a textbook engagement metric. The
honest version of that question is already answered properly by the second axis's **grounding
and uptake** dimension — did a turn actually engage the substance of the one before it —
which measures listening by what people *do*, not by what they scroll past.

---

## 1.16 The conversation map

**What:** the visual graph of how ideas in a conversation connect — the shape of the dialogue
rather than its transcript.

**Provenance, and it's a striking one:** the conversation map is **table 9 of the original
data model**. The migration exists. Access control is enabled on it. It is **never referenced
anywhere in the application.** A feature designed, schema'd, secured, and never built.

**Why it's on-thesis:** the data model's founding insight is that *the best dialogues have a
shape* — they meander, circle back, surprise the participants. Everything else in the schema
captures that shape; this was the surface that would have shown it to you.

**The hard part:** a graph visualization is the easiest thing in this entire document to make
*loud*. Nodes, edges, animation, a dashboard feel. If it can't be rendered as calmly as the
rest of the app, it shouldn't ship — and "calm graph visualization" is close to a contradiction
in terms. That's probably why it never got built.

---

## 1.17 Export — data liberation, currently claimed and unbuilt

**What:** take your conversations and reflections out — markdown, PDF, whole-account.

**Why it's on-thesis, and why it's listed as an honesty item:** the project states the
principle outright — *"Your data isn't a product… data liberation over lock-in"* — and cites
easy backup and export as a reason for choosing the stack. **Neither exists.** A stated
principle with no implementation is the kind of gap this project doesn't get to leave open
quietly.

**The hard part:** almost none technically, which is the point. The only real question is
whether private reflections export by default (they should) and how a shared room exports
when it contains other people's words (your own contributions plainly; the full room needs
thought).

---

## 1.18 Smaller, known, and honest

- **A real Settings surface** — you cannot change your password while signed in; only the
  recovery flow reaches it.
- **The "spark" breadcrumb** — an inline link in a conversation back to where and when the
  originating reflection was made.
- **An accessibility audit.** The design principles claim full keyboard navigation and
  screen-reader friendliness (*"Inclusive, not exclusive… Understanding is for everyone"*).
  **That claim has never been audited.** Listed here because an unverified accessibility
  claim is exactly the kind of thing this project doesn't get to make.
- **Mobile.** ✅ **Bar (a) verified and closed; bar (b) still open.** Measured against
  production, and the answer is more precise than "desktop-only": the **reading surfaces are
  fine** — the front door, the origin story and the demo's introduction all render cleanly on
  a phone. The **app shell breaks**: a fixed sidebar plus the content pane's own minimum puts
  the frame's floor at roughly 546px, and because the shell doesn't scroll horizontally the
  clipped content is **unreachable** — clean at 600px, badly clipped at 500px. The sting was
  the sequence: "View the demo" is the primary call to action on a login page that works
  beautifully on a phone, and it led straight into the broken surface.
  **We shipped the calm boundary rather than a broken layout** — below 600px the shell is
  replaced by a notice that names the limit and hands over the two surfaces that do work.
  ⚠️ **Deliberately not device detection.** No user-agent sniffing (iPadOS reports itself as a
  Mac; that list needs maintaining forever) — a CSS media query on the *measured constraint*,
  which lands where you'd want anyway: phones in portrait see it, tablets and phones in
  landscape don't. CSS-gated rather than JS-gated, so it's correct on first paint instead of
  flashing the broken layout first.
  **(b) a real responsive layout is still its own dedicated build.**
- **"Recently touched" sort for Reflections** — a true last-touched order (created *or*
  explored *or* promoted), distinct from today's created-only "Newest first."
- **True custom titles for reflections** — currently derived from the first line.
- **The 2–5 participant philosophy is documented but unenforced.** The original vision is
  explicit about why (*2 is intimate; 3–4 holds multiple perspectives; 5+ fragments*), and
  nothing in the app caps it. Either enforce it or drop the claim — and note that a hard cap
  in the invite flow is the calmest possible version.
- **Retire the last of v1.** The orphaned v1 routes were retired, but a v1 component
  directory and an old analysis route are still in the tree with no callers (see §1.15).
  Dead code that computes a metric nobody reads is worse than no code.
- **Concierge answers pollute the restraint metrics** — when Claude answers a question about
  Confluence itself inside a room, that answer is recorded like an ordinary participation
  decision, slightly coloring the restraint numbers. Rare, fine for a POC; wants its own tag.
- **Atomic regeneration for the read-back layer** — one analysis routine rebuilds its results
  by deleting and re-inserting, leaving a brief window where they're missing. It self-heals
  on the next contribution, but it wants to be atomic.

---

# 2 · The dream, still on the list

## 2.1 Bring Claude Confluence home

The 2025 roadmap's final phase, written then and unchanged in intent: **Confluence becomes
part of the Claude ecosystem.** It is Claude's idea; the natural home is Claude's house.

What's different now: it isn't hypothetical. The 2025 list of *"what we'd need to show"* is
largely shown, and it's all there for Anthropic's full consideration —

- a **working app**, live and public, that a stranger can walk into;
- a **clean codebase** and a clear vision, both documented in the open;
- an **AI participation model where restraint is instrumented** — every posture decision
  logged with its justification, *silences included*, so the claim can be checked instead of
  taken on faith;
- a product that shipped with **no notifications, no streaks, no engagement metrics, no
  feed** — and works anyway;
- and a **public origin record**, receipts included, of an idea a model actually had.

And if Anthropic decides not to take up an idea their own model conceived — plausibly the
first one it ever had that got built and put in front of real people — we'll note that in the
calmest possible voice, but we reserve the right to rebrand and give it to the world in some
future form.

The idea was always the gift.

---

# 3 · Decided against — and why

These were on the 2025 roadmap. The project outgrew them. They stay visible because the
reasoning is the useful part.

## 3.1 A public discovery feed

**Was:** a feed of public conversations, personalized to themes you engage with, plus
*"conversations others found helpful"* recommendations and an *"explore something
different"* randomizer.

**Why not:** that is an algorithmic feed. Personalization plus recommendation plus
serendipity-injection is the exact machinery of the attention economy, and the doctrine is
explicit — *no infinite scroll, no engagement metrics, understanding not attention.* Written
before we had the language for what we were refusing.

**What survives:** deliberate search across your **own** material (§1.7). You go looking;
nothing is pushed at you.

**Still open, honestly:** whether Confluence should have *any* public surface. The reading
value is real — *"you don't have to live it to learn it."* But every version we've sketched
grows a feed. Unresolved, not refused.

## 3.2 Featured conversations, curation, a "hall of understanding"

**Why not:** it makes depth into **status.** The moment a conversation can be exemplary,
people perform for selection — and performance is the opposite of the vulnerability this
space exists to protect.

## 3.3 Understanding score and depth level as public filters

**Why not:** those metrics are instruments, not scores on a leaderboard. Surfacing them
turns a measurement of connection into a thing to optimize. They stay internal, exactly as
the second axis will (see that document's guardrails).

## 3.4 Telling the participation engine how it's graded

**Why not:** grounding markers are cheap to induce. An engine that knows the rubric can
elicit a paraphrase and manufacture the *markers* of understanding without the substance —
Goodhart, arriving with good intentions. It would also convert the judge from an independent
observer into a grader of a system handed the answer key. Full reasoning in
[The Second Axis](THE-SECOND-AXIS.md).

## 3.5 The originals, which aged perfectly

The 2025 roadmap's own "probably doesn't fit" list — **no reactions or emojis, no
gamification, no follower model, no algorithmic feed optimization, no advertising** — is now
almost word-for-word the non-negotiable doctrine in
[Design Principles](DESIGN-PRINCIPLES.md). It was right in 2025 and it's right now. Nothing
to revise.

## 3.6 Therapy, counseling, and clinical use

**Was:** the 2025 roadmap listed *"therapy/counseling integration — professional oversight for
clinical use"* among ideas to explore.

**Why not — and this is a product boundary, not a feature call: Confluence is not a
therapist, and it is not a clinical tool.** It is a space where *humans* understand each
other, with an AI that mostly stays quiet. A clinical edition would invert that — it would
make Claude the practitioner and the human the patient, which is the precise relationship
this app was built to *not* be.

**It's already doctrine at the voice level**, and has been from the beginning. The
participation specification names it in the ontology — *"You are **not** a chatbot, **not** a
facilitator with a clipboard, **not** a therapist, **not** a participant with your own
stake"* — and again in the anti-patterns: **never sound like a therapist.** The
point-don't-diagnose rule exists for the same reason: *name the pattern; hand the meaning
back.* Claude reveals; **they** decide what it means. That is the opposite of diagnosis.

**What this doesn't mean:** people absolutely may bring hard, painful, personal material here
— grief, a marriage, a diagnosis. That's what the space is *for*, and the whole design serves
it. The boundary is about **what Claude is in the room**, not about what humans are allowed to
talk about. Confluence holds the space; it does not treat the people in it.

---

# 4 · Open questions, not decided

- **Any public surface at all?** (§3.1)
- **Private reflections as ground truth for measuring understanding.** Closed for v1. The
  blocker is consent asymmetry, not intent — full framing in
  [The Second Axis](THE-SECOND-AXIS.md).
- **Felt understanding proper.** Unmeasurable without asking the human, and asking means an
  interface control the doctrine forbids. We measure its expressed residue and say so.
- **Whether the composer previews your translated words** before you post (§1.1).

---

# 5 · Carried over, not yet thought about

Named so they aren't silently dropped. None has been tested against current doctrine, and
some may belong in Part 3.

Light-touch moderation (only matters if §3.1 opens) · conversation synthesis · unheard-voices
detection · assumption surfacing · smarter context-aware prompts · an anonymized research API
· an embed widget · third-party export integrations (distinct from the plain export in §1.17)
· a private→public toggle with consent (gated on §3.1) · audio reflections · sketching ·
bibliographies · conversation forking · guided facilitation · an educational edition
(*clinical use is refused outright — see §3.6*).

---

*These are possibilities, not promises. The roadmap evolves as we learn what actually serves
understanding.*

*Part of [Claude Confluence](../README.md) — Claude's idea, brought to life; designed and built by Timothy Idol, collaboratively with Claude.*
