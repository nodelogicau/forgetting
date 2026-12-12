## 0. Before starting

- [x] 0.1 Search the episodes.fyi, particulars.fyi and intentions.fyi site
  sources and the three format READMEs for references to *Forgetting* by
  section number. List each, with the number it should become.

## 1. Move the text

- [x] 1.1 Add `<section id="episodic">` with `<h2>7. Episodic memory:
  episodes</h2>` after §6 *Prospective memory: intentions* and before *How
  they meet*.
- [x] 1.2 Move the paragraphs of §8's *Episodic memory* subsection into it,
  in order, and remove the `<h3 id="episodic">`.
- [x] 1.3 *How they meet*: add one sentence to the opening on how episodes is
  coupled (a claim cites an episode; an episode cites nothing in either
  format), and change *The return path*'s "filling the gap in the next
  section" to point back to section 7.
- [x] 1.4 *The gaps* becomes `<h2>9. The gap</h2>`, id `gaps` unchanged.
  Reword "a case for the episodic gap above" to point at section 7.

## 2. Renumber

- [x] 2.1 Headings: *How they meet* 8, *The gap* 9, *From episode to habit*
  10, *Measuring it* 11, *Open questions* 12.
- [x] 2.2 Contents list: add *Episodic memory: episodes* and update the
  numbers.
- [x] 2.3 Every "section N" and "Section N" link names the number of the
  section containing its target id.
- [x] 2.4 `docs/README.md`: the `episodic` row reads *7. Episodic memory:
  episodes*; the `gaps` row reads *9. The gap*; the other numbered rows
  take their new numbers.

## 3. Outside this repository

- [x] 3.1 For each reference found in 0.1, including the episodes README's
  "*Forgetting* §8", draft an issue for its repository with the corrected
  number. Do not file them until the paper is published.

## 4. Verify

- [x] 4.1 A script checks every "section N" link against the section that
  contains its target id; no mismatch.
- [x] 4.2 Every id in `docs/README.md` resolves on the page, and no id was
  renamed or removed.
- [x] 4.3 Static-file rules: no `<script>`, no external stylesheet, font,
  image or `@import`.
- [x] 4.4 Every draft-note label is in its own `aside.draft-note`.
- [x] 4.5 Prose stays one block per paragraph, wrapped near 78 columns.
- [x] 4.6 The moved text is unchanged apart from 1.3 and 1.4: a word diff
  of the episodic paragraphs before and after shows no other edit.
- [x] 4.7 `openspec validate give-episodes-its-own-section --strict`.
