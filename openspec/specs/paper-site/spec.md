# paper-site Specification

## Purpose

What forgetting.fyi is built from and what it asserts. The page is the Forgetting whitepaper itself, the only copy of it, set as a paper and served as one static file by GitHub Pages.
## Requirements
### Requirement: The site is one static file with no build and no external request
The site SHALL consist of a single hand-written `docs/index.html`, served by GitHub Pages from `docs/` on `main`. The file SHALL contain no `<script>` element and SHALL reference no resource on any other origin: no external stylesheet, font, image, or `@import`. All diagrams SHALL be inline SVG.

#### Scenario: The page is loaded
- **WHEN** `index.html` is opened in a browser with the network inspector recording
- **THEN** exactly one request is made, for the document itself, and no script executes

#### Scenario: A reviewer checks the source
- **WHEN** the file is searched for `<script`, `<link rel="stylesheet"`, `src="http`, `href="http` inside `<link>`, and `@import`
- **THEN** none is found

### Requirement: The custom domain is declared in the repository
`docs/CNAME` SHALL contain exactly `forgetting.fyi`, and `docs/README.md` SHALL record the Pages settings and the DNS records needed to serve it.

#### Scenario: Pages is configured from the repository
- **WHEN** Pages is set to deploy `main` from `/docs`
- **THEN** GitHub reads the custom domain from `docs/CNAME` without it being typed into settings

### Requirement: The page renders in both colour schemes
Colours SHALL be defined as CSS custom properties on `:root`, redefined under `prefers-color-scheme: dark`, and every SVG SHALL take its fills and strokes from those properties.

#### Scenario: The system theme changes
- **WHEN** the operating system switches between light and dark
- **THEN** the page, including the figure and the draft notes, re-renders legibly with no hard-coded colour remaining from the other scheme

### Requirement: The page is the only copy of the whitepaper
`docs/index.html` SHALL carry the full text of the whitepaper, from the Summary through the References, and SHALL be where the paper is edited. `whitepaper.md` SHALL be a stub stating that the paper has moved to https://forgetting.fyi and SHALL NOT carry any of the paper's argument. No script or build step SHALL generate the page from another source.

#### Scenario: A reader opens the old file
- **WHEN** `whitepaper.md` is opened on GitHub
- **THEN** it links to https://forgetting.fyi and contains no section of the paper

#### Scenario: The port is checked
- **WHEN** each paragraph of the page's paper body is read against `whitepaper.md` at the last commit before it became a stub
- **THEN** the wording, section order, quotations and references agree, apart from the paper's title block, which becomes the page's title block

### Requirement: The source keeps prose diffs small
The paper's prose in `docs/index.html` SHALL be one block element per paragraph, wrapped at about 78 columns, with no inline `style` attributes. `docs/README.md` SHALL record this convention.

#### Scenario: A one-word fix is committed
- **WHEN** a single word in a paragraph is changed
- **THEN** the diff touches no more than the wrapped lines of that paragraph

### Requirement: The page opens with a paper's title block
The page SHALL open with a title block, not a product hero: the series name "Forgetting", the title "Remember forward.", the paper's subtitle, an epigraph quoting "It's a poor sort of memory that only works backwards" and crediting the White Queen in Lewis Carroll's *Through the Looking-Glass*, and a status paragraph stating that the paper is a draft, which dated edition it is, with a link to the list of editions, that nothing in it is normative, and linking to https://particulars.fyi, https://intentions.fyi, https://episodes.fyi and https://technes.fyi. The status paragraph SHALL call a format or profile a draft if and only if its README declares no version. The References SHALL list *Through the Looking-Glass*. The title block SHALL contain no buttons or calls to action, and no heading on the page SHALL name a writer.

#### Scenario: A reader arrives
- **WHEN** the page loads at the top on a desktop viewport
- **THEN** the title, subtitle, epigraph and status paragraph are visible without scrolling, and the paper's text follows the figure and contents without anything in between

#### Scenario: The epigraph is traced
- **WHEN** the epigraph's credit is read against the References
- **THEN** *Through the Looking-Glass* is listed there

#### Scenario: A reader follows a sibling link
- **WHEN** the particulars.fyi, intentions.fyi, episodes.fyi or technes.fyi link in the status paragraph is activated
- **THEN** the browser lands on that site

#### Scenario: The status of each sibling is read
- **WHEN** the status paragraph is read while the episodes README declares `episodes/0.1` and the technes README declares `technes/0.1`
- **THEN** the paragraph calls neither a draft, and calls technes a profile

#### Scenario: The edition is read
- **WHEN** the status paragraph is read
- **THEN** it names the edition by its date, and the date's link opens the list of editions

### Requirement: The typography serves reading, not promotion
The page SHALL be set as a paper: a serif system font stack, one left-aligned text column of about 46rem, links in the text colour and underlined, and no accent colour. Colour SHALL be limited to the text, muted-text, rule and background tokens. Draft notes, tables and the figure SHALL be distinguished by rules, italics and weight, not by fills or hues.

#### Scenario: A reviewer checks the palette
- **WHEN** the `:root` custom properties are read
- **THEN** each one is a neutral (background, text, muted text, or rule) in both schemes, and no element uses a colour outside them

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

### Requirement: Draft notes stay visible and marked as open
Every *Draft note* in the paper SHALL be rendered as a distinct element, labelled "Draft note" and styled so that it reads as unsettled, apart from the surrounding argument, in both colour schemes.

#### Scenario: Every note is marked
- **WHEN** the page's draft-note elements and its "Draft note" labels are listed
- **THEN** every label is inside a draft-note element, and every draft-note element carries exactly one label

#### Scenario: A settled note is removed
- **WHEN** the question a draft note raises is settled
- **THEN** the note is removed, its answer is carried in the surrounding argument, and the page still satisfies *Every note is marked*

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

### Requirement: The footer's licence statement agrees with the repository
The footer SHALL state that the whitepaper is released under CC0 1.0 Universal, and this SHALL match the `LICENSE` file and the README's License section.

#### Scenario: The licences are compared
- **WHEN** the footer, `LICENSE`, and the README License section are read together
- **THEN** all three agree

### Requirement: The README points at the site
`README.md` SHALL link to https://forgetting.fyi as the place to read the whitepaper and SHALL NOT link to `whitepaper.md` as the paper. It SHALL name particulars, intentions and episodes as formats and technes as a profile, each with a link.

#### Scenario: A reader opens the README
- **WHEN** the first screen of the README is read
- **THEN** the link to forgetting.fyi is visible

#### Scenario: The family is listed
- **WHEN** the README's introduction is read against the paper's Summary
- **THEN** both name the same formats and the same profile

### Requirement: Every cited work is in the References
Every work the paper's body cites, by author and year or by title, SHALL appear in the References. The References SHALL group works as Philosophy, Psychology, Design, and Agents and evaluation, and SHALL order each group by the work's first publication.

#### Scenario: A citation is traced
- **WHEN** an author named in a parenthetical citation or with a title in the body is looked up in the References
- **THEN** an entry for that work is found

#### Scenario: A group is read
- **WHEN** the entries in one References group are read in order
- **THEN** their first-publication dates do not decrease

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

### Requirement: The paper is published in dated editions
Each edition of the paper SHALL be named by the date it was published, in the form `YYYY-MM-DD`, with a suffix such as `.2` for a later edition on the same day, and SHALL NOT be given a version number. A change to the paper's argument SHALL be published as a new edition, with the edition's date changed in the same commit. A correction to wording, markup or styling MAY be published without one. Each edition SHALL have a git tag of the same name and a release saying what changed in the argument, and a tag SHALL NOT be moved or deleted. Earlier editions SHALL NOT be kept under `docs/`. The footer SHALL say how to cite the paper, by edition and section id. `docs/README.md` SHALL record these rules.

#### Scenario: The argument changes
- **WHEN** a commit on `main` changes a position the paper takes, adds or removes a section, or settles a draft note
- **THEN** the same commit changes the edition's date, and a tag and release with that name follow

#### Scenario: A typo is fixed
- **WHEN** a commit corrects spelling, markup or styling only
- **THEN** the edition's date and tag are unchanged

#### Scenario: An earlier edition is looked up
- **WHEN** a reader follows the link in the status paragraph and opens an earlier edition's release
- **THEN** they can read what changed and open that edition's `docs/index.html`

#### Scenario: A section is cited
- **WHEN** the footer's citation line is read
- **THEN** it gives the current edition and asks for a section's id, not its number

