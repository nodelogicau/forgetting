## MODIFIED Requirements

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

### Requirement: The figure shows the kinds of memory over the provenance spine
The title block's figure SHALL show four kinds of memory. Three SHALL be drawn as formats in the solid style: semantic, labelled particulars; prospective, labelled intentions; and episodic, labelled episodes. One SHALL be drawn as a gap, in a visibly different style: procedural. An element SHALL carry a visible *draft* tag inside its box if and only if its format's README declares no version. The figure SHALL show provenance as a band beneath all four. The particulars, intentions and episodes elements SHALL link to their sites. The SVG SHALL carry a `<title>` and `<desc>`, and the `<desc>` and the caption SHALL agree with the drawing about which kinds are formats, which if any is a draft, and which is the gap.

#### Scenario: The diagram is read
- **WHEN** the figure is read while all three formats declare a version
- **THEN** three kinds appear as formats with no draft tag, one appears as a gap, and provenance spans all four

#### Scenario: The diagram is read against the paper
- **WHEN** each label is compared with §2, §4 and §8
- **THEN** no label says something those sections do not

#### Scenario: A reader follows a format in the figure
- **WHEN** the particulars, intentions or episodes label in the figure is activated
- **THEN** the browser lands on that format's site

### Requirement: Claims about a format agree with its README
Nothing the page states about what particulars, intentions or episodes does SHALL contradict that format's README on `main` at the time of publication. The page MAY argue for why a format is as it is. The page SHALL NOT call a format a draft once its README declares a version.

#### Scenario: The format sections are checked
- **WHEN** §5, §6 and §7 are read against the particulars and intentions READMEs
- **THEN** no sentence asserts a behaviour the relevant README contradicts

#### Scenario: The episodic passages are checked
- **WHEN** §7, §8 and §9, and Figure 2's description and caption, are read against the episodes README
- **THEN** no sentence asserts a behaviour that README contradicts, and in particular none says that an episode names or cites an intention

#### Scenario: A declared format is searched for
- **WHEN** the page is searched for "draft" near "episodes" while the episodes README declares `episodes/0.1`
- **THEN** no occurrence describes episodes as a draft
