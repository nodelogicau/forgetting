## ADDED Requirements

### Requirement: Each format has its own section
The paper SHALL give each format a numbered section of its own, in the order semantic memory and particulars (`semantic`), prospective memory and intentions (`prospective`), episodic memory and episodes (`episodic`), and SHALL place *How they meet* (`how-they-meet`) directly after them. Procedural memory, the one kind without a format, SHALL have its own numbered section, *The gap* (`gaps`), after *How they meet*. Every in-text reference of the form "section N" SHALL name the number of the section that contains the id it links to.

#### Scenario: The contents list is read
- **WHEN** the contents list is read in order
- **THEN** *Semantic memory: particulars*, *Prospective memory: intentions* and *Episodic memory: episodes* are consecutive numbered entries, followed by *How they meet* and then *The gap*

#### Scenario: An old deep link to episodic memory is opened
- **WHEN** a URL ending `#episodic` is opened
- **THEN** the browser lands on the start of *Episodic memory: episodes*

#### Scenario: The gap section is read
- **WHEN** the section with id `gaps` is read
- **THEN** it treats procedural memory only, and refers to episodic memory as a format with its own section, not as a gap

#### Scenario: The cross-references are checked
- **WHEN** each link whose text is "section N" or "Section N" is followed
- **THEN** its target id lies in the section numbered N

## MODIFIED Requirements

### Requirement: The figure shows the kinds of memory over the provenance spine
The title block's figure SHALL show four kinds of memory. Three SHALL be drawn as formats in the solid style: semantic, labelled particulars; prospective, labelled intentions; and episodic, labelled episodes. One SHALL be drawn as a gap, in a visibly different style: procedural. An element SHALL carry a visible *draft* tag inside its box if and only if its format's README declares no version. The figure SHALL show provenance as a band beneath all four. The particulars, intentions and episodes elements SHALL link to their sites. The SVG SHALL carry a `<title>` and `<desc>`, and the `<desc>` and the caption SHALL agree with the drawing about which kinds are formats, which if any is a draft, and which is the gap.

#### Scenario: The diagram is read
- **WHEN** the figure is read while all three formats declare a version
- **THEN** three kinds appear as formats with no draft tag, one appears as a gap, and provenance spans all four

#### Scenario: The diagram is read against the paper
- **WHEN** each label is compared with *Memory, briefly* (`memory`), *The provenance spine* (`provenance`), *Episodic memory: episodes* (`episodic`) and *The gap* (`gaps`)
- **THEN** no label says something those sections do not

#### Scenario: A reader follows a format in the figure
- **WHEN** the particulars, intentions or episodes label in the figure is activated
- **THEN** the browser lands on that format's site

### Requirement: Claims about a format agree with its README
Nothing the page states about what particulars, intentions or episodes does SHALL contradict that format's README on `main` at the time of publication. The page MAY argue for why a format is as it is. The page SHALL NOT call a format a draft once its README declares a version.

#### Scenario: The format sections are checked
- **WHEN** *Semantic memory: particulars* (`semantic`), *Prospective memory: intentions* (`prospective`) and *How they meet* (`how-they-meet`) are read against the particulars and intentions READMEs
- **THEN** no sentence asserts a behaviour the relevant README contradicts

#### Scenario: The episodic passages are checked
- **WHEN** *Episodic memory: episodes* (`episodic`), *How they meet* (`how-they-meet`) and *From episode to habit* (`episode-to-habit`), and Figure 2's description and caption, are read against the episodes README
- **THEN** no sentence asserts a behaviour that README contradicts, and in particular none says that an episode names or cites an intention

#### Scenario: A declared format is searched for
- **WHEN** the page is searched for "draft" near "episodes" while the episodes README declares `episodes/0.1`
- **THEN** no occurrence describes episodes as a draft

### Requirement: The procedural gap holds for the harness too
The paper SHALL treat a harness's procedural memory as it treats a person's: as needing a way back to its reasons, not a format. It SHALL say that the rules of thumb a skill relies on are claims with a basis and that the uses behind them are episodes, both from the harness's standpoint, and that making a procedure standing practice is the person's act or a policy the person set.

#### Scenario: Procedural memory is read
- **WHEN** *Procedural memory* (`procedural`) is read
- **THEN** it says that a harness's skills are its procedural memory, that they need no format of their own, and that the reasons behind a skill are held as claims and episodes written by the harness

#### Scenario: Avowal is checked for procedures
- **WHEN** *Procedural memory* (`procedural`) is read against the avowal over attribution of *The provenance spine* (`provenance`)
- **THEN** it says that a harness may draft and try a procedure, but that only the person, or a policy the person set, makes it standing practice, and that a retired procedure keeps its trace

#### Scenario: A skill's reason is retracted
- **WHEN** *Its breakdown* in *From episode to habit* (`episode-to-habit`) is read
- **THEN** it says that a skill resting on a retracted claim goes stale and surfaces to the person as a breakdown, as a rule of thumb does

#### Scenario: The question is no longer open
- **WHEN** *Open questions* (`open-questions`) and the draft notes in *From episode to habit* (`episode-to-habit`) are read
- **THEN** neither asks whether the harness's procedural memory belongs in the family, and *Procedural memory* and *From episode to habit* carry the answer

#### Scenario: The figure still shows a gap
- **WHEN** Figure 1 and its `<desc>` are read against *Procedural memory* (`procedural`)
- **THEN** procedural memory is still drawn as the gap, and the `<desc>` says it needs a way back to its reasons for a person or a harness

### Requirement: The paper names no mechanism for procedures
The paper SHALL argue where a procedure's reasons are kept without naming a protocol, a file-format field, a status value or a registry for doing so. It MAY name the Agent Skills format or the MCP Skills extension as examples of how harnesses hold skills. How a skill links to its claims and episodes SHALL be left to an implementation profile outside the paper.

#### Scenario: The procedural passages are searched
- **WHEN** *The gap* (`gaps`), *From episode to habit* (`episode-to-habit`) and *Open questions* (`open-questions`) are searched for frontmatter keys, protocol method names, status values or a registry's tool names
- **THEN** none is found

#### Scenario: A cited specification is traced
- **WHEN** the body cites the Agent Skills specification or the MCP Skills extension
- **THEN** the work is listed under *Agents and evaluation* in the References, ordered by first publication
