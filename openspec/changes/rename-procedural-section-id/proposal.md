## Why

§9 *Procedural memory: the way back* still has the section id `gaps`. That
id dates from when episodic and procedural memory shared §8 *The gaps*.
Episodic memory got its own section on 2026-12-12, the section was renamed on
2026-12-19, and each time the id was kept so that links would not break. It
no longer says what the section is about. Anyone reading the source, or
choosing an id to link to, sees `gaps` on a section about procedural memory.

## What Changes

- `docs/index.html`:
  - §9's `<section>` takes the id `procedural-memory`.
  - Its `<h2>` takes `gaps`, so that links made to the old id still land at
    the start of the section. `docs/README.md` limits the markup to a fixed
    set of elements, so the old id goes on the heading rather than on an
    empty `span`.
  - The contents list and §1's two "section 9" links point at
    `#procedural-memory`.
  - The subsection id `procedural` (*Consulted or withdrawn*) is unchanged.
- `docs/README.md`: the id table lists `procedural-memory` for §9 and `gaps`
  as kept for old links, and the cross-reference example uses
  `#procedural-memory`.
- No new edition. Nothing in the argument changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *The paper has a contents list and stable section ids*: an id that is
    replaced keeps resolving at the start of the same section. Gains *A
    replaced id is opened*.
  - *Each format has its own section*: names the procedural section
    `procedural-memory`, and the old deep link scenario includes it.
  - *The figure shows the kinds of memory over the provenance spine*,
    *Claims about a format agree with its README*, *Procedural memory keeps a
    way back, whoever acts* and *The paper names technes but not its
    mechanism*: scenarios that name the section by id name
    `procedural-memory`.

## Impact

- `docs/index.html` and `docs/README.md`.
- `openspec/specs/paper-site/spec.md`: six requirements, applied on archive.
- Links to `#gaps` and `#procedural` keep working. Nothing outside this
  repository needs to change.
