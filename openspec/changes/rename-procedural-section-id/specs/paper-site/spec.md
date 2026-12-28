## MODIFIED Requirements

### Requirement: The figure shows the kinds of memory over the provenance spine
The title block's figure SHALL show four kinds of memory. Three SHALL be drawn as formats in the solid style: semantic, labelled particulars; prospective, labelled intentions; and episodic, labelled episodes. Procedural SHALL be drawn as a profile, labelled technes, in a style visibly different from the formats'. No kind SHALL be drawn or described as a gap. An element SHALL carry a visible *draft* tag inside its box if and only if its README declares no version. The figure SHALL show provenance as a band beneath all four. The particulars, intentions, episodes and technes elements SHALL link to their sites. The SVG SHALL carry a `<title>` and `<desc>`, and the `<desc>` and the caption SHALL agree with the drawing about which kinds are formats, which is a profile, and which if any is a draft. The `<desc>` SHALL say that a habit's reason is kept in intentions.

#### Scenario: The diagram is read
- **WHEN** the figure is read while all three formats and technes declare a version
- **THEN** three kinds appear as formats and one as a profile, none has a draft tag, and provenance spans all four

#### Scenario: The diagram is read against the paper
- **WHEN** each label is compared with the sections with ids `memory`, `provenance`, `episodic` and `procedural-memory`
- **THEN** no label says something those sections do not

#### Scenario: A reader follows a label in the figure
- **WHEN** the particulars, intentions, episodes or technes label in the figure is activated
- **THEN** the browser lands on that site

### Requirement: The paper has a contents list and stable section ids
A contents list SHALL link to the Summary, every numbered section, and the References. Each of these SHALL carry a hand-chosen `id` that does not change when its heading's wording changes. An id that is replaced SHALL keep resolving, on an element at the start of the same section, so that links made before the change still land there. `docs/README.md` SHALL list the ids as the page's deep-linking interface.

#### Scenario: A sibling deep-links
- **WHEN** a URL of the form `https://forgetting.fyi/#provenance` is opened
- **THEN** the browser scrolls to the provenance section

#### Scenario: A heading is reworded
- **WHEN** a section heading's text is edited
- **THEN** its `id` is unchanged and every id in `docs/README.md` still resolves

#### Scenario: A replaced id is opened
- **WHEN** a URL ending `#gaps` is opened
- **THEN** the browser lands at the start of *Procedural memory: the way back*, whose section id is `procedural-memory`, and `docs/README.md` lists `gaps` as kept for old links

### Requirement: Claims about a format agree with its README
Nothing the page states about what particulars, intentions, episodes or technes does SHALL contradict that format's or profile's README on `main` at the time of publication. The page MAY argue for why a format or profile is as it is. The page SHALL NOT call a format or profile a draft once its README declares a version. Where the page names or gives an example of an intentions terminus, it SHALL treat it as intentions does: a practice the person chooses to keep doing for its own sake, titled as a practice, never as an identity or a task.

#### Scenario: The format sections are checked
- **WHEN** *Semantic memory: particulars* (`semantic`), *Prospective memory: intentions* (`prospective`) and *How they meet* (`how-they-meet`) are read against the particulars and intentions READMEs
- **THEN** no sentence asserts a behaviour the relevant README contradicts

#### Scenario: The episodic passages are checked
- **WHEN** *Episodic memory: episodes* (`episodic`), *How they meet* (`how-they-meet`), the section with id `procedural-memory` and *From episode to habit* (`episode-to-habit`), and Figure 2's description and caption, are read against the episodes README
- **THEN** no sentence asserts a behaviour that README contradicts, and in particular none says that an episode names or cites an intention, or that a harness may attest an act of its own

#### Scenario: The procedural passages are checked
- **WHEN** the sections with ids `procedural-memory` and `episode-to-habit`, and Figure 1's description, are read against the technes README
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

### Requirement: Each format has its own section
The paper SHALL give each format a numbered section of its own, in the order semantic memory and particulars (`semantic`), prospective memory and intentions (`prospective`), episodic memory and episodes (`episodic`), and SHALL place *How they meet* (`how-they-meet`) directly after them. Procedural memory, the one kind held by a profile and not a format, SHALL have its own numbered section, *Procedural memory: the way back* (`procedural-memory`), after *How they meet*. Every in-text reference of the form "section N" SHALL name the number of the section that contains the id it links to.

#### Scenario: The contents list is read
- **WHEN** the contents list is read in order
- **THEN** *Semantic memory: particulars*, *Prospective memory: intentions* and *Episodic memory: episodes* are consecutive numbered entries, followed by *How they meet* and then *Procedural memory: the way back*

#### Scenario: An old deep link to episodic memory is opened
- **WHEN** a URL ending `#episodic` is opened
- **THEN** the browser lands on the start of *Episodic memory: episodes*

#### Scenario: An old deep link to procedural memory is opened
- **WHEN** a URL ending `#procedural-memory`, `#gaps` or `#procedural` is opened
- **THEN** the browser lands in *Procedural memory: the way back*

#### Scenario: The procedural section is read
- **WHEN** the section with id `procedural-memory` is read
- **THEN** its subject is procedural memory, and it refers to episodic memory as a format with its own section, not as a gap

#### Scenario: The cross-references are checked
- **WHEN** each link whose text is "section N" or "Section N" is followed
- **THEN** its target id lies in the section numbered N

### Requirement: Procedural memory keeps a way back, whoever acts
The paper SHALL divide procedures by whether they are consulted or have withdrawn into habit, not by whether a person or a harness carries them out. It SHALL say that a habit keeps its reason in intentions, and that a procedure still consulted, whether a person's rare procedure or a harness's skill, is written down with its reasons, for which it names technes. It SHALL say that procedural memory needs no format of its own because a written procedure already has a form, and that what it lacked was its reasons: the rules of thumb it relies on are claims with a basis, and the uses behind it are episodes. It SHALL say that making a procedure standing practice is the person's act or a policy the person set. It SHALL say that, in Dreyfus and Dreyfus's account, a procedure written as steps is at the rule end, that a harness's skill does not withdraw because the harness consults it at every use, that the uses behind a procedure, kept as episodes, are what let it move towards cases, and that on Hubert Dreyfus's own argument a written procedure can approach expertise but not reach it.

#### Scenario: Procedural memory is read
- **WHEN** the section with id `procedural-memory` is read
- **THEN** it says that technes serves procedures a person carries out as well as a harness's skills, and that habits stay with intentions

#### Scenario: A rare procedure is followed through
- **WHEN** the passage on rare procedures is read
- **THEN** it says what intentions, technes, particulars and episodes each hold for one such procedure, and does not say that the human case is a case for episodes instead of written procedures

#### Scenario: Avowal is checked for procedures
- **WHEN** *Consulted or withdrawn* (`procedural`) is read against the avowal over attribution of *The provenance spine* (`provenance`)
- **THEN** it says that a harness may draft and try a procedure, but that only the person, or a policy the person set, makes it standing practice, and that a retired procedure keeps its trace

#### Scenario: Delegation is answered
- **WHEN** the passage answering Bainbridge is read
- **THEN** it says that the person can keep both the procedure and the way back to its reasons, and that having the text is not having the skill. It also says that what the harness offers can taper as the person's skill grows until the teaching is retired, a stage belonging to a skill in one area of the person's life and never to the person

#### Scenario: A procedure's reason is withdrawn
- **WHEN** *Its breakdown* in *From episode to habit* (`episode-to-habit`) is read
- **THEN** it says that a procedure goes stale when a claim it names is withdrawn, that a claim beneath that one being withdrawn makes the rule stale and not the procedure, and that staleness is reported to the person and changes nothing by itself

#### Scenario: Upkeep is bounded
- **WHEN** the section with id `procedural-memory` is read
- **THEN** it says that only rare or delegated procedures are worth writing down

#### Scenario: Stages of skill are applied to a harness's skills
- **WHEN** *Consulted or withdrawn* (`procedural`) is read
- **THEN** it says that a written procedure is at the rule end of the account and moves towards cases through the episodes behind it, it states Hubert Dreyfus's argument that a machine following rules can't become expert, it says the stages are disputed, and it does not say that technes holds exemplars or name any field for them

### Requirement: The paper names technes but not its mechanism
The paper SHALL name technes as the profile that gives a written procedure its reasons, and SHALL call it a profile, not a format. It SHALL NOT name a protocol method, a file-format field, a status value, a command or a registry for doing so; those are left to the technes README. It MAY name the Agent Skills format or the MCP Skills extension as examples of how harnesses hold skills. Ordinary words such as draft, trial, standing practice and retired are not status values.

#### Scenario: The procedural passages are searched
- **WHEN** the sections with ids `procedural-memory`, `episode-to-habit` and `open-questions` are searched for the names of technes's fields, frontmatter keys, protocol methods, commands or tools
- **THEN** none is found

#### Scenario: technes is described
- **WHEN** every mention of technes on the page is read
- **THEN** none calls it a format, or the fourth format

#### Scenario: A cited specification is traced
- **WHEN** the body cites the Agent Skills specification or the MCP Skills extension
- **THEN** the work is listed under *Agents and evaluation* in the References, ordered by first publication
