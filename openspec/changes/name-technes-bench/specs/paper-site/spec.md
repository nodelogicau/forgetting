## MODIFIED Requirements

### Requirement: Claims about a format agree with its README
Nothing the page states about what particulars, intentions, episodes or technes does SHALL contradict that format's or profile's README on `main` at the time of publication. The page MAY argue for why a format or profile is as it is. The page SHALL NOT call a format or profile a draft once its README declares a version. Where the page names or gives an example of an intentions terminus, it SHALL treat it as intentions does: a practice the person chooses to keep doing for its own sake, titled as a practice, never as an identity or a task.

#### Scenario: The format sections are checked
- **WHEN** *Semantic memory: particulars* (`semantic`), *Prospective memory: intentions* (`prospective`) and *How they meet* (`how-they-meet`) are read against the particulars and intentions READMEs
- **THEN** no sentence asserts a behaviour the relevant README contradicts

#### Scenario: The episodic passages are checked
- **WHEN** *Episodic memory: episodes* (`episodic`), *How they meet* (`how-they-meet`), the section with id `gaps` and *From episode to habit* (`episode-to-habit`), and Figure 2's description and caption, are read against the episodes README
- **THEN** no sentence asserts a behaviour that README contradicts, and in particular none says that an episode names or cites an intention, or that a harness may attest an act of its own

#### Scenario: The procedural passages are checked
- **WHEN** the sections with ids `gaps` and `episode-to-habit`, and Figure 1's description, are read against the technes README
- **THEN** no sentence asserts a behaviour that README contradicts

#### Scenario: A declared format is searched for
- **WHEN** the page is searched for "draft" near "episodes" or "technes" while their READMEs declare `episodes/0.1` and `technes/0.1`
- **THEN** no occurrence describes either as a draft

#### Scenario: A terminus is named
- **WHEN** the page is searched for "terminus" and "termini", and each passage is read against the intentions README's *A terminus is a practice, not a task*
- **THEN** every example of a terminus is titled as a practice, such as *following through*, none is titled as who the person is, such as *being someone who follows through*, and none calls a terminus a self-understanding

#### Scenario: The bad-faith question is looked for
- **WHEN** *Open questions* (`open-questions`) is read
- **THEN** it does not ask whether a terminus's wording invites bad faith, and *Settled plans and bad faith* (`bad-faith`) says that a terminus is titled as a practice so that it is not read as a fact about who the person is

#### Scenario: A synthesis is described
- **WHEN** *The provenance spine* (`provenance`) and *Semantic memory: particulars* (`semantic`) are read against the particulars README's *What backs a claim*, `DSYNTHESIS` and *Conflict semantics*
- **THEN** no sentence says that every synthesis becomes a belief, a held-open synthesis is described as not a belief and not outstanding work, and a `held` claim is described as a position that carries no confidence

#### Scenario: Erasure and authorship are described for the family
- **WHEN** *Two kinds of forgetting* (`two-forgettings`) and *The provenance spine* (`provenance`) are read against the episodes README's *Source and timestamp*, *Redaction*, *What a workspace does not say* and *When an episode is recorded*
- **THEN** no sentence says that redaction is the family's only erasure, the dropping of an episode nothing cites is named as an implementation's choice that erases only what nothing depends on, no sentence says that every format makes an author a particular, and *History is kept* covers episodes

#### Scenario: The benchmarks are named
- **WHEN** *Measuring it* (`measuring`) and *The formats* in the footer are read against the Status sections of the particulars, intentions, episodes and technes READMEs
- **THEN** every benchmark those sections link is named in *The formats*, and *Measuring it* says what intentions-bench, episodes-bench and technes-bench each measure
