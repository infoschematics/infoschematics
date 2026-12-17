---
ki-id: INFOSCHEMATICS-TOOL-135
ki-area: TOOL
title: Where a claim lives
ki-kind: deliver
ki-horizon: hold
ki-hold:
  reason: waiting-for
  condition: "Kris picks the record up."
  review: 2027-01-07
ki-project: infoschematics
ki-size: l
ki-assignee: work/hnr.apex
ki-status: in-progress
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: a7b186329c71e6f8936ecf9ee652e04c13a16da6
ki-created-at: 2026-09-23T17:10:00Z
ki-updated-at: 2026-12-17T18:12:00Z
---

# Where a claim lives

## Goal

A reader of `docs/` finds each kind of claim in exactly one instrument, and the design and guide documents state what the product does now rather than what it did when they were written.

## Context

The Decision Record corpus has just been consolidated: five records that said one thing in two places became two, the serials read as the build narrative, and the index groups the records by the phase they belong to. That work only covered `docs/decisions/`. The documents that sit around it were not looked at, and the same failure mode is likely there for the same reason — a document written beside one feature is rarely revisited when a later feature changes what it describes.

Three specific doubts prompted this record. `docs/reference/related-tools.md` framed two of Archify's choices as "deliberately not worth copying", which describes the wrong relationship: this repository is informed by what adjacent projects have learned and argues every choice it reaches in its own Decision Records. `docs/reference/specification-id-migration.md` recorded a one-time rename that has completed. And `docs/reference/vocabulary.md` is a canonical glossary that may not belong under `reference/` at all — it is published to the public site as "Terminology", it is cited by name from specifications, guides and source, and [KDR-INFOSCHEMATICS-001](../../decisions/KDR-INFOSCHEMATICS-001-product-vocabulary.md) already governs it.

The first two were fixed in the same change that opened this record, because they were corrections rather than questions, and the survey has since moved to `docs/decisions/references/related-tools.md` under [PDR-INFOSCHEMATICS-003](../../decisions/PDR-INFOSCHEMATICS-003-adjacent-projects-inform-rather-than-supply.md), which settles what a survey of adjacent projects is for and where it lives. The third is a real question and is the substantial part of the work remaining, together with a read of the design documents and `docs/guides/` against what the product now does.

## Boundary

A documentation-corpus review across the design documents, `docs/guides/`, and `docs/reference/`, plus the site routes that render those documents. It settles where the vocabulary lives, removes or merges documents that no longer carry their own claim, and repairs statements the product has outgrown.

It does not change the model, any package, the specification corpus under `docs/specs/`, or the roadmap records themselves. It does not reopen what the Decision Records decided — where a document disagrees with a record, the document is wrong unless the disagreement reveals a decision that was never taken, in which case that becomes its own record rather than a paragraph here. It does not restructure the site's information architecture beyond the routes whose source documents move.

## Plan and progress

Held in the work package of `work/hnr.apex`, in its change document [Where a claim lives: plan and progress (160)](https://github.com/krisb/ki-cairn-store/blob/main/work/hnr/hnr.apex/160-infoschematics-record-plan.change.md); the sections that stood here moved there on 17 December 2026 with their content unchanged, and the open question where the vocabulary lives (VOCAB-HOME) is raised there.

## Discussion

### Origin

Raised on 2026-09-23 while reviewing the consolidated Decision Records, on the observation that the consolidation only covered one directory and the same neglect probably applies to its neighbours. The two corrections named in Context — the "copying" framing in `related-tools.md` and the completed `specification-id-migration.md` — were applied immediately rather than deferred into this item, because neither needed a decision: the first was wrong about the relationship this repository has with adjacent projects, and the second was a table whose only remaining readers in the repository were two stale citations, now repaired to `APPEAR-010` and `AUTHOR-010`.

### Adoption

Adopted into Now on 2026-09-23 at the request that this be handled as a Now-horizon item rather than folded into the Decision Record consolidation.

### Put on hold

7 December 2026: put on hold on Kris's answer HOLD-IN-PROGRESS a, in Moss's regroup of the territory for maintenance. Status and baseline kept. Release: Kris picks the record up.
