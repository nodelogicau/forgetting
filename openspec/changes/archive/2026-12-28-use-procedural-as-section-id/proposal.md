## Why

`2026-12-28-rename-procedural-section-id` gave §9 the section id
`procedural-memory`, because `procedural` was already on its first
subsection, *Consulted or withdrawn*. The other format sections are named for
the kind of memory alone: `semantic`, `prospective`, `episodic`. §9 should be
`procedural` to match.

Moving `procedural` to the section breaks no link. Every link to
`#procedural` means §9: the paper's own citation example, its "section 9"
links, and the executive's exploration 0004. Today those land on the first
subsection, and after the move they land at the top of the section.

## What Changes

- `docs/index.html`:
  - §9's `<section>` takes `procedural`. Its `<h2>` keeps `gaps`.
  - *Consulted or withdrawn* takes `consulted`, a short slug like
    `surfacing` and `bad-faith`. Nothing links to it on its own.
  - The contents list and §1's two "section 9" links point at `#procedural`.
- `docs/README.md`: the id table and the cross-reference example follow.
- `procedural-memory` is dropped, not kept. It was live for less than an hour
  and in no edition, and nothing links to it. The rule that a replaced id
  keeps resolving applies to ids published in an edition.
- No new edition.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *The paper has a contents list and stable section ids*: the rule covers
    ids published in an edition, and *A replaced id is opened* names
    `procedural`.
  - *Each format has its own section* and the requirements whose scenarios
    name §9 by id name `procedural`. Scenarios that read *Consulted or
    withdrawn* by id name `consulted`.

## Impact

- `docs/index.html` and `docs/README.md`.
- `openspec/specs/paper-site/spec.md`: six requirements, applied on archive.
- `#procedural` and `#gaps` keep working. `#procedural-memory` stops.
