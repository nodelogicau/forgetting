## Context

§9 *The gap* argues that procedural memory needs a way back to its reasons,
not a format. Its human case rests on two things: habits, whose reasons
intentions keeps, and rare procedures, which it calls "largely a case for
episodes … rather than a case for a procedural format". Its harness case says
a skill points informally at claims. An earlier change
(`answer-harness-procedural-memory`) deliberately left the mechanism to an
implementation profile.

technes is that profile. It calls itself "a profile, not a format for skills",
cites this paper for that position, and declares `technes/0.1`. Its normative
text already fits a person's own procedures: whoever writes a version gives its
reasons, an act done by hand needs no harness, and standing practice means "the
way things are done for this person". The author of both has confirmed that it
is meant for procedures a person carries out, as well as for harnesses.

## Goals / Non-Goals

**Goals:**
- §9 holds one argument for person and harness, with technes as its answer.
- Nothing the paper says contradicts the technes, episodes, intentions or
  particulars README on `main`.
- The paper's position that procedural memory needs no format of its own
  survives, with a better reason.

**Non-Goals:**
- Describing technes's files, fields or commands. Its README does that.
- Changing technes or episodes. Suggested edits are drafted, not made.
- A new numbered section, a renumbering, or a change to Figure 2.
- Saying how procedures should be benchmarked (§11). technes leaves a
  benchmark to later work.

## Decisions

**Divide by consulted or withdrawn, not by who acts.**

```
              CONSULTED                     WITHDRAWN
  person      yearly renewal, tax return    habit
              → technes                     → intentions (the why)
  harness     skills                        none: it rereads the skill
              → technes
```

This follows from §1. What has withdrawn is out of the person's way already,
and writing its steps down adds nothing. What must be consulted is what a store
can hold. It also puts person and harness under one argument instead of two.
Alternative considered: keep the division by actor and add a sentence on
technes to each half. Rejected because it leaves "rather than a case for a
procedural format" standing beside a tool for exactly that.

The harness's empty cell is about the skills it loads. The paper should not
claim anything there about what a model has learned in training.

**A profile, not a fourth format.** A written procedure already has a form,
the skill, that a person can read and a harness can follow. What was missing is
its reasons. So the paper keeps its claim and technes keeps its description of
itself. Alternative considered: call technes the fourth format, for symmetry.
Rejected because both texts say otherwise.

**A third style in Figure 1.** The procedural box becomes a double outline,
labelled technes and linked to its site, under the heading *the profile*. The
dashed gap style goes, since nothing is drawn as a gap any more. Its line to
the provenance band stays dashed: a skill's own files don't say who wrote them,
and technes records that in acts kept beside the skill. The `<desc>` says so,
and that habits keep their reasons in intentions. Alternatives considered:
leave the gap and mention technes only in §9 (the figure would then
contradict the section), or a solid box (it would claim a format).

**§9 stays after *How they meet*.** technes points at claims and episodes and
nothing points at it, so it reads best once the formats and their coupling are
in place. This also avoids renumbering, which sibling sites cite. The `<h2>`
becomes *Procedural memory: the way back*. The `<h3 id="procedural">` is
reworded to *Consulted or withdrawn* so the two headings don't repeat.

**One task, four holders.** §9 shows the certificate renewal divided between
them, in prose or a small table:

| Question | Held by |
|---|---|
| When is it due, and why do I do it? | intentions |
| What are the steps? | technes |
| Why these steps? | particulars |
| What happened last time? | episodes |

The intention is what brings the procedure up, and that is the moment to find
out whether its reasons still hold.

**The answer to Bainbridge grows, with a limit.** The person can now read the
procedure the harness follows, so a delegated task can be taken back. But the
text is not the skill: Ryle's distinction between knowing how and knowing that
(*The Concept of Mind*, 1949, ch. 2) is the reason, and someone who takes a
task back is a novice following rules, in Dreyfus's terms, until they practise.

**Only rare or delegated procedures earn it.** Without this, the paper would
invite people to write up everything they do, which §12 calls upkeep becoming
the breakdown.

**Correct what makes a procedure stale.** §10 says that when a claim the *rule*
rests on is retracted, the rule goes stale and the skill comes back to the
person. In technes a skill is stale only when a claim it *names* is withdrawn.
A stale claim doesn't make it stale, though a reader may pass that on. The
corrected text has two steps: evidence withdrawn makes the rule stale, and the
rule withdrawn makes the procedure stale. Staleness is reported to the person
and changes nothing by itself.

**Name technes, not its mechanism.** The existing rule against field names,
status values and protocol methods stays, so the paper doesn't date when the
profile does. Ordinary words the paper already uses, such as draft, trial,
standing practice and retired, are not status values.

## Risks / Trade-offs

- [The paper claims a human use that technes's *Problem* section doesn't
  mention] → Nothing there contradicts it, and the normative text allows it.
  An informative edit is drafted for the technes repository.
- [A `SKILL.md` is written for harnesses, and people may not want to follow
  one] → The paper says the form is readable by both, not that it is the best
  one for a person.
- ["No format of its own" may look like hair-splitting beside a published
  profile] → §9 says plainly what technes adds and what it leaves as it was.
- [technes is at 0.1 and may change] → Naming no fields limits the exposure,
  and *Claims about a format agree with its README* now covers it.

## Open Questions

- Should the paper say what it means to keep a practice after its reason is
  withdrawn? §6 suggests an answer, that it is a fresh avowal and needs the
  reasons it now rests on. technes has this open (`SPEC-FEEDBACK.md` item 42
  in technes-cli), so this change leaves it out.
- An episode doesn't name the skill that was used, so a bad outcome can't be
  walked forward to the version that produced it. Both READMEs choose this.
  Whether the paper should name it as a limit is left for later.
