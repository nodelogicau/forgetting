## Why

The paper's account of particulars predates two parts of the DKF README on
`main`: the `held` evidential, for a claim nothing external backs, and
`positions` syntheses that may set `concludes: false`
([a4e2c14](https://github.com/nodelogicau/particulars/commit/a4e2c14),
*Let a positions synthesis say whether it concludes*; and
[d69ac04](https://github.com/nodelogicau/particulars/commit/d69ac04),
*Report held tensions and cut matches under a recall cap*). §5 says a
synthesis "becomes the new current belief", but the README says "a `current`
carrying `concludes: false` is not a belief: it is identified as **held
open**". So the paper contradicts the README in one sentence, and the
paper-site spec forbids that.

The gap is also one the paper's own argument should fill. A tension held on
purpose "is not outstanding work": it stays visible but is never reported as
a conflict. That is reserve forgetting applied to disagreement. The person
can stop trying to settle a question no evidence will settle, without
pretending it is settled.

## What Changes

- **§4 *The provenance spine* (`provenance`)**: the paragraph on warrant
  (Burge) names the third evidential. A `held` claim is a position. Nothing
  external backs it, so it preserves no warrant and carries no confidence,
  since a number on it would assert weight without warrant.
- **§5 *Semantic memory: particulars* (`semantic`)**:
  - The dialectic paragraph says what kind of question a synthesis settles:
    a fact (`reconciliation`), a difference of context (`qualification`), or
    a disagreement no evidence settles (`positions`). "Becomes the new
    current belief" is qualified so that it holds only for a synthesis that
    concludes.
  - A new paragraph after the computable-breakdown paragraph: a `positions`
    synthesis may conclude or hold its inputs open, saying what is
    unresolved. A held-open synthesis is not a belief. It stays in view as
    `open`, but a tension held on purpose is not reported as outstanding
    work, so it is quiet until a new claim reopens it. This is reserve
    forgetting of a disagreement (§1, `two-forgettings`): the question is put
    down without being answered, and can be picked up with both sides
    intact.
  - "Every later reader gets a belief that is either reconciled or visibly
    unsettled" gains the third case, held open on purpose.
- A new edition, dated the day it is published.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *Claims about a format agree with its README*: gains a scenario saying
    that the page doesn't call every synthesis a belief, and names held
    positions and held-open syntheses as particulars does.

## Impact

- `docs/index.html` only: §4 and §5. No section id changes.
- `openspec/specs/paper-site/spec.md`: one requirement, applied on archive.
- Changes the argument, so it is a new edition with its own tag and release.
