---
ki-id: INFOSCHEMATICS-TOOL-135
ki-area: TOOL
title: Where a claim lives
ki-kind: deliver
ki-project: infoschematics
ki-size: l
ki-assignee: work/hnr.apex
ki-status: cancelled
ki-resolution: rejected
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: a7b186329c71e6f8936ecf9ee652e04c13a16da6
ki-created-at: 2026-09-23T17:10:00Z
ki-updated-at: 2026-12-27T19:57:34Z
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

The record holds its own plan again; it came back from the work package of `work/hnr.apex` on 24 December 2026, where the change documents 21 to 24 held it from 17 December. The vocabulary's home is decided: it stays at `docs/reference/vocabulary.md` with its published address, and `KDR-INFOSCHEMATICS-001` keeps governing it. The design documents, guides and glossary have been read against the records once; what is left is the visual-language read and a few checks.

### Steps

1. [ ] Read `design-visual-language.md` and the Visual token boundary section of `design-architecture.md` against the records, now that INFOSCHEMATICS-TOOL-129 has landed, and list each outgrown statement under Drift list as it is made, never only in the session.
2. [ ] Repair those statements, or delete the passage where a record or specification now holds the claim; settle U1 below.
3. [ ] Decide whether `docs/reference/` still names a distinct kind of document, and merge it away if not.
4. [ ] Look at every site route whose source document moved in a real browser per `AGENTS.md`; a route that resolves is no evidence that the page reads.

### Current state

- **Design documents.** `design-architecture.md`, `design-view-present.md`, `design-view-studio.md` and `design-visual-language.md` sit in `docs/reference/` and are published under `/docs/approach/` through `apps/site/src/routes.ts`. Four records point to them: `ADR-INFOSCHEMATICS-004` to the architecture, `-011` to the visual language, `-018` to Present and `-025` to Studio. Three of the four have been read against the records and repaired; the visual-language read is open.
- **Guides.** `docs/guides/` is split by audience, host application developers and repository maintainers. None duplicates the Site-owned consumer journey. The one contradiction, renderer property-schema versions between `host-integrating-renderers.md` and the Site's `react-integration.md`, is captured as `INFOSCHEMATICS-TOOL-136`.
- **Vocabulary.** A 130-line glossary of table rows with explicit anchors; 107 citations resolve to 27 anchors, held by three tests (`scripts/vocabulary-citations.test.ts`, `vocabulary-drift.test.ts`, `vocabulary-terms.test.ts`). It stays where it is: a Decision Record body is capped at 200 to 500 words and is meant to be rewritten freely, which suits neither 27 anchors that 107 citations depend on nor a public page the site renders as "Terminology".
- **Related records.** `INFOSCHEMATICS-TOOL-144` (a record's stale evidence) and `-145` (a fifth target kind) came out of the read and are their own records; `EDIT-014` was fixed under `INFOSCHEMATICS-TOOL-147`.

### Drift list

Three statements in `design-architecture.md` wait for the visual-language read; find them by content:

- A8. The `visualTokens` groups named, `canvas.surfaces`, `canvas.text` and `canvas.output`, no longer exist; the manifest holds `geometry`, `artwork`, `ink`, `paint`, `arrowhead`, `flows`, `emphasis`, `focus`, `selection`, `metrics` and `typography` under `canvas`, plus a top-level `chrome`.
- A9. The generated CSS is described as one `--infoschematic-canvas-*` namespace; it also emits `--infoschematic-chrome-paint-*`.
- A10. Present and Studio chrome are said to stay with each View and the manifest to introduce no theming; chrome paint is now one manifest palette per colour scheme, which `ADR-INFOSCHEMATICS-037` records.
- U1 (needs a reading of intent). "Compatibility-only Studio source-edit projections remain explicitly named until the document-edit protocol owns them." The protocol exists (`ADR-INFOSCHEMATICS-019`), yet `projectStudioDocumentOperations` still takes a `compatibilityConfig`. Left unchanged.

`design-visual-language.md` has had no residual read since its rewrite.

### Files, verification and impact

**Files.** `docs/reference/design-*.md`, `docs/guides/**`, `apps/site/src/routes.ts` and the records that cite a design document. The vocabulary and its checks do not change.

**Verification.** `bun run self:check`, which carries the three vocabulary checks and the site build; `ki repo audit --skill ki-guides --repo .` over the guides; a browser capture into `reports/` for each route whose source moved. No citation may resolve to a missing document or a moved anchor.

**Impact.** No Decision Record is expected: a new one is needed only if the read finds a decision never taken, and that goes in as its own record. No specification changes; a specification found wrong is captured as its own record. A product defect found becomes its own record.

## Cancelled

Dropped in a cut of the roadmap: the work is not going to be done under this record. Anything already landed stays in the repository; what was still open is not carried forward, and this record's last revision keeps the detail.

Outstanding and left as it is: the visual-language read of `design-visual-language.md` and the Visual token boundary section of `design-architecture.md`, the three outgrown statements A8, A9 and A10, the question U1, and whether `docs/reference/` still names a distinct kind of document.

## Discussion

### Origin

Raised on 2026-09-23 while reviewing the consolidated Decision Records, on the observation that the consolidation only covered one directory and the same neglect probably applies to its neighbours. The two corrections named in Context — the "copying" framing in `related-tools.md` and the completed `specification-id-migration.md` — were applied immediately rather than deferred into this item, because neither needed a decision: the first was wrong about the relationship this repository has with adjacent projects, and the second was a table whose only remaining readers in the repository were two stale citations, now repaired to `APPEAR-010` and `AUTHOR-010`.

### Adoption

Adopted into Now on 2026-09-23 at the request that this be handled as a Now-horizon item rather than folded into the Decision Record consolidation.

### Put on hold

On hold. Status and baseline kept. Release: Kris picks the record up.
