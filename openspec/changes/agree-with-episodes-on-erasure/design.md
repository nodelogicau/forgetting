## Context

The paper's account of forgetting (§1) rests on keeping Ricoeur's two
forgettings apart. Reserve forgetting is the default. Erasure is
deliberate, so that "a store that erased whenever a source went away would
make reserve forgetting unsafe". The episodes README agrees on redaction
("Forgetting is explicit. Nothing is redacted as a side effect"). But it also
leaves an implementation free to drop episodes that nothing cites, and it
says plainly that a workspace "is not an exhaustive record".

§4's spine bullets describe what every format shares. The author bullet was
changed in 2026-12-24.3 to match DKF, and now overstates for episodes, where
an author is a reference that the format never resolves.

## Goals / Non-Goals

**Goals:**
- §1 and §4 say nothing the episodes README contradicts.
- §1's argument still holds, with dropping placed where it belongs: erasure
  of what nothing depends on.

**Non-Goals:**
- Changing episodes, or arguing that implementations shouldn't drop.
- Describing `source_status` or redaction fields beyond what §1 and §9
  already say.
- Revisiting §12's spine question.

## Decisions

**Treat dropping as erasure, but a bounded kind.** Calling it reserve
forgetting would be wrong, because the trace is gone. But it doesn't
threaten what §1 protects, since only an episode nothing cites can be
dropped, and nothing loses its evidence. It is the reason, already given in
§8, that absence is never evidence. Alternative considered: a draft note
asking whether dropping is compatible with §1. Rejected, because the README
is settled and the paper's own rule about absence already answers it.

**Keep "never a default" for redaction only.** Redaction stays the
deliberate erasure of a trace something may depend on. Dropping is the one
erasure an implementation may make on its own, and only of what nothing
cites. The sentence is split so that each half is true.

**Make the author bullet true of the family, and say what DKF adds.** "A URI
where one is known" is the shape all three formats use. Resolving to a
particular is DKF's, so it is said of particulars by name.

**This is a new edition.** It corrects a position in §1.

## Risks / Trade-offs

- [§1 grows] → Two sentences at most, inside the existing paragraph.
- [The §4 correction undoes part of the last edition's correction] → The
  last edition's point stays (an author is the same person across
  workspaces). Only the claim that every format resolves it to a particular
  is removed.
