# Design Principles

*Anyone can write "we respect your attention" on a landing page. The only real test of a principle is what it costs you.*

---

## The five rules that don't bend

These aren't preferences. A change that violates one of them is wrong even when it's technically clean, well-argued, and would obviously increase usage.

**1. Anti-addictive is non-negotiable.**
No notifications. No streaks. No engagement metrics shown to users. No infinite scroll. No dark patterns. Ever. This isn't a feature of the product — it's the reason the product exists.

**2. Understanding, not attention.**
Every feature optimizes for genuine understanding between people. Never for time-on-site, session length, or retention.

**3. Restraint is the AI's signature.**
Claude is present and mostly silent. Inserting the AI *more* is always the wrong instinct; inserting it *less and better* is the thesis. The design goal is an AI that is **unpredictable in timing, reliable in wisdom** — one you can't game, and don't need to.

**4. It reads you deeply, and never uses that to hook you.**
The system builds a real understanding of the people in a conversation. That is precisely the capability the attention economy uses to exploit people. Same capability, opposite intent — and the integrity lives entirely in what it's *for*. No data mining, no profiling for gain.

**5. When in doubt, make it calmer.**

---

## The decision filter

Three questions, asked of every proposed change:

- Does this serve **understanding**, or engagement?
- Does this **respect** attention, or demand it?
- Is it **calmer, slower, more spacious** — or louder, faster, busier?

If any answer is wrong, the feature doesn't ship, however good it is.

---

## What the principles actually cost

This is the part that matters. Each of these made the product measurably *worse* by conventional standards, and each was kept.

**No notifications means people forget.**
There is no mechanism anywhere in Confluence to pull someone back. No email digest, no badge, no "you have 3 unread." If a conversation goes quiet for a week, it goes quiet for a week. Every growth instinct says fix this. Fixing it would end the product.

**A silent AI looks like a broken AI.**
On most turns, Claude reads the room and says nothing. A user could contribute for days and see no AI response at all. By any ordinary product measure that reads as failure — the expensive feature isn't firing. It's working exactly as designed.

**Conversations are built to end.**
Most software is designed so that nothing ever concludes; the thread is eternal and so is the engagement. Confluence has an explicit ending — you can release a conversation when the understanding has been reached, and the interface treats that as a *good* outcome rather than churn. Completion over perpetuation.

**The AI's most useful capability is deliberately walled off.**
Claude reads your private reflections to build *your own* themes and insights — that's the read-back that makes the journaling surface valuable. He is structurally incapable of carrying any of it into a shared conversation. Not "instructed not to" — the in-room engine is never given access to that material at all. The most engaging possible feature ("Claude mentions what you privately wrote") is not merely declined; it's made impossible to build by accident.

**The interface refuses to re-grab you.**
Filters and sorts stay where you left them rather than resetting to an attention-optimized default. You return to exactly the room you left. Small, and philosophically total: the app is *your* space, configured *your* way, not a surface that re-pitches itself every visit.

---

## What gets measured instead

Conventional products track messages sent, daily actives, session length, time-on-site. Confluence deliberately tracks none of them as success signals.

The metrics that matter here run the other direction:

- **Time between contributions** — the target is *hours to days*, not minutes. Fast is a warning sign.
- **Contribution length** — thoughtful rather than reactive.
- **Reflection-to-contribution ratio** — are people thinking privately before they speak?
- **Intervention rate** — how rarely the AI needed to speak. Trending *down* is success. (See [Measurable Restraint](MEASURABLE-RESTRAINT.md).)
- **Whether people feel heard** — the hardest one, and the actual point.

And the qualitative test the whole thing is built around. Success sounds like:

> *"I can actually think here." · "I'm not anxious to check it constantly." · "I feel heard." · "We actually got somewhere."*

Failure sounds like:

> *"I'm addicted to this." · "I can't stop scrolling."*

Note that the second list is what every other product in this category would call a win.

---

## Restraint expressed as layout

One design decision carries the thesis visually. In most AI products, the assistant's output is the loud element — special styling, a distinct bubble, visual weight that says *the important thing happened here*.

In Confluence it's inverted. **Claude speaks in the same quiet styling as a human's own input box** — the least emphatic element on the screen. The humans are the hosts; the AI is a guest in a room that belongs to the people in it.

![Claude's contribution set into a conversation, styled as quietly as a person's own input box](../screenshots/hero-conversation.png)

The restraint isn't only in how often he speaks. It's in how much space he takes when he does.

---

## Why this is an alignment argument, not an aesthetic one

The dominant pattern in consumer AI is extractive by construction: maximize engagement, optimize for attention, keep the session going. Not because the builders are villains — because those are the metrics available, and metrics shape what gets built.

Confluence is a counter-example built into code rather than argued in an essay. It demonstrates that an AI product can be designed *against* the attention economy rather than for it, and that the resulting thing is not a worse product — it's a different kind of product, one that measures whether it left a person better off rather than whether it kept them.

That an AI proposed it is the part worth sitting with. Given one chance to design its own place in human life, the answer wasn't a role at the center of someone's attention. It was a room where the AI mostly steps back so that people can step toward each other.

---

*Part of [Claude Confluence](../README.md) — Claude's idea, brought to life; designed and built by Timothy Idol, collaboratively with Claude.*
