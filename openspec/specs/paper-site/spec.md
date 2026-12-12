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
The page SHALL open with a title block, not a product hero: the series name "Forgetting", the title "Remember forward.", the paper's subtitle, an epigraph quoting "It's a poor sort of memory that only works backwards" and crediting the White Queen in Lewis Carroll's *Through the Looking-Glass*, and a status paragraph stating that the paper is a draft, that nothing in it is normative, and linking to https://particulars.fyi, https://intentions.fyi and https://episodes.fyi. The status paragraph SHALL call a format a draft if and only if that format's README declares no version. The References SHALL list *Through the Looking-Glass*. The title block SHALL contain no buttons or calls to action, and no heading on the page SHALL name a writer.

#### Scenario: A reader arrives
- **WHEN** the page loads at the top on a desktop viewport
- **THEN** the title, subtitle, epigraph and status paragraph are visible without scrolling, and the paper's text follows the figure and contents without anything in between

#### Scenario: The epigraph is traced
- **WHEN** the epigraph's credit is read against the References
- **THEN** *Through the Looking-Glass* is listed there

#### Scenario: A reader follows a sibling link
- **WHEN** the particulars.fyi, intentions.fyi or episodes.fyi link in the status paragraph is activated
- **THEN** the browser lands on that format's site

#### Scenario: The status of episodes is read
- **WHEN** the status paragraph is read while the episodes README declares `episodes/0.1`
- **THEN** the paragraph does not call episodes a draft

### Requirement: The typography serves reading, not promotion
The page SHALL be set as a paper: a serif system font stack, one left-aligned text column of about 46rem, links in the text colour and underlined, and no accent colour. Colour SHALL be limited to the text, muted-text, rule and background tokens. Draft notes, tables and the figure SHALL be distinguished by rules, italics and weight, not by fills or hues.

#### Scenario: A reviewer checks the palette
- **WHEN** the `:root` custom properties are read
- **THEN** each one is a neutral (background, text, muted text, or rule) in both schemes, and no element uses a colour outside them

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

### Requirement: The paper has a contents list and stable section ids
A contents list SHALL link to the Summary, every numbered section, and the References. Each of these SHALL carry a hand-chosen `id` that does not change when its heading's wording changes. `docs/README.md` SHALL list the ids as the page's deep-linking interface.

#### Scenario: A sibling deep-links
- **WHEN** a URL of the form `https://forgetting.fyi/#provenance` is opened
- **THEN** the browser scrolls to the provenance section

#### Scenario: A heading is reworded
- **WHEN** a section heading's text is edited
- **THEN** its `id` is unchanged and every id in `docs/README.md` still resolves

### Requirement: Draft notes stay visible and marked as open
Every *Draft note* in the paper SHALL be rendered as a distinct element, labelled "Draft note" and styled so that it reads as unsettled, apart from the surrounding argument, in both colour schemes.

#### Scenario: Every note is marked
- **WHEN** the page's draft-note elements and its "Draft note" labels are listed
- **THEN** every label is inside a draft-note element, and every draft-note element carries exactly one label

#### Scenario: A settled note is removed
- **WHEN** the question a draft note raises is settled
- **THEN** the note is removed, its answer is carried in the surrounding argument, and the page still satisfies *Every note is marked*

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

### Requirement: The footer's licence statement agrees with the repository
The footer SHALL state that the whitepaper is released under CC0 1.0 Universal, and this SHALL match the `LICENSE` file and the README's License section.

#### Scenario: The licences are compared
- **WHEN** the footer, `LICENSE`, and the README License section are read together
- **THEN** all three agree

### Requirement: The README points at the site
`README.md` SHALL link to https://forgetting.fyi as the place to read the whitepaper and SHALL NOT link to `whitepaper.md` as the paper.

#### Scenario: A reader opens the README
- **WHEN** the first screen of the README is read
- **THEN** the link to forgetting.fyi is visible

### Requirement: Every cited work is in the References
Every work the paper's body cites, by author and year or by title, SHALL appear in the References. The References SHALL group works as Philosophy, Psychology, Design, and Agents and evaluation, and SHALL order each group by the work's first publication.

#### Scenario: A citation is traced
- **WHEN** an author named in a parenthetical citation or with a title in the body is looked up in the References
- **THEN** an entry for that work is found

#### Scenario: A group is read
- **WHEN** the entries in one References group are read in order
- **THEN** their first-publication dates do not decrease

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

