## 1. The page

- [x] 1.1 Status paragraph: "Draft, edition of <date>", with the date of
  publication, linked to the repository's releases. Keep when and where it was
  started.
- [x] 1.2 Footer: one line on how to cite, giving the edition and a section's
  id, with `#procedural` as the example.

## 2. The rule

- [x] 2.1 `docs/README.md`: an *Editions* section saying what makes an
  edition, that the edition line changes in the same commit, the steps to tag
  and release, and that tags are never moved.

## 3. Verify

- [x] 3.1 The date in the status paragraph and the footer agree.
- [x] 3.2 The title, subtitle, epigraph and status paragraph still fit above
  the fold on a desktop viewport, in light and dark, and wrap at phone width.
- [x] 3.3 Static-file rules hold, no id has changed, and the paper's sections
  are untouched.
- [x] 3.4 `openspec validate add-dated-editions --strict`.

## 4. Publish

Each step is outward-facing. Do it only when the author says so.

- [x] 4.1 Commit and push, and check that the live page shows the edition.
- [x] 4.2 Tag `12102ca` as `2026-12-12` and release it, noting that it is the
  last text before technes and carries no edition line.
- [x] 4.3 Tag the published commit with its edition's date and release it,
  saying what changed in the argument since 2026-12-12.
- [x] 4.4 Follow the status paragraph's link and check that both editions are
  listed and their text can be opened.
