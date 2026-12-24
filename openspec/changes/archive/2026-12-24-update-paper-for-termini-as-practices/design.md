## Context

The paper took its account of termini from intentions before 2026-11-21. A
terminus was a "standing self-understanding, titled as a person rather than a
task", with *being someone who follows through* as the running example. The
paper built on that wording in four places. §1 *Becoming who you are* answers
Strawson with "a standing self-understanding in the present tense". §6 *Bad
faith* has reflection ask whether a terminus "is still who the person wants to
be". §8's return path makes the terminus "a self-understanding that cites
evidence". And §12 left open whether that wording "reads naturally as
*idem*".

intentions [9b7c97f](https://github.com/nodelogicau/intentions/commit/9b7c97f)
replaced the definition. A terminus is a practice the person chooses to keep
doing for its own sake, titled *following through*, never as an identity or a
task. The test is whether the title could ever be done. A terminus has no
outbound references, but it may carry an informal `reference`, such as to a
DKF claim the person holds about what they keep doing (*Relation to other
formats*). Validation never rejects a terminus for its wording.

## Goals / Non-Goals

**Goals:**
- Nothing on the page names or titles a terminus other than as intentions
  does.
- The arguments that leaned on "self-understanding" still hold in the new
  terms, and say so plainly, without leaving the old word as a synonym.
- §12 loses a question intentions has answered, and the answer appears where
  the paper discusses bad faith.

**Non-Goals:**
- Changing intentions. The README is the source here.
- Rewriting §1's Nietzsche and Frankfurt framing beyond what the new
  definition forces.
- Settling the Strawson draft note. It stays open.
- Any change to section ids, figures or the contents list.

## Decisions

**Use the README's example, *following through*.** It is the example
intentions uses, and the paper's running chain (board pack, finance function)
already ends there. An example of the paper's own would only add a second
thing to check against the README.

**Keep "who they are" only where it belongs to a person's inference, not to a
terminus.** Bem's self-perception claim is about inferring who one is from
what one does, and it stays: the claim a terminus references is about what
the person keeps doing, and that is the evidence from which they understand
themselves. "Self-understanding" stops being a name for the terminus. It may
still describe what a person comes to by reflection. Alternative considered:
drop the word entirely. Rejected, because §1's argument (Frankfurt,
Nietzsche) is about a self, and removing every trace would weaken it with no
gain in accuracy.

**Reword Frankfurt's question as "is this still what I mean to keep doing?"**
Frankfurt asks whether a person endorses the wants that move them. Asked of a
practice it becomes whether the person still means to keep it up, which fits
the format and stays a second-order question. "Who I want to be" would treat
the terminus as an identity again.

**Strawson's answer gets shorter and stronger.** A practice has no plot and
no ending, so it doesn't presuppose a narrative at all. The draft note stays,
because the return path's evidence is still a record of the past. It is
reworded from "a terminus that cites evidence" to "the claim a terminus
references", which is the README's shape.

**Settle §12 in §6, not in §12.** The question's answer is part of the
argument of *Settled plans and bad faith*: the format holds plans as *ipse*,
and the title of a terminus now does the same, so it cannot be read as
*idem*. One or two sentences there, citing Sartre (already referenced). The
§12 bullet is removed, not marked settled, as earlier changes did with
answered questions. Aristotle's *Metaphysics* Θ.6 is cited only if the
activity/movement test is stated. It is stated in §6, so the reference is
added.

**This is a new edition.** It settles an open question and changes a
position, so `docs/README.md`'s rule applies. The date is the day of
publication, set in the same commit.

## Risks / Trade-offs

- [The §1 heading *Becoming who you are* and the Nietzsche epigraph read as
  about identity] → Kept, because Aristotle's point (we become just by doing
  just acts, already cited in §9) is that one becomes what one is through
  practice. A sentence in §1 makes that link, so the heading and the
  definition don't pull apart.
- [Rewording a passage near the episodes text could drift from the episodes
  README] → §7 and §8 are reread against the episodes README as well as the
  intentions one. The rewording touches only how the terminus is named.
- [Leftover old wording] → The verification searches for "follows through",
  "self-understanding" and "who … want(s) to be" and checks each hit.
