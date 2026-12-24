## Context

§11 describes each sibling benchmark in a sentence or two, after the
LongMemEval mapping: intentions-bench, then episodes-bench ("does the same
for episodes"). particulars-bench appears only in a draft note about the
category mapping. technes-bench now exists, with two development reports
(Haiku 5.5, run on a subscription, not on the API). Its README asks two
things: does the agent do what the profile asks, and do recorded reasons do
better than prose?

## Goals / Non-Goals

**Goals:**
- §11 and the footer name technes-bench as they name the others.
- §11 says why its prose comparison matters to the paper.
- §1's draft note agrees with §9 and §10 about whose procedures are kept and
  how they break down.

**Non-Goals:**
- Quoting technes-bench's numbers. They are development runs on a
  subscription, and the README says not to quote them as API results.
- Settling §11's particulars-bench draft note.
- Changing §1's table of breakdown modes.

## Decisions

**Name the prose arm, not the scores.** The comparison between recorded
reasons and reasons written into a skill's text tests §9's position
directly: if prose did as well, a way back would add nothing. The paper says
what is being tested and doesn't report a result. Alternative considered:
leaving the comparison out. Rejected, because it is the one benchmark
question that bears on the argument and not only on conformance.

**Follow episodes-bench's sentence shape.** "technes-bench does the same for
technes: …" keeps §11's paragraph parallel.

**Rewrite the §1 sentence in place.** It sits in a list of settled points in
a draft note. The note stays, and only the sentence changes: a procedure,
either a person's or a harness's, is conspicuous when it stops working and
outlived when its reason goes.

**This is a new edition.** §11 gains a position about what the benchmark
tests.

## Risks / Trade-offs

- [The bench changes its scenarios] → The paper names the questions from the
  bench's README, not its scenario list, so they're less likely to change.
