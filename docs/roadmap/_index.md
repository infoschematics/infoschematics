---
ki-areas: { SITE: 32, TOOL: 151 }
ki-work: hnr.sop.main
---

# Roadmap issue ledger

This ledger reserves fixed issuing-area namespaces. Allocate the next work item in its area as one greater than that area's high-water mark; never lower a value or reuse an issued number after a record is pruned. Reserve a number by committing this ledger's advance on its own before writing the record. Areas are not mutable themes or groups.

- `SITE` reserves through `032`.
- `TOOL` reserves through `151`.
