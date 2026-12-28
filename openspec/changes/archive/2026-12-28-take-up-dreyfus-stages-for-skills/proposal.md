## Why

Issue #4, carried over from #2, asks whether §9 should say what Dreyfus and
Dreyfus's stages of skill mean for a harness's skills, as exploration 0004 of
the executive does under
[*Stages of skill*](https://github.com/nodelogicau/executive/blob/main/explorations/0004-acquired-skills.md#stages-of-skill).
§9 *Procedural memory: the way back* (`procedural`) cites Dreyfus and Dreyfus
(1986) only for the person: a practised skill withdraws, and someone who takes
a delegated task back starts as a novice following rules.

The issue raises three points:

- **Expertise grows from rules to cases.** A written procedure is all rules,
  the novice's end of the account. It moves towards cases only through the
  uses behind it, kept with their outcomes. That is a claim about procedural
  memory, so it belongs in the paper. It also fills a gap: §9 says a practised
  skill withdraws and so needs no store, but a harness reads its skill at
  every use, so the skill never withdraws. The paper should say what lets a
  procedure that is always consulted improve anyway.
- **A test must judge outcomes, not method.** This is about how a skill's test
  is written. It belongs to technes and the executive, not the paper.
- **Teaching gives way as the person advances.** The detail belongs to the
  executive. One sentence in the paragraph answering Bainbridge is enough to
  say that the help tapers and is retired once the person has the skill.

The issue also names two caveats. Both have to come with the first point:
Hubert Dreyfus's own argument is that a machine following rules can't become
expert, and the stages model is contested.

## What Changes

- **§9 (`procedural`)**: a new paragraph, *A written procedure starts at the
  rules*, after *A harness's skills are its procedural memory*. It says:
  - in the account, expertise grows by moving from rules to cases
  - a written procedure is at the rule end, and a harness reads its skill at
    every use, so the skill doesn't withdraw
  - the uses behind a procedure, kept as episodes with what came of them, are
    what let it move towards cases
  - on Hubert Dreyfus's own argument it can approach expertise but not reach it
  - the stages are an account and are disputed
- **§9, *What the person keeps is the procedure and the way back***: one
  sentence after the novice, saying that what the harness offers can taper
  along the same stages and be retired, and that a stage belongs to a skill in
  one area of the person's life, never to the person.
- **References**: Hubert Dreyfus, *What Computers Can't Do* (1972), under
  Philosophy; Ericsson, Krampe and Tesch-Römer (1993) and Gobet and Chassy
  (2009), under Psychology.
- A new edition, dated the day it is published.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *Procedural memory keeps a way back, whoever acts*: says that a written
    procedure starts at the rule end of the account, that its episodes are what
    move it towards cases, and that on Dreyfus's argument it doesn't reach
    expertise. Gains scenarios for that and for the help that tapers.

## Impact

- `docs/index.html` only: §9 and the References. No section id changes.
- `openspec/specs/paper-site/spec.md`: one requirement, applied on archive.
- Adds to the argument in §9, so it is a new edition.
- Closes #4.
