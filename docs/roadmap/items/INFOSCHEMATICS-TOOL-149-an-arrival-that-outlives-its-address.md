---
ki-id: INFOSCHEMATICS-TOOL-149
ki-area: TOOL
title: Arrival outlives its address
ki-project: infoschematics
ki-size: m
ki-assignee: work/hnr.apex
ki-status: cancelled
ki-resolution: rejected
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: null
ki-created-at: 2026-10-04T20:45:00Z
ki-updated-at: 2026-12-27T19:57:34Z
---

# Arrival outlives its address

## Goal

A reader who follows an address that does not resolve, after an earlier one that did, is not left looking at the earlier arrival as though it were the answer.

## Context

`INFOSCHEMATICS-TOOL-138` made an arrival visible on a read-only Canvas. Its browser look found that a failed address following a resolved one leaves the earlier arrival painted, so the second link appears to have arrived where the first did. `DIAGRAM-013` in `docs/specs/diagram-elements.md` therefore claims only that a first address that does not resolve selects nothing.

## Boundary

Whether a later unresolved address withdraws a standing arrival, and how that is shown. What is addressable and what arriving means stay with `ADR-INFOSCHEMATICS-041`; this may need an amendment to it rather than only a code change.

## Cancelled

Dropped in a cut of the roadmap: the work is not going to be done under this record. Anything already landed stays in the repository; what was still open is not carried forward, and this record's last revision keeps the detail.

## Discussion

### Origin

Raised as a non-blocking finding in the Fable review of `INFOSCHEMATICS-TOOL-138` (2026-10-04). Capture `reports/TOOL-138-arrival/03-address-that-leads-nowhere.png` shows the case.
