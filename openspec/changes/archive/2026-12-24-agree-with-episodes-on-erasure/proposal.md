## Why

Read against the episodes README on `main` (`9955c5c`, `episodes/0.1`), the
paper is wrong in two places and incomplete in one:

- **§1 *Two kinds of forgetting* (`two-forgettings`)** says "Erasure is
  redaction, and is never a default." episodes also lets an implementation
  drop episodes: "an implementation may drop episodes nothing cites" (*What a
  workspace does not say*). Whether an uncited episode "is kept or dropped is
  likewise the implementation's decision" (*When an episode is recorded*). So
  there is a second way a trace is erased, and it may be an implementation's
  default. The README limits it to episodes nothing cites, so no claim loses
  its evidence, and that is why it says a missing episode means nothing.
- **§4 *The provenance spine* (`provenance`)**: the bullet *Authors are
  particulars*, written in edition 2026-12-24.3, is true only of DKF. The
  bullet describes what every format shares. In episodes, `author` is "a
  reference… a URI where one is known, and otherwise a string", and
  "resolving a reference is outside this format". The README notes, as
  informative, that "a DKF workspace may treat these values as particulars".
- **§4, *History is kept*** covers particulars and intentions but not
  episodes. episodes is "accumulation only": a better transcript is a new
  episode, and the only changes made in place are `source_status` and a
  redaction.

## What Changes

- **§1 (`two-forgettings`)**: the paragraph on keeping the two forgettings
  apart says that the family erases in two ways. One is redaction, which is
  deliberate. The other is dropping an episode that nothing cites, which an
  implementation may do as it chooses. Dropping erases only a trace that
  nothing depends on, and it is why a missing episode is never evidence that
  something didn't happen (§8). "Erasure is redaction, and is never a
  default" is reworded so that it holds.
- **§4 (`provenance`)**: *Authors are particulars* becomes *Authors are
  references*. The author is a URI where one is known, so the same person is
  recognised in every workspace. In particulars the reference resolves to a
  particular in their own right, which can be reasoned about.
- **§4, *History is kept***: adds episodes. Nothing is revised, a better
  record is a new episode, and the only changes made in place are an
  observation of whether the source can still be reached, and a redaction.
- A new edition, dated the day it is published.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *Claims about a format agree with its README*: gains a scenario saying
    that the page doesn't call redaction the only erasure while episodes
    lets uncited episodes be dropped, and doesn't say that every format
    makes an author a particular.

## Impact

- `docs/index.html` only: §1 and §4. No section id changes.
- `openspec/specs/paper-site/spec.md`: one requirement, applied on archive.
- Corrects a position, so it is a new edition with its own tag and release.
