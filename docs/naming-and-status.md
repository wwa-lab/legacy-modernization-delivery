# Naming and Status

## Stable ID Prefixes

| Prefix | Meaning |
| --- | --- |
| `CAP` | Capability or module |
| `BRD` | Business requirements document |
| `REVIEW` | SME review session |
| `EV` | Evidence item |
| `BEH` | Observed behavior |
| `BR` | Business rule |
| `DEC` | Modernization decision |
| `TBD` | Unknown, open question, or unresolved item |
| `AC` | Acceptance criterion |
| `VAL` | Validation item or validation evidence |
| `FIND` | Finding from analysis or review |
| `CMT` | SME comment |
| `PKG` | Handoff package |

## Status Values

| Status | Meaning |
| --- | --- |
| `draft` | Work in progress and not yet reviewed or approved |
| `needs_sme_review` | Ready for SME review or clarification |
| `approved` | Approved by the designated owner or SME |
| `rejected` | Reviewed and not accepted |
| `deferred` | Deliberately postponed to a later version or decision point |
| `retired` | No longer active and not expected to be used |
| `superseded` | Replaced by a newer item or version |
| `resolved` | Comment, TBD, or issue has been dispositioned |
| `unresolved` | Comment, TBD, or issue remains open |

## ID Guidance

- IDs must be stable once reviewed.
- Do not renumber reviewed IDs for cosmetic ordering.
- If an item changes meaning, create a new ID and mark the old one `superseded` or `retired`.
- Module IDs should use a capability slug and sequence, such as `CAP-CREDIT-CHECK-001`.
