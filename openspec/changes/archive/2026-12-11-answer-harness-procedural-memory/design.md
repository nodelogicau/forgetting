## Context

§8 already argues that a person's procedural memory needs a way back to its
reasons rather than a format, and §9 builds that way back: habit, recurring
intention, rule of thumb, episode. The harness's procedures are left as an
open question in §11 and a draft note in §9. This change answers both with
the argument the paper already has. The paper-site spec constrains it: one
static file, one block per paragraph near 78 columns, stable ids, draft notes
for anything unsettled, and agreement with each format's README.

## Goals / Non-Goals

**Goals:**
- The answer reads as a consequence of §8 and §9, not a new position. Each
  addition either extends an existing paragraph or replaces a question with
  its answer.
- Everything said about how a claim cites its basis, or how an episode
  carries its standpoint, agrees with the particulars and episodes READMEs on
  `main`.
- The person's part is explicit: avowal over attribution (§4) applies to a
  procedure becoming standing practice.

**Non-Goals:**
- A new numbered section, a new figure, or a change to Figure 1's drawing.
  Procedural memory stays the gap; only its `<desc>` widens to the harness.
- Mechanics. No frontmatter keys, status values, registry tools or protocol
  methods. Those belong in an implementation profile, which can cite §8 as
  its rationale. The paper is non-normative and should stay true when MCP and
  the Agent Skills format change.
- Benchmarks. Whether §10 should name a measure for harness procedures is
  left for later.

## Decisions

**A skill is not a claim; its rules are.** The §9 draft note suggests skills
might belong "as claims on the spine". A claim is one falsifiable statement,
and a skill is know-how: a sequence of steps, choices and tools. Recording a
skill as a claim would stretch the claim shape until it stops being one.
Instead the skill keeps its own form and the rules of thumb it relies on
(*tool X pages silently past 100 results*) are claims with a basis, exactly
as §9's rules are. The skill points at them. Alternative considered: skills
as claims, rejected for the reason above.

**No fourth format.** A harness's skills already have a form, and the
missing part is the reasons, which particulars and episodes already hold. A
procedural format would duplicate the spine for no new kind of memory.
Alternative considered: a format of its own, the first branch of §11's
question, rejected for the same reason §8 gives for people.

**Not a separate agent memory.** The same formats, with the harness as
author and standpoint. Keeping the harness's procedural memory apart would
cut the chain the person needs to see why the harness does something, which
is the only answer the paper can give to Bainbridge's irony: the person
can't keep a delegated skill, but they can keep the way back to its reasons.
This also gives §11's *Agent or person?* a partial answer, so that bullet is
edited rather than left as is. Alternative considered: an isolated
agent-only store, rejected because it makes the harness's practice
illegible to the person.

**Standing practice is the person's act.** §4 lets the harness draft but
not firm an intention. The procedural analogue is that a harness may draft a
procedure and try it, but making it the way things are done is the person's
act or a policy the person set. Retiring a procedure sets it aside with its
trace, following the paper's reserve-forgetting rule.

**Where it goes.** The answer lands in §8 (the claim and the person's part)
and §9 *Its breakdown* (staleness), because those are where the human case
is made. §11 loses the question. The Summary sentence on procedural memory
widens by a clause.

## Risks / Trade-offs

- [The episodes README may restrict who can be a standpoint, or treat a
  harness's record of its own act differently from a person's] → Read the
  README's `standpoint` and *Self-attested acts* sections before writing. The
  self-attestation rule is about a harness recording the *person's* acts; a
  harness's own use of a skill is its own act. If the README doesn't say so,
  phrase §8 so it asserts nothing the README doesn't, and add a draft note.
- [particulars' `basis` may not be the right way to say a skill rests on a
  claim, since a skill isn't a claim] → The paper says the skill *points at*
  the claims, informally, as an intention points at a rule in §7. It does
  not say a skill has a `basis`.
- [Settling the question may read as closing the family to procedural
  formats for good] → The text says why no format is needed now, in the same
  conditional terms §8 uses for people, and the gap stays drawn in Figure 1.
- [Naming MCP or Agent Skills dates the paper] → Mention them, if at all, as
  examples of how harnesses hold skills, with a citation, never as part of
  the argument.
