## Context

The paper's sections 5 and 6 each give one kind of memory and its format,
and §7 *How they meet* joins them. Episodic memory sits in §8 *The gaps*
beside procedural memory, because it was a gap when the section was written.
Since then episodes has been taken up as a format and declared as
`episodes/0.1`, and the rest of the paper (Figure 1, the Summary, §2's
table) already counts it among the formats. This change moves the text to
match. It changes no argument.

Constraints from the paper-site spec: stable ids that never change when a
heading is reworded, a contents list linking every numbered section, one
block per paragraph near 78 columns, and agreement with each format's
README. Cross-references are links to ids with the section number written in
the link text, so a renumbering leaves every link working but can leave its
number wrong.

## Goals / Non-Goals

**Goals:**
- Each format has its own section, in the order semantic, prospective,
  episodic, before *How they meet*.
- No existing deep link breaks, and every "section N" in the text names the
  right section afterwards.
- The spec stops naming sections by number, so the next renumbering doesn't
  need a spec change.

**Non-Goals:**
- New argument about episodes. The new section carries the existing text;
  anything new is a later change.
- Figure changes. Figure 1 already draws episodes as a format and
  procedural memory as the gap.
- Editing the episodes README. That repository has its own review; this
  change raises the edit there.

## Decisions

**The new section takes the id `episodic`.** §5 and §6 use the kind as their
id (`semantic`, `prospective`), so §7 should too. `episodic` is currently on
the *Episodic memory* `<h3>`, and moving it to the `<section>` keeps every
`#episodic` link landing on the same text. No new id is needed. Alternative
considered: a new id `episodes` on the section and `episodic` left on a
heading inside it. Rejected: it breaks the pattern of §5 and §6 and adds an
id for no reader.

**The heading is "7. Episodic memory: episodes".** It follows "5. Semantic
memory: particulars" and "6. Prospective memory: intentions".

**The moved text keeps its order.** The motivation ("Before episodes, …",
the loop, Kierkegaard), then why a third format, reconstruction and
complementarity, then the three things the format adds. That is already the
shape of §5 and §6: what the memory is for, then what the format does.

**§9 keeps the id `gaps` and becomes *The gap*.** Renaming the id would break
links; the spec says ids don't change when a heading does. Singular because
only procedural memory is left in it.

**How they meet gains one sentence on episodes.** Its opening says how
particulars and intentions are coupled. It adds that episodes is coupled by
reference in one direction only: a claim cites an episode, and an episode
cites nothing in either format. This is the episodes README's own wording of
the relation, so it adds no argument. *The return path* changes "filling the
gap in the next section" to point back to §7.

**Renumbering is checked, not trusted.** Every cross-reference is a link to
an id, so the check is mechanical: for each `<a href="#id">section N</a>`,
N is the number of the numbered section containing `id`. The same rule
covers "Section N" at the start of a sentence.

**The spec names sections by title and id.** Four requirements name §7–§11
by number. Rewriting them with the new numbers would leave the same trap for
the next change, so they name sections by title and id instead, for example
*How they meet* (`how-they-meet`).

## Risks / Trade-offs

- [Outside links that use a number, not an id, go wrong] → The episodes
  README's "*Forgetting* §8" is the only one found in the three format
  READMEs. Check the episodes.fyi, particulars.fyi and intentions.fyi
  sources too, and raise each one on its repository.
- [A reader who cited "section 8" for episodes finds procedural memory
  there] → Unavoidable with any renumbering. The ids are the deep-linking
  interface `docs/README.md` documents, and they don't move.
- [The moved text reads as a gap story inside a format section] → Its
  opening is already in the past tense ("Before episodes, …"), which reads
  as motivation, as §5 and §6 open with the problem their format answers.

## Migration Plan

One commit for the paper and `docs/README.md`. The episodes README edit is
raised as an issue or pull request on that repository after this is
published, so its §9 points at the live page.
