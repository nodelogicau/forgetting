## Why

The paper says procedural memory has no format, and that what it needs is a
way back to its reasons. technes (https://technes.fyi, `technes/0.1`) is now
published and provides that way back: an open profile of Agent Skills that
records what a skill rests on, what it was drawn from, what it replaced, and
whether the person has made it standing practice. The paper left this to "an
implementation profile outside the paper". That profile exists, and the paper
doesn't mention it.

technes also changes the argument. §9 divides procedures by who acts: habits
for the person, skills for the harness, and episodes for the rare things a
person does. But technes is also for procedures a person carries out
themselves. "How did I do this last time?" is a question for episodes until it
has been answered well once. After that the person wants the procedure, with
the episodes behind it. The division that matters is whether a procedure is
still consulted or has withdrawn into habit.

Reading the two together also found places where the paper is out of step with
the technes and episodes READMEs.

## What Changes

- **§9 is rewritten around consulted and withdrawn.** It is headed
  *Procedural memory: the way back*; the ids `gaps` and `procedural` stay.
  - Habits are unchanged: nobody consults them, so only their reason is kept,
    in intentions.
  - Rare procedures are consulted, so they are written down, with their
    reasons, in technes. The sentence arguing against "a procedural format" on
    the ground that the human case is episodic is replaced.
  - Procedural memory still needs no format of its own, now because a written
    procedure already has a form that a person and a harness can both read.
  - The answer to Bainbridge gains the *how*: the person can keep the
    procedure the harness follows, not only the way back to why. Having the
    text is not having the skill (Ryle 1949).
  - Only rare or delegated procedures earn writing down.
  - The skill's pointer to its claims is no longer called informal.
  - The draft note on a harness attesting its own acts is removed. episodes
    has settled it: only a person attests an act, and a harness's use of a
    skill is recorded like any other episode.
- **§10 is corrected and extended.**
  - A procedure goes stale when a claim it names is withdrawn, not when
    something beneath that claim is. The paper currently says the latter.
  - A rule of thumb for a rare occasion becomes a procedure, not a habit.
  - The draft note on occasions is narrowed. A rule whose occasion is a
    condition, such as before any deploy, has a home in a procedure that says
    when to use it. A maxim still has none.
- **Figure 1** shows procedural memory in a third style, as a profile labelled
  technes, neither a format nor a gap.
- **Summary, subtitle, status paragraph, §12, References and footer** name
  technes. Ryle's *The Concept of Mind* (1949) joins the References.
- **Root `README.md`** names episodes, which it has been missing, and technes.
- **Outside this repository**, drafted here and filed after publication: the
  technes README and site cite *Forgetting* §8 and §9, now §9 and §10, and the
  README's *Problem* section describes only harnesses.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - Renamed and modified: *The procedural gap holds for the harness too*
    becomes *Procedural memory keeps a way back, whoever acts*; *The paper
    names no mechanism for procedures* becomes *The paper names technes but
    not its mechanism*.
  - Modified: the requirements on the title block, the figure, agreement with
    each format's README, each format's section, and the root README.

## Impact

- `docs/index.html`: title block, Figure 1 and its CSS, contents list,
  Summary, §9, §10, §12, References, footer, meta description.
- `docs/README.md`: introduction and two rows of the section-id table.
- `README.md`.
- `openspec/specs/paper-site/spec.md`: seven requirements modified on archive,
  two of them renamed.
- No section is added or renumbered, and no id changes. Figure 2 is unchanged.
