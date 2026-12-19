## ADDED Requirements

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

## MODIFIED Requirements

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
