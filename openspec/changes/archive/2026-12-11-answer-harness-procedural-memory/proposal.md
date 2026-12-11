## Why

The paper leaves the harness's procedural memory open in two places. §11
asks whether it belongs in the family, "a format of their own, or … an
implementation concern, like an index", and a draft note at the end of §9
asks whether the chain answers that, now that a rule of thumb can cite its
basis. Harnesses are starting to write and revise their own skills, and the
MCP Skills extension (SEP-2640, Final) now serves skills to hosts, so the
question has stopped being hypothetical: an agent that improves its use of
tools is accumulating procedural memory that the person may later need to
read, question or take over.

The answer the paper's own argument gives is the one it already gives for
people. Procedural memory needs a way back to its reasons, not a format. A
skill keeps its form (it is a procedure, not a belief), and the reasons it
rests on go where reasons already go: the rules of thumb in it are claims,
each with its basis, and the uses and outcomes that taught them are
episodes, written with the harness as author and standpoint. Keeping the
harness's procedures in a separate, agent-only memory would cut exactly the
chain that answers Bainbridge's irony, because the person could no longer
see why the agent does what it does.

## What Changes

- §8 *Procedural memory*: the paragraph *Agent skills are delegation* gains
  the answer. A harness's skills are its procedural memory, held like a
  person's: no format; each rule of thumb a skill relies on is a claim with a
  basis, and each use worth keeping is an episode, both from the harness's
  standpoint. A skill names the claims it rests on.
- §8: a new paragraph on the person's part, following §4's avowal over
  attribution. A harness may draft a procedure and try it, but making it
  standing practice is the person's act or a policy the person set, and a
  retired procedure is set aside with its trace kept, not erased.
- §8: legibility as the answer to delegation's cost. The person cannot keep
  a skill they delegated, but they can keep the way back to why the harness
  does it, which is what lets them step in or decide not to.
- §9 *Its breakdown*: when a claim a skill rests on is retracted, the skill
  goes stale and surfaces as a breakdown, as a rule of thumb does. The draft
  note asking whether the chain answers §11 is removed, its answer carried in
  §8 and §9.
- §11: the open question *Does the harness's procedural memory belong in the
  family?* is removed. *Agent or person?* gains a sentence: the same formats,
  with the harness as subject and author.
- Summary: the sentence on procedural memory extends to the harness.
- Figure 1 is unchanged: procedural memory stays the gap. Its `<desc>` gains
  "for a person or a harness" so the drawing and the new text agree.
- The paper names no protocol, file format field or registry. How a skill
  links to its claims and episodes in practice (frontmatter keys, a status
  lifecycle, an MCP skill registry) is left to an implementation profile
  outside this repository.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`: two requirements added.
  - *The procedural gap holds for the harness too*: the paper treats the
    harness's procedural memory as needing a way back to its reasons and no
    format, keeps avowal with the person, and settles the §11 question and
    the §9 draft note.
  - *The paper names no mechanism for procedures*: no protocol, field, status
    value or registry for linking skills to their reasons; that is left to an
    implementation profile.

## Impact

- `docs/index.html` only: Summary, Figure 1 `<desc>`, §8, §9, §11. No new
  section and no id changes, so `docs/README.md` is unchanged. If §8 gains a
  subsection heading, its id is added to `docs/README.md`.
- `openspec/specs/paper-site/spec.md`: two requirements added on archive.
- References: Bainbridge (1983) is already listed. If the text cites the MCP
  Skills extension or the Agent Skills specification, each is added under
  *Agents and evaluation*.
