## Context

§9 uses Dreyfus and Dreyfus twice. It uses the expert's withdrawal to say a
practised skill needs no store, and the novice to say that someone who takes a
task back starts by following rules. Both are about the person. Exploration
0004 of the executive uses the same account for a harness's acquired skills.
It proposes `exemplars` (episodes chosen as teaching cases, distinct from every
use), outcome tests, and support that tapers by stage.

technes on `main` (`19da42a`) has `drawn_from`, the episodes a skill was
learned from. It has no exemplars and no test field. The paper names technes
but not its mechanism (*The paper names technes but not its mechanism*).

## Goals / Non-Goals

**Goals:**
- §9 says where a written procedure sits in the account, and what moves it
  towards cases.
- §9 says that a harness's skill doesn't withdraw, which its argument for the
  person leaves unsaid.
- The limits are stated: Hubert Dreyfus's own argument, and the dispute over
  the model.
- The answer to Bainbridge says that help tapers along the stages.

**Non-Goals:**
- Saying that technes holds exemplars or chosen cases, or naming any field.
  Whether a profile should distinguish teaching cases from uses is for technes
  to decide.
- Outcome tests. They are for technes and the executive.
- The executive's table of support by stage.
- Correcting exploration 0004's reference to "§8", which is now §9. That is
  the executive's file.

## Decisions

**A paragraph of its own, after the harness paragraph.** The harness paragraph
says a harness's skills are its procedural memory, written in the same
formats. The new paragraph follows from that: if a harness consults a skill
every time, the skill never withdraws, so the question is how it gets better.
Putting it before *Standing practice is the person's* keeps §9's order: what
procedural memory is, how it grows, then who decides.

**Uses, not exemplars.** The paper says the uses behind a procedure, kept as
episodes with what came of them, are what let it move towards cases. That
holds whether or not a profile ever separates teaching cases from uses, and
it agrees with the technes README, where `drawn_from` lists episodes.

**The caveats are in the same paragraph.** A reader who meets the rules-to-cases
claim should meet its limit in the same place. The limit also supports §9's
existing Ryle line: having the text is not having the skill.

**One sentence for teaching.** The help tapering is a consequence of the
account, but the stage-by-stage support is the executive's design. The
sentence also says that a stage belongs to a skill in an area of life, so the
paper doesn't type the person.

**Proposed text.** Subject to editing at implementation:

> **A written procedure starts at the rules.** In Dreyfus and Dreyfus's
> account, expertise grows less by adding rules than by moving from rules to
> cases. The proficient see a situation as like ones they have met, and the
> expert acts from many such cases without consulting rules at all. A
> procedure written as steps is all rules, the novice's end of that path. A
> person's practised skill can travel the whole of it and withdraw. A
> harness's skill doesn't, because the harness reads it at every use. What
> lets it go further is the uses behind it. Kept as episodes with what came of
> them, they turn *how did I do this last time?* into *situations like this
> went well when…*, and the harness's procedural memory then leans on episodic
> memory, as a person's rare procedures do. It goes only so far. Hubert Dreyfus
> argued that a machine following explicit rules can't become expert (Dreyfus
> 1972), and on that argument a written procedure, cases and all, can
> approach expertise but not reach it. The stages are an account, not settled
> science. Later work disputes both that they are discrete and that expertise
> does without rules (Ericsson et al. 1993; Gobet and Chassy 2009).

After "…until practice does its work." in *What the person keeps is the
procedure and the way back*:

> What the harness offers can taper along the same path: the rule at first,
> then what to notice, then the choice left to the person, until there is
> nothing left to teach and the teaching is retired. A stage belongs to a
> skill in one area of the person's life, never to the person.

**This is a new edition.** §9 gains a position.

## Risks / Trade-offs

- [The paragraph reads as a promise that technes supports cases] → It says
  episodes, which technes already names, and no field.
- [Citing the dispute weakens §9's use of the account] → §9 already calls it
  an account. Naming the dispute once keeps the paper honest about what it
  borrows.
- [§9 grows longer] → One paragraph and one sentence. *Most procedures aren't
  worth writing down* still closes the section.
