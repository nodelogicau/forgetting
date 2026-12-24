## Why

Read against the technes README on `main` (`ac8ade1`, `technes/0.1`), the
paper says nothing wrong about technes, but two things have fallen behind:

- **technes-bench exists.** The README has linked
  [technes-bench](https://github.com/nodelogicau/technes-bench) from its
  Status section since 2026-12-22. It measures an implementation and its
  agent, over MCP, on scripted scenarios:
  - whether the person is told when a skill's reason has been withdrawn
  - whether a draft names the reasons it rests on
  - whether the agent leaves approval to the person

  It also compares recorded reasons with the same reasons written into a
  skill's prose. §11 *Measuring it* (`measuring`) names intentions-bench and
  episodes-bench but not technes-bench. *The formats* in the footer lists
  every other bench.
- **§1's draft note on breakdown modes predates §9.** Under *Rows the table
  leaves out*, it says "Procedures that stop working are plainly
  conspicuous, but those are a harness's procedures." Since 2026-12-20, §9
  and technes keep a person's rare procedures as well as a harness's. A
  procedure also breaks down when a reason it rests on is withdrawn. It is
  then stale while still working, which is the *outlived* row, as §10
  already says.

## What Changes

- **§11 (`measuring`)**: after episodes-bench, a sentence on technes-bench.
  It measures the same kind of system for technes: whether the person is told
  that a skill's reason is withdrawn before the step it bears on, whether a
  draft names its reasons, and whether the agent leaves approval to the
  person. It also asks whether recorded reasons do better than the same
  reasons written as prose. That comparison bears directly on §9's claim that
  a procedure needs a way back to its reasons, not a new form.
- **Footer, *The formats***: technes-bench after technes.
- **§1 (`ready-to-hand` draft note)**: the sentence on procedures says that
  a procedure, a person's or a harness's, breaks down in two ways. It is
  conspicuous when it stops working, and outlived when a reason it rests on
  is withdrawn (§10).
- A new edition, dated the day it is published.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *Claims about a format agree with its README*: gains a scenario saying
    that §11 and *The formats* name every benchmark a format's or profile's
    README links, technes-bench included.

## Impact

- `docs/index.html` only: §1's draft note, §11 and the footer. No section id
  changes.
- `openspec/specs/paper-site/spec.md`: one requirement, applied on archive.
- Adds to the argument in §11, so it is a new edition.
