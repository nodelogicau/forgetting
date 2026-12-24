## Why

intentions now defines a terminus as a practice, not a self-understanding
([9b7c97f](https://github.com/nodelogicau/intentions/commit/9b7c97f),
*README, site: a terminus is a practice, not a task*, 2026-11-21). The
README's *A terminus is a practice, not a task* says the chain ends in "what
the person chooses to keep doing for its own sake", titled *following
through*, "never *follow through on the pack* and never *being someone who
follows through*". The test is whether the title could ever be done. There
are two grounds: Aristotle's activity against movement (*Metaphysics* Θ.6),
and Sartre's bad faith, where titling a terminus as who the person is would
hold them as a fixed thing.

The paper still calls a terminus a "standing self-understanding, titled as a
person rather than a task" and uses *being someone who follows through* as
its example in seven places. That contradicts the README, which the
paper-site spec forbids. The change also settles one of §12's open questions:
*Does a terminus invite bad faith?* asks whether termini should be worded "as
commitments rather than traits, or the wording left to the person". intentions
has answered it, and on the paper's own Sartrean grounds.

## What Changes

- **§1 *Becoming who you are* (`becoming`)**: a terminus is a practice the
  person chooses to keep doing for its own sake, titled as a practice rather
  than an identity or a task, such as *following through*. The Nietzsche
  paragraph keeps its answer to the underground man. The Strawson paragraph
  is reworded: a terminus is a practice in the present tense, not a plot, and
  asks what the person means to keep doing, not how their story goes. That
  answer is stronger, since a practice has no ending to narrate toward. The
  draft note stays open, reworded to name the claim a terminus references
  rather than a terminus that cites evidence.
- **§6 *Prospective memory: intentions* (`prospective`)**: the *Intention*
  rung ends in "a terminus, a practice". The board-pack chain ends "for the
  sake of following through". In *Bad faith* (`bad-faith`), reflection asks of
  each terminus whether the person still means to keep it up, and a sentence
  says the title does the same work as the machinery: a terminus is titled as
  a practice, so it can't be read as *idem*.
- **§7 *Episodic memory: episodes* (`episodic`)**: "nothing for a
  self-understanding to cite" and "the acts a self-understanding such as
  *being someone who follows through* rests on" are reworded to the claim a
  terminus references and the practice *following through*.
- **§8 *How they meet* (`how-they-meet`)**: *The return path* follows the
  README's *Relation to other formats*. A terminus such as *following
  through* may carry an informal `reference` to a claim the person holds
  about what they keep doing, and episodes and the claims citing them are
  what make that claim held rather than aspirational. Bem stays: people infer
  what they keep doing, and who they are, from what they observe themselves
  doing. Under *What a reflection brings*, "a self-understanding whose
  evidence has thinned" becomes the claim a terminus references, and
  Frankfurt's question at the top of the graph becomes "is this still what I
  mean to keep doing?"
- **§9 (`gaps`)**: "A terminus such as *being someone who follows through* is
  finally made real in habit" becomes *following through*. Aristotle's "we
  become just by doing just acts" now fits more closely.
- **§12 *Open questions* (`open-questions`)**: *Does a terminus invite bad
  faith?* is removed, and its answer goes to §6 *Bad faith*.
- **References**: Aristotle, *Metaphysics* Θ.6, if the paper cites it.
- A new edition, dated the day it is published.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`:
  - *Claims about a format agree with its README*: gains a scenario saying
    that the page names and titles termini as intentions does, as practices,
    never as an identity or a task.

## Impact

- `docs/index.html` only. No section id changes, so `docs/README.md` and the
  contents list are unchanged.
- `openspec/specs/paper-site/spec.md`: one requirement, applied on archive.
- Changes the argument, so it is a new edition with its own tag and release.
