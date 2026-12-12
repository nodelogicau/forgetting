## Why

episodes is a declared format (`episodes/0.1`), but the paper still
introduces it inside §8 *The gaps*, after *How they meet*. Everywhere else
the paper already treats it as one of three formats: Figure 1 draws it in
*the formats*, the Summary names it beside particulars and intentions, and
§2's table gives it a row. The structure should agree: semantic and
prospective memory each have a section with their format, and episodic
memory should too, before the section that says how the formats meet.

## What Changes

- New §7 *Episodic memory: episodes*, after §6 and before *How they meet*.
  Its body is the current *Episodic memory* subsection of §8, with its
  "before episodes" opening kept as the motivation, the way §5 and §6 open.
  It takes the id `episodic`, moved from the `<h3>` to the `<section>`, to
  match `semantic` and `prospective`; deep links to `#episodic` still land
  on the same text.
- *How they meet* becomes §8 and covers all three formats. *The return
  path* points back to §7 for episodes instead of forward to "the gap in
  the next section".
- §8 *The gaps* becomes §9 *The gap*, holding *Procedural memory* only. Its
  id stays `gaps`. The sentence that calls the human case for procedural
  memory "a case for the episodic gap above" is reworded to point at §7.
- Sections 9–11 become 10–12. Every in-text "section N" reference is
  updated; ids are unchanged.
- Contents list: the new entry and the new numbers.
- `docs/README.md`: the `episodic` row names the new section, and the
  `gaps` row names *9. The gap*.
- Outside this repository: the episodes README says "see *Forgetting* §8"
  for procedural memory, which becomes §9. That is an informative edit
  allowed under `episodes/0.1` (its Conformance section), to be raised on the
  episodes repository; the sibling sites are checked for other section
  numbers.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - Added: *Each format has its own section*: particulars, intentions and
    episodes each have a numbered section, in that order, before *How they
    meet*; the procedural gap has a section of its own after it.
  - Modified: *The figure shows the kinds of memory over the provenance
    spine*, *Claims about a format agree with its README*, *The procedural
    gap holds for the harness too* and *The paper names no mechanism for
    procedures* name the sections they check by title and id rather than by
    number, so this and later renumberings don't break them.

## Impact

- `docs/index.html`: contents list, §7–§12 headings, the moved episodic
  text, *The return path*, §9's opening on procedural memory, and every
  "section N" cross-reference to sections 7–11.
- `docs/README.md`: two rows of the section-id table.
- `openspec/specs/paper-site/spec.md`: one requirement added, four modified,
  on archive.
- The episodes repository: one informative edit, raised there, not made
  here.
- No figure changes, and no change to any argument.
