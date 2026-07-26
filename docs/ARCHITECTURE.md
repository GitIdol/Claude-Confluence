# Architecture

*How Confluence is built, and why each choice serves the thesis rather than merely working.*

This describes the system at the level of structure and reasoning. The implementation itself — application code, the participation engine, its prompt architecture, and the data schema — is not published.

---

## The stack

| Layer | Choice | Why this one |
|---|---|---|
| Application | **Next.js 14** (App Router) + **TypeScript** | Server-side rendering where it matters; a type system worth having when the data model is this relational |
| Data & auth | **Supabase** (PostgreSQL) | Real Postgres rather than a document store, because conversations, participants, contributions, and cross-conversation themes are genuinely relational. Row-level security is a first-class primitive |
| Hosting | **Vercel** | Push to `main` *is* the production deploy. No release ceremony |
| Intelligence | **Anthropic API** — Claude Opus 4.8 | Server-side only. Never called from the browser |

There's a quiet fit worth naming: an anti-addictive product has *low usage per user by design*, which means generous free tiers comfortably hold it. The economics agree with the philosophy. This is not Discord. It's a quiet space.

---

## Privacy is structural, not promised

Two decisions do most of the work here, and both are architectural rather than procedural — the difference between "we won't" and "we can't."

**Row-level security is the privacy boundary.** Access control lives in the database, not in application code. A query written by a careless developer cannot return another person's conversation, because the constraint is enforced a layer below the code. Application bugs don't become privacy breaches.

**The in-room engine cannot see private reflections.** This is the one worth understanding properly.

Claude *does* read your private reflections — that's what makes the read-back valuable, surfacing themes and insights across everything you've written. That material is yours, and it stays in your own views.

But the engine that participates in a **shared conversation** is a different call, and it is never handed that material. Not filtered. Not instructed to ignore it. **Never given it.** The most engaging feature imaginable — Claude alluding, in a shared room, to something you wrote privately — isn't declined by policy. It's structurally impossible to ship by accident.

Same capability, opposite intent, enforced by construction.

---

## Why the AI writes server-side

Every AI action happens on the server, under a privileged key that never reaches the browser. Claude's contributions are written server-side, and each is accompanied by its logged decision record.

This isn't only a security posture — it's what makes the restraint **auditable**. Because the AI's turn and its stated justification are written together, in the same privileged path, the log can't drift from what actually happened. You can't have a contribution without its reasoning, or a reasoning without its outcome.

Auditability was a design requirement, not a feature added afterward. See [Measurable Restraint](MEASURABLE-RESTRAINT.md).

---

## Two surfaces, one voice

Claude appears in two distinct situations, and they demand opposite defaults:

**In a shared room**, he is a guest in a space that belongs to the people in it. Default: silence. After every human turn he is required to read the room and make a justified decision, and most of the time the correct decision is to say nothing.

**In a private reflection**, when a person explicitly opens an exploration, he was *invited* — so he speaks. This is the journaling surface: thinking something through one to one, with no one else present.

The postures are opposite; the voice is identical. The same character, reading which room he's standing in. Getting that right — one voice, two postures, without the shared-room version turning clinical or the private version turning chatty — was the single hardest part of the build, and it took considerably more iteration than the application code did.

---

## The decision loop

The shape of a turn:

1. A person contributes a thought.
2. Their words appear immediately. **Nothing waits on the AI** — the engine runs in the background, so the interface never hangs on a model call.
3. The engine reads the full conversation and is required to return a structured decision: what state the room is in, what posture to take, whether to speak, and **why**.
4. If it speaks, the contribution and its justification are written together. If it holds, the decision and its reasoning are recorded anyway.
5. Separately and ambiently, the read-back layer notices themes and insights across everything that person has written — no notification, no interruption. It's simply there when they next look.

Two guardrails worth naming: the engine will never speak twice in a row (it only ever responds to a human turn), and **any error fails to silence.** A broken model call produces quiet, never noise.

---

## What isn't built

Stated plainly, because a proof of concept that claims completeness isn't one.

- **No mobile layout.** Desktop-only today.
- **No real-time presence.** No typing indicators, no live cursors — partly unbuilt, largely on purpose.
- **Outcome measurement is missing.** The system records that the AI chose to speak and why; nothing yet scores whether it helped.
- **Small scale.** The architecture is sound for its current size and has not been load-tested at any meaningful volume.
- **Conversation mapping, export, and public discovery** were all in the original vision and remain unbuilt.

---

## The method

Worth stating, since it's part of what this project demonstrates: the entire application was built by one person holding the vision, product design, and architecture, with Claude writing the implementation.

Not autocomplete, and not "AI wrote an app." A working division of labor — one side holding *what should exist and why*, the other holding *how to make it real* — sustained across months, with the reasoning behind every significant decision written down as it was made.

The artifact is the evidence. The method may be the more interesting result.

---

*Part of [Claude Confluence](../README.md) — Claude's idea, brought to life; designed and built by Timothy Idol, collaboratively with Claude.*
