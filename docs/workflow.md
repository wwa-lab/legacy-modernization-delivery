# Multi-Module Delivery Workflow

This repository is shared by the delivery team for one modernization project. The primary working unit is `modules/<CAP-ID>/`. Concrete module inputs and outputs are organized inside that module folder.

## 1. Register Incoming SME Input

Register incoming SME input in `00_intake/intake-register.md`. This project-level area is only a temporary landing area for unassigned materials and records that input was received, redacted, and routed to a module.

Raw materials must stay in gitignored `raw/` directories.

## 2. Place Module Inputs

Place all module-specific inputs under `modules/<CAP-ID>/input/`. Raw module input belongs under `modules/<CAP-ID>/input/raw/` and is gitignored. Redacted module input belongs under `modules/<CAP-ID>/input/redacted/`. Track module inputs in `modules/<CAP-ID>/input/sme-input-index.md`.

Do not use contributor- or person-based folders for delivery artifacts.

## 3. Register Module-Specific Evidence

Register module-specific evidence under `modules/<CAP-ID>/evidence/evidence-ledger.yaml`. Evidence IDs should use stable `EV` IDs and link to related BRD, behavior, rule, decision, TBD, review, or comment IDs.

Redacted evidence files for the module belong under `modules/<CAP-ID>/evidence/redacted/`. Top-level `01_evidence/` should not be used for normal module work. Use `shared/shared-evidence-ledger.yaml` only for evidence references that genuinely apply across multiple modules.

## 4. Generate First Draft

Generate first drafts under `modules/<CAP-ID>/drafts/`. First drafts must be based only on redacted or explicitly approved-for-agent materials.

Each observed behavior, business rule, modernization decision, functional requirement, non-functional requirement, acceptance criterion, and TBD must receive a stable ID.

## 5. Record SME Review

Record SME review under `modules/<CAP-ID>/reviews/REVIEW-<CAPABILITY-SLUG>-NNN/`.

SMEs do not need to use Git. Delivery team members should transfer review comments into the module review folder using the review template.

## 6. Track Comment Resolution

Track comment resolution inside the same review folder, usually as `resolution-log.md`. Every SME comment must have a stable `CMT` ID and a disposition of `accepted`, `rejected`, `deferred`, or `needs_clarification`.

## 7. Update BRD Output

Update BRDs under `modules/<CAP-ID>/output/brd/`. Every requirement must link to evidence, SME approval, or a TBD.

Approved BRDs are immutable snapshots. Later changes must create a new version instead of overwriting the approved artifact.

## 8. Record Approval

Record approval under `modules/<CAP-ID>/output/signoff/`. The approval record must identify the exact BRD version approved, approver, approval date, scope, conditions, and unresolved items.

## 9. Prepare Handoff

Prepare downstream handoff under `modules/<CAP-ID>/output/handoff/`. Exported downstream files belong under `modules/<CAP-ID>/output/exports/`. The handoff package should reference the approved BRD snapshot, evidence ledger, review and resolution logs, approval record, open TBDs, risks, dependencies, and delivery notes.

## 10. Manage Cross-Module Items

Put only genuinely cross-module items in `shared/`:

- glossary terms used by multiple modules
- cross-module modernization decisions
- cross-module TBDs
- shared evidence references

Do not place module-specific inputs, evidence, drafts, reviews, BRDs, signoffs, exports, or handoff packages in `shared/`.
