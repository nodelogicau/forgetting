## Why

The paper changes, and the page doesn't say so. Its status paragraph gives the
day the draft was started, not when its argument last changed. §9 has just
gone from calling rare procedures a case for episodes to naming technes, and
anyone who cited the earlier position now links to a page that says something
else. technes cites the paper for its central claim, and nothing records which
text it relied on. The old text survives only in the git log.

## What Changes

- The paper is published in **dated editions**, such as 2026-12-20, not under
  version numbers.
- The status paragraph names the edition and links to the list of editions.
- The footer says how to cite the paper: the edition, and a section's id
  instead of its number.
- Each edition is a git tag and a GitHub release. The release says what
  changed in the argument, so the list of releases is the changelog.
- A change to the argument makes a new edition. A correction to wording,
  markup or styling doesn't.
- The text before technes is tagged afterwards as the edition of 2026-12-12,
  so that the earlier §9 can be found.
- `docs/README.md` records the rule and the steps.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `paper-site`: one requirement added, *The paper is published in dated
  editions*, and the title block requirement modified to name the edition.

## Impact

- `docs/index.html`: status paragraph and footer. No change to the argument,
  any section, or any id.
- `docs/README.md`: a new *Editions* section.
- The GitHub repository: two tags and two releases, made only after the page
  is published and the author agrees.
