## Why

episodes declared `episodes/0.1` on 2026-12-05
([release](https://github.com/nodelogicau/episodes/releases/tag/v0.1)). The
paper still calls it a draft in ten places, Figure 1 still carries a *draft*
tag, and §8's draft note asks for exactly this check: "Check this section
against its README when it reaches `episodes/0.1`." The paper-site spec ties
the draft wording to "while the episodes README declares nothing", which is no
longer true.

The declared text also settles things the paper's argument depends on and
doesn't yet say:

- **Self-attested acts.** Much of what a person does leaves no record. v0.1
  records such an act only on the person's explicit attestation, never from
  what a harness infers. That is the avowal/attribution line of §4 kept in the
  record, and it is what §7's return path needs for acts like a run or a block
  of deep work.
- **What is not evidence.** Retiring an intention as `fulfilled` is not
  evidence that anything happened, a calendar hold is the plan and not its
  evidence, and the absence of an episode is not evidence that something did
  not happen. Reflection (§7) must not infer failure from an empty interval.
- **A gone source doesn't break the chain.** A claim citing an episode whose
  source is `gone` keeps its quote; it is reported as *source no longer
  available, quote retained*, not as retracted. §9's way back holds.
- **episodes-bench** now measures an episodes implementation, which §10 should
  name beside intentions-bench.
- **The spine.** episodes restates DKF's shapes in full so that it stands
  alone, which sharpens §11's question about a shared specification.

## What Changes

- Drop every "draft" qualifier on episodes: the status paragraph, the Summary,
  Figure 1 (tag, `<desc>`, caption), §1 *Two kinds of forgetting*, §4's draft
  note, §7, §8, Figure 2 (`<desc>`, caption), §9, §11 and *The formats*.
  Where the paper states what episodes does, it names `episodes/0.1`.
- Figure 2: the episode box is drawn solid, as a format, not in the gap style.
- §7: a paragraph after *The return path* on what is not evidence.
- §8: the opening is put in the past ("Before episodes, …"); the paragraph on
  what the format adds gains a third thing, self-attested acts; the draft note
  is removed, its check done.
- §9: a sentence on a gone source in *The person's end of the chain holds*.
- §10: episodes-bench beside intentions-bench.
- §11: the provenance-spine question takes up episodes' standing alone.
- References, *The formats*: episodes without "draft", and episodes-bench.

## Capabilities

### Modified Capabilities

- `paper-site`:
  - *The page opens with a paper's title block*: the status paragraph calls a
    format a draft only while its README declares no version.
  - *The figure shows the kinds of memory over the provenance spine*: no draft
    tag once episodes declares a version.
  - *Claims about a format agree with its README*: a format whose README
    declares a version is not called a draft anywhere on the page.

## Impact

- `docs/index.html` only. No section id changes, so `docs/README.md` is
  unchanged.
- `openspec/specs/paper-site/spec.md`: three requirements, applied on archive.
