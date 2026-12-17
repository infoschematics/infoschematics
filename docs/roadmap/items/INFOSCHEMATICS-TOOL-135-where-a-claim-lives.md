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
ki-updated-at: 2026-12-07T01:45:00Z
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

## Current state

The four design documents — `design-architecture.md`, `design-visual-language.md`, `design-view-present.md`, `design-view-studio.md`, 604 lines — have moved to `docs/decisions/references/`, where `GDR-INFOSCHEMATICS-001` now places material that supports the records without being one. All four remain published by the site under `/docs/approach/` through `apps/site/src/routes.ts`; only their source paths changed.

The citation check that prompted the move found the relationship running one way. `design-architecture.md` cited seven records and the others cited none, while no record cited any design document at all — so a reader arriving at a decision had no route to the shape it adds up to. Four records now carry that route in their bodies: `ADR-INFOSCHEMATICS-004` to the architecture design, `ADR-INFOSCHEMATICS-011` to the visual language, `ADR-INFOSCHEMATICS-018` to the Present view, and `ADR-INFOSCHEMATICS-025` to Studio.

None has yet been read against the records that have landed since, which is the remaining work. `design-view-studio.md` in particular predates the two-axis split `ADR-INFOSCHEMATICS-026` now records.

`docs/guides/` holds seven guides plus a README, none published by the site. The README claimed one audience — "how to operate and maintain the Infoschematics repository" — while four of the seven were written for host application developers consuming the published packages. They are now named for the audience they serve, `host-` or `repository-`, and grouped under that split.

The duplication check found no duplicate but one contradiction. `host-integrating-renderers.md` and the Site's `react-integration.md` cover the same ground and disagree about renderer property-schema versions, and the guide is the one `EXTEND-002` and `EXTEND-006` support. That is public copy rather than this corpus, so it is captured as `INFOSCHEMATICS-TOOL-136` rather than repaired here.

`docs/reference/vocabulary.md` is a 130-line glossary whose terms are table rows carrying explicit `<span id>` anchors. Three checks hold it — `scripts/vocabulary-citations.test.ts`, `vocabulary-drift.test.ts`, and `vocabulary-terms.test.ts` — and 107 citations across the repository resolve to 27 distinct anchors. It is published at `/docs/reference/vocabulary/` titled "Terminology". `KDR-INFOSCHEMATICS-001` is 191 words and governs the vocabulary without containing it.

That last pairing is the crux. The `ki-decision-records` standard caps a record body at 200 to 500 words and treats a record as a living document whose obsolete wording simply goes — which is exactly the wrong container for 27 anchors that 107 citations depend on. The likely answer is therefore that the glossary stays a document and moves to where a reader expects a glossary, with `KDR-001` continuing to govern it; but the alternative is a real one and the record should state which was chosen and why.

`docs/reference/` now holds `vocabulary.md` alone, the migration table having been removed and the survey moved, which is itself a reason to ask whether the directory is carrying its own meaning.

That question no longer has to be settled here. `docs/decisions/references/` was the established convention in `ki-agent-backpack` and `vallearmonia-website`, and `standards-decision-records.md` now states it as a rule: supporting material lives in a `references/` directory inside the decisions collection, cited from a record's body by a sibling path, never listed among the records. This repository has adopted it — the directory exists, `docs/decisions/README.md` says what belongs in it, and `related-tools.md` is its first occupant. What remains open is only whether the glossary belongs there too, which is a harder case because the directory's name tells a reader "supporting evidence for the decisions" and the glossary is a public page the site renders as "Terminology".

### What the drift read found, and what it did not keep

The read of the four design documents was performed on 2026-09-25 and produced 32 statements marked for repair or deletion, plus 4 it could not resolve without a decision. Six of the 32 — items 5 and 10 to 14 in `design-visual-language.md` — described the single-enum colour model and are repaired, because INFOSCHEMATICS-TOOL-129 rewrote that file as part of splitting style from mode. Two were outside this item's Boundary and are captured as [INFOSCHEMATICS-TOOL-144](https://github.com/infoschematics/infoschematics/blob/38d882f9f7ed9ce974ee5f5406ddceaaae41e30b/docs/roadmap/INFOSCHEMATICS-TOOL-144-a-records-stale-evidence.md) and [INFOSCHEMATICS-TOOL-145](https://github.com/infoschematics/infoschematics/blob/38d882f9f7ed9ce974ee5f5406ddceaaae41e30b/docs/roadmap/INFOSCHEMATICS-TOOL-145-a-fifth-target-kind.md): a Decision Record reporting a function as never called when it is called, and a requirement enumerating four target kinds where the type has five.

The remaining statements span `design-architecture.md`, `design-view-present.md` and `design-view-studio.md`, and the per-statement list was **not** written down — it lived in the session that produced it and did not survive. So the read has to be done again before anything can be repaired, and the count above is the only thing carried forward from the first pass. Treat it as a size estimate rather than as a worklist: a second read may find more, since the corpus moved under it when TOOL-129 landed. The four unresolved statements are lost entirely and are not recoverable from this record.

The lesson is in step 1 below, which now requires the list to land in this record rather than in a thread. A read whose output is held only in a conversation has to be paid for twice, and the second reader has no way to know what the first one decided.

### The second drift read, 2026-10-04

Read against the Decision Records through `ADR-INFOSCHEMATICS-042`, the specifications, and the code at `f626bee4`. It covers `design-architecture.md`, `design-view-present.md` and `design-view-studio.md`. `design-visual-language.md` is excluded: `INFOSCHEMATICS-TOOL-129` is still changing it, so its residual drift read is deferred until that item lands, and so is the Visual token boundary section of `design-architecture.md` (A8 to A10), which describes the same token manifest TOOL-129 is reshaping.

It found 34 statements: 30 repaired or deleted under step 2, 3 deferred to TOOL-129, and 1 left unresolved. Line numbers are those before the repair.

`design-architecture.md`:

- A1 (line 85). View Model is said to own "guides"; there are none since `ccec3f41` left the grid as the only thing a placement is drawn towards, and the list omits the standard artwork catalogue (`ADR-INFOSCHEMATICS-031`) and the drawing checker (`ADR-INFOSCHEMATICS-036`). Repaired.
- A2 (line 87). Present's responsibilities omit the production-state reducer both interactive Views share (`reduceProduction` in `packages/view-present/src/production.ts`) and Scene cue resolution (`cues.ts`, `ADR-INFOSCHEMATICS-034` and `-035`). Repaired.
- A3 (lines 112-124). The host example teaches the compatibility name `App` rather than `Studio`, and omits `gridSize`, which `Diagram` requires (`packages/domain-model/src/model.ts`, `diagram-elements.md`), so it would not typecheck. Repaired.
- A4 (line 109). The host boundary names only a model input; Studio also accepts an opaque source-retaining `document` and hands back validated document changes (`ADR-INFOSCHEMATICS-019`, `EDIT-020`). Repaired.
- A5 (line 131). "Both interactive Views build the runtime inside a render-time memo"; Canvas, Present and Studio all do (`Canvas.tsx`, `Present.tsx`, `App.tsx`). Repaired.
- A6 (lines 157-161). The renderer boundary predates the standard catalogue: resolution consults the host registry first and the catalogue second, a catalogue answer reports no diagnostic, and static SVG draws the same artwork from the same data (`ADR-INFOSCHEMATICS-031`). Repaired.
- A7 (line 161). "a Overlay". Repaired.
- A8 (line 165). The `visualTokens` groups named — `canvas.surfaces`, `canvas.text`, `canvas.output` — no longer exist; the manifest now holds `geometry`, `artwork`, `ink`, `paint`, `arrowhead`, `flows`, `emphasis`, `focus`, `selection`, `metrics` and `typography` under `canvas`, plus a top-level `chrome`. Deferred to TOOL-129.
- A9 (line 167). The generated CSS is described as one `--infoschematic-canvas-*` namespace; it also emits `--infoschematic-chrome-paint-*`. Deferred to TOOL-129.
- A10 (line 169). Present and Studio chrome are said to stay with each View, and the manifest to introduce no theming; chrome paint is now one manifest palette per colour scheme consumed by Canvas, Present, Studio and Site, which `ADR-INFOSCHEMATICS-037` records. Deferred to TOOL-129, whose review may still move that record.
- A11 (line 175). The Site is said to mount the self-describing definition through Studio; it mounts none. The homepage renders `homepageInfoschematic` through the static renderer as inline SVG, and the Playground mounts the blank, homepage and showcase definitions in Studio as source-retaining documents. Repaired.
- U1 (line 127). "Compatibility-only Studio source-edit projections remain explicitly named until the document-edit protocol owns them." The protocol exists (`ADR-INFOSCHEMATICS-019`), yet `projectStudioDocumentOperations` still takes a `compatibilityConfig`. Whether the protocol now "owns" those projections is a reading of intent rather than of code. Unresolved and left unchanged.

`design-view-present.md`:

- P1 (line 21). The axes are "never part of authored `InfoschematicConfig`"; the canonical authored value is the Infoschematic. Repaired.
- P2 (line 27). "Entering Design or Direct … Returning to Present" is the single-enum reading. Under two axes it is taking up and putting down the Producer's tools that cleans up presentation activity (`PRESENT-002`). Repaired.
- P3 (line 37). "Design and Direct do not inherit this Audience filtering. They operate on complete authored content." The Scope and Flow-family filters now hold on either axis, and Design keeps an artefact reachable by showing what is hidden and letting the Producer restore it (`DESIGN-005`, `use-presentation.ts`); only Scene focus is Present's own. Repaired.
- P4 (line 32). A Scene is described only as emphatic; it may also cue the Diagram Dynamics its Diagram declares, in ordered stages a Sequence paces (`SCENE-007`, `ADR-INFOSCHEMATICS-034`, `-035`). Repaired.

`design-view-studio.md`:

- S1 (line 5). "This document describes intent rather than claiming what is implemented today." Most of it is implemented and specified; the specifications own those claims. Repaired.
- S2 (line 14). "The authored `InfoschematicConfig`"; Studio takes a canonical model or a source-retaining document. Repaired.
- S3 (line 22). "Design and Direct use the complete authored Infoschematic rather than the filtered Audience projection"; see P3. Repaired.
- S4 (line 34). "The five authored kinds"; a Point is the sixth (`ADR-INFOSCHEMATICS-028`, `DESIGN-014`). Repaired.
- S5 (lines 36-42). The capability table lacks Point, uses the compatibility name Graphic, and restates `DESIGN-014` and `artefactCapabilities`. Deleted in favour of the specification.
- S6 (line 46). Box geometry and minimums name Graphic rather than Overlay, omit the Point's coordinate role, and restate `artefactResizeMinimums`. Repaired.
- S7 (line 48). "Graphic depths". Repaired to Overlay.
- S8 (line 54). The grid "is the only alignment aid: a placement rounds to the grid". Group align and distribute now measure against the selection anchor (`ADR-INFOSCHEMATICS-025`, `DESIGN-020`), numeric placement is exact, and `gridSize: 0` stops rounding (`EDIT-018`, `DESIGN-006`). Repaired.
- S9 (line 58). Grid interval is "a product-level configuration or source decision"; `gridSize` is authored per Diagram and Studio offers a Design grid-size control that writes a document edit (`EditorTools.tsx`, `App.tsx`). Repaired.
- S10 (line 62). "One primary selection unless a concrete operation requires more"; Design holds one ordered selection whose first element is the anchor, and closes interaction per kind (`ADR-INFOSCHEMATICS-025`, `DESIGN-018`, `DESIGN-020`). Repaired.
- S11 (line 97). A Card's "optional stereotype or family"; a Card belongs to a Card Collection, and family is a Flow's. Repaired.
- S12 (line 105). The Library "allocates a fresh `id` and `code`" and "applies the current Scope"; a created element answers to one name, its code (`EDIT-024`), takes its Card Collection from the document (`EDIT-025`) and lands clear of what is drawn (`EDIT-026`), and nothing enters "`InfoschematicConfig`" because the document is the authored value. Repaired.
- S13 (line 109). "Ports divide a Card or Fabric side"; a Point carries ports too (`ADR-INFOSCHEMATICS-028`). Repaired.
- S14 (line 119). Flow endpoints "identify Cards or Fabrics"; a Flow may end on a Point. Repaired.
- S15 (line 133). "Guides are offered only on the axis the label can actually move along"; there are no guides. Deleted.
- S16 (line 139). "A Scene declares deterministic focus, visible Graphics and optional Callout material"; a Scene shows or hides Overlays, may carry a Callout, and cues Diagram Dynamics (`Scene` in `packages/domain-model/src/model.ts`, `SCENE-007`). Repaired.
- S17 (line 151). "Applying that set is a deliberate handoff"; in document mode Studio projects each completed gesture into a validated document change the host accepts, and accounts for what was written (`EDIT-020`, `CHANGE-010`, `CHANGE-011`). Repaired.
- S18 (line 171). "Design renders complete authored content"; see P3. Repaired.

Two findings fall outside this item's Boundary. `EDIT-014` in `docs/specs/design-editing.md` still requires Design to "start from complete authored content rather than Audience filters", which `DESIGN-005` and the code have since reversed; that is a specification defect and was captured as `INFOSCHEMATICS-TOOL-147` and fixed on 2026-10-11. And the header comment in `packages/view-studio/src/app/editor/ChangePane.tsx` still calls the model "authored TypeScript under review"; that is a stale code comment, noted here for whoever next touches the file rather than captured. No statement revealed a decision never taken.

## Steps

- [ ] Read the four design documents against the current Decision Records and specifications, and list every statement the product has outgrown before changing any of them, so the size of the drift is known rather than discovered one paragraph at a time. Their move and their citations from the records are done; the drift read is not. Write that list into this record as it is made, under `## Current state`, rather than holding it in the session: the first pass of this read was done on 2026-09-25 and its output was lost, which is why the step is still open. The second pass on 2026-10-04 read three of the four and is listed under `## Current state`; `design-visual-language.md` and the architecture document's Visual token boundary section wait for `INFOSCHEMATICS-TOOL-129`, which is changing both, so the step stays open until that read is made.
- [ ] Repair those statements, or delete the passage where the claim now lives in a record or a specification and the design document was only restating it. On 2026-10-04, 30 of the 34 statements the second read listed were repaired or deleted; A8-A10 wait for `INFOSCHEMATICS-TOOL-129`, and U1 is left as it stands for the owner's reading, so the step stays open.
- [x] Read `docs/guides/`'s seven guides the same way, and confirm each is a maintainer or operator procedure rather than a duplicate of the Site-owned consumer journey `ADR-INFOSCHEMATICS-014` places under `apps/site/content/`. Four were neither: they serve host application developers, and the guides are now split by audience. None duplicated the journey; one contradicts it, captured as `INFOSCHEMATICS-TOOL-136`.
- [ ] Decide where the vocabulary belongs — a guide, a reference document, `docs/decisions/references/` beside the record that governs it, or folded into `KDR-INFOSCHEMATICS-001` — and record the reasoning in the review rather than only the outcome. The directory is now available to it, so this is a question about the glossary alone. No approval has been given for any of those destinations as at 2026-09-26, and none may be inferred: the options were laid out in a session and the owner did not pick one, which is an open question rather than a licence to take the most likely answer. Moving the glossary changes a published site address, so it needs the decision before the work.
- [x] Settle whether this repository adopts `docs/decisions/references/` at all, and say so in `docs/decisions/README.md`. It does: the directory holds the survey of adjacent projects, and `PDR-INFOSCHEMATICS-003` states what that survey is for.
- [ ] Apply that decision, keeping every `<span id>` anchor stable if the document moves, and update `apps/site/src/routes.ts` and the three vocabulary checks together with it.
- [ ] Decide whether `docs/reference/` still names a distinct kind of document once the migration table is gone, and merge it away if it does not.
- [ ] Look at every site route whose source document moved, in a real browser per `AGENTS.md`, because a route that resolves is not evidence that the page reads. On 2026-10-04, after the second drift read, all four `/docs/approach/` routes were captured with `bun run self:browser:look` into `reports/tool-135-approach-architecture/`, `reports/tool-135-approach-view-present/`, `reports/tool-135-approach-view-studio/` and `reports/tool-135-approach-visual-language/`, and the eleven repaired sections individually through a probe into `reports/tool-135-approach/`. Each rendered with its links and code intact. The step stays open because step 6 may still move the glossary, whose route would need the same look.

## Files touched

`docs/decisions/references/design-*.md`, `docs/guides/*.md`, `docs/reference/*.md`, `apps/site/src/routes.ts`, `apps/site/src/DocumentPage.tsx`, `apps/site/src/App.test.tsx`, `apps/site/src/DocumentPage.test.tsx`, and the vocabulary checks under `scripts/` if the glossary moves. `docs/decisions/README.md`, `GDR-INFOSCHEMATICS-001`, and the records that cite a design document. `docs/decisions/KDR-INFOSCHEMATICS-001-product-vocabulary.md` if the vocabulary's home changes what that record governs.

## Verify

`bun run self:check`, which carries the three vocabulary checks and the site build, and `ki repo audit --skill ki-guides --repo .` over the guide collection, per the rule that an artefact is audited by the skill that governs it rather than by the repository's habitual gates. A browser capture into `reports/` for any site route whose source document moved.

The check that matters most is negative: no citation anywhere in the repository may resolve to a document that no longer exists or an anchor that moved, and `scripts/vocabulary-citations.test.ts` proves exactly that for the glossary.

## Dependencies / blocks

Nothing blocks it and it blocks nothing. It follows the Decision Record consolidation only in the sense that the consolidation established what the records now say, which is the yardstick this item measures the surrounding documents against. That was true when the item was adopted and is no longer true of every step: step 4 is blocked on a decision only the owner can take, and step 6 cannot start without it, because moving the glossary changes a published site address. `blocked_by` stays empty because no other record holds the answer — the block is a human decision rather than a dependency. Steps 1, 2, 7 and 8 are unblocked and can proceed on their own.

## Documentation impact

### Decision Records

Possibly one. If the vocabulary's home changes, `KDR-INFOSCHEMATICS-001` is amended in place rather than superseded — it governs the vocabulary either way. A new record is needed only if the review finds a decision the corpus never took, which is a finding to surface rather than a planned output.

### Specifications

None expected. The specification corpus is outside this boundary; a specification found to be wrong during the read is captured as its own record.

### Guides

This item is largely a guide review, so `docs/guides/` is its subject rather than its impact. Any guide that turns out to duplicate the Site-owned journey is removed here rather than in a follow-up.

### Roadmap

`docs/roadmap/_ISSUES.md` advances `TOOL` to `136`, the second number taken by the renderer-versioning contradiction this read found in Site copy, and later to `147` for `INFOSCHEMATICS-TOOL-147`, the `EDIT-014` contradiction the second drift read found. Anything the read finds that is a product defect rather than a documentation defect becomes its own record rather than widening this one.

## Discussion

### Origin

Raised on 2026-09-23 while reviewing the consolidated Decision Records, on the observation that the consolidation only covered one directory and the same neglect probably applies to its neighbours. The two corrections named in Context — the "copying" framing in `related-tools.md` and the completed `specification-id-migration.md` — were applied immediately rather than deferred into this item, because neither needed a decision: the first was wrong about the relationship this repository has with adjacent projects, and the second was a table whose only remaining readers in the repository were two stale citations, now repaired to `APPEAR-010` and `AUTHOR-010`.

### Where the vocabulary lives

The vocabulary question is left open deliberately. Folding a glossary into a Decision Record is attractive because it puts the canonical terms with the record that governs them, and wrong for mechanical reasons the record standard makes explicit; but "wrong for mechanical reasons" is worth writing down once rather than re-deriving, which is what this item's review section is for.

The `docs/decisions/references/` pattern was raised on the same day and is the most promising of the four, because it keeps the glossary beside the record that governs it without putting it inside a body that is meant to be rewritten freely. The complication it has to answer is publication: the material in that directory in both precedent repositories is internal evidence, whereas this glossary is a public page the site renders as "Terminology", and a directory whose name tells a reader "supporting evidence for the decisions" is not obviously where a public terminology page belongs. `related-tools.md` had no such complication and has been moved, with [PDR-INFOSCHEMATICS-003](../../decisions/PDR-INFOSCHEMATICS-003-adjacent-projects-inform-rather-than-supply.md) recording the general approach to tracking adjacent projects rather than only the placement. Deciding the easy case first was accepted knowingly: the record states the directory holds supporting material for the decisions, which is a claim the glossary has to satisfy on its own terms rather than one the move has already made for it.

### Adoption

Adopted into Now on 2026-09-23 at the request that this be handled as a Now-horizon item rather than folded into the Decision Record consolidation.

### Put on hold

7 December 2026: put on hold on Kris's answer HOLD-IN-PROGRESS a, in Moss's regroup of the territory for maintenance. Status and baseline kept. Release: Kris picks the record up.
