## Context

§4 and §5 describe particulars as it stood before the README added the
`held` evidential and `concludes` on `positions` syntheses. In the README:

- `evidential` is `observed`, `inferred` or `held`. A `held` claim is a
  position that nothing external backs, and it carries no `confidence`:
  writers refuse one and validators fail it, because "a fluent unsourced
  judgement carrying `confidence: 0.9` is the most plausible bad claim it
  will ever hold".
- A synthesis's `method` is `reconciliation` (a fact settled),
  `qualification` (each true in different contexts) or `positions` (a
  disagreement no evidence settles). A `positions` synthesis says whether it
  `concludes`. One that doesn't holds its inputs in tension and records what
  is unresolved.
- A `current` with `concludes: false` "is not a belief: it is identified as
  held open". The `open` set keeps a held tension visible after later
  syntheses absorb it, but `open` "never causes a report or adds to
  priority: a tension held on purpose is not outstanding work". A later claim
  reopens it as it reopens any synthesis.

## Goals / Non-Goals

**Goals:**
- No sentence in §4 or §5 contradicts these rules.
- The paper says why a held tension matters to the person, in its own terms
  (reserve forgetting, quiet until a breakdown).

**Non-Goals:**
- Describing `open`, `concludes` or recall caps as mechanism. The paper
  names what the format does, not its fields, beyond what §4 and §5 already
  name.
- Applying held positions to intentions' desires, which may contradict
  freely and are a different thing. §6 is unchanged.
- Changing particulars.

## Decisions

**Put the argument in §5, after the computable-breakdown paragraph.** That
paragraph says what is surfaced. A held tension is the one thing that stays
visible and is *not* surfaced, so it belongs immediately after, as its
counterpart. Alternative considered: a draft note. Rejected, because the
README is settled and the point is part of the argument.

**Tie it to reserve forgetting, not to Hegel.** §5's Hegel paragraph is
about *Aufhebung*, and the README says a `positions` synthesis "may still
take a position — Aufhebung produces a new position rather than surveying and
declining". A held-open synthesis is the case where it declines on purpose.
The paper says that in one clause and grounds the value of it in §1's reserve
forgetting: a disagreement can be put down without being answered, and
picked up with both sides intact.

**Name `held` in §4's warrant paragraph.** The paragraph already contrasts
`observed` and `inferred` through Burge. `held` completes it: a position
preserves no warrant, because none was acquired, so it carries no
confidence. This is also the README's own reason, in the paper's terms.

**Qualify, don't rewrite, "becomes the new current belief".** The dialectic
paragraph stays as it is, with the three kinds of question added and the
belief clause limited to a synthesis that concludes. The later sentence on
"reconciled or visibly unsettled" gains the third case.

**This is a new edition.** It adds a position to the argument.

## Risks / Trade-offs

- [Field names creep into the prose] → Use `held` and `positions` in code
  type only where §4 and §5 already use `observed` and `inferred`. Otherwise
  describe in words.
- [Overstating quiet] → Say that a new claim reopens a held tension. It is
  quiet only until something new arrives.
