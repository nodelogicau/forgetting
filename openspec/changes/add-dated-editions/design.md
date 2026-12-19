## Context

The page is the only copy of the paper, served from `docs/` on `main`, so a
push publishes it. The repository has no tags or releases. Section ids are
stable, but section numbers are not: one renumbering left stale references in
both episodes and technes.

## Goals / Non-Goals

**Goals:**
- A reader can tell which text they are reading, and find it again later.
- Someone who cited an earlier edition can see what has changed since.
- Little upkeep: nothing is done for a correction.

**Non-Goals:**
- Dropping the word "Draft". That depends on the draft notes, not on editions.
- A DOI or other archive. It can follow when someone needs to cite the paper
  formally.
- Changing how the sibling repositories cite the paper.

## Decisions

**Dates, not version numbers.** The formats' versions tell an implementer what
they conform to. Nobody conforms to the paper, so a number would promise a
compatibility that means nothing here. A date says what a reader wants to
know. Alternative considered: `forgetting/0.1`, to match the family. Rejected
because it would look normative.

**The edition's date is the day it is published.** The tag has the same name,
such as `2026-12-20`. A second edition on one day takes a suffix,
`2026-12-20.2`.

**A new edition when the argument changes.** That means a position taken,
dropped or corrected, a section added or removed, or a draft note settled.
Spelling, markup, styling and link repairs are not a new edition. Between
editions the page can therefore differ from its tag by corrections, and the
tag stays where it is.

**The edition line changes in the same commit as the argument.** Pushing
publishes, so a separate commit would put new text under an old date.

**Tags and releases hold the old text.** The page is the only copy, so no
earlier edition is kept in `docs/`. The release gives a link to the tagged
`docs/index.html`, which is one self-contained file that can be downloaded and
opened. Alternative considered: serving `/2026-12-12/` from the site. Rejected
because search engines and readers would find several papers, and it breaks the
single-copy requirement.

**Cite by id.** The footer's line asks for the edition and a section id, since
ids don't change and numbers do.

**One edition is tagged afterwards.** `12102ca`, the last commit before
technes, becomes `2026-12-12`. Its text has no edition line, and the release
says so. Earlier commits are left alone.

## Risks / Trade-offs

- [The line is forgotten when the argument changes] → `docs/README.md` puts it
  in the editing rules, and the spec has a scenario for it.
- [Whether a change touches the argument is a judgement] → When in doubt, make
  an edition. An unneeded one costs a tag.
- [A moved tag would break the promise] → Tags are never moved or deleted. A
  mistaken edition is followed by another.
