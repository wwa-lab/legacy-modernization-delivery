# Multi-Module Knowledge And Delivery Workflow

This repository is shared by the delivery team for one modernization project. It is both the delivery repository and the Atlas Legacy Knowledge Source Repository for redacted, reviewable, project-specific legacy system knowledge.

The primary working unit is `modules/<CAP-ID>/`. Concrete module inputs, evidence, scan outputs, functional extraction outputs, curated merged results, BRDs, reviews, approvals, and handoff artifacts are organized inside that module folder.

The core knowledge flow has three output families:

1. `code-scan`: program-level legacy code evidence.
2. `functional-extraction`: functional discovery from documents, RAG context, and SME notes.
3. `merged-knowledge`: curated results that combine code scan and functional extraction outputs for Atlas Knowledge Base.

## 1. Register Incoming SME Input

Register incoming SME input in `00_intake/intake-register.md`. This project-level area is only a temporary landing area for unassigned materials and records that input was received, redacted, and routed to a module.

Raw materials must stay in gitignored `raw/` directories.

## 2. Place Module Inputs

Place all module-specific inputs under `modules/<CAP-ID>/input/`. Raw module input belongs under `modules/<CAP-ID>/input/raw/` and is gitignored. Redacted module input belongs under `modules/<CAP-ID>/input/redacted/`. Track module inputs in `modules/<CAP-ID>/input/sme-input-index.md`.

Do not use contributor- or person-based folders for delivery artifacts.

## 3. Register Module-Specific Evidence

Register module-specific evidence under `modules/<CAP-ID>/evidence/evidence-ledger.yaml`. Evidence IDs should use stable `EV` IDs and link to related BRD, behavior, rule, decision, TBD, review, or comment IDs.

Redacted evidence files for the module belong under `modules/<CAP-ID>/evidence/redacted/`. Top-level `01_evidence/` should not be used for normal module work. Use `shared/shared-evidence-ledger.yaml` only for evidence references that genuinely apply across multiple modules.

## 4. Import Source-Generated Output

Copy generated scan runs unchanged under `modules/<CAP-ID>/output/source-output/`.

Use the source-output layer that matches the run:

- `code-scan/<RUN-ID>/` for program-level analysis, flow analysis, data model output, screen/report analysis, and code traceability. This layer is closest to observed behavior.
- `functional-extraction/<RUN-ID>/` for functional extraction output, RAG notes, SME-derived current-state discovery, behavior claim ledgers, function catalogs, validation catalogs, calculation catalogs, interface registers, traceability matrices, and open gaps. This layer is closest to business context and current-state functional discovery.
- `merged-knowledge/<RUN-ID>/` for curated indexes that combine code scan and functional extraction outputs. Atlas Knowledge Base can sync this layer into an old-system LLM wiki and knowledge graph.

Do not split, rename, summarize, or reorganize generated run internals during import unless explicitly requested by the delivery lead or unless the artifact is a deliberately curated `merged-knowledge` run. The three output-family folders are routing layers; generated run contents should preserve the generator-native layout when practical.

Each scan run should include `manifest.yaml` with:

- `run_id`
- `source_type`
- `module_id`
- `capability_slug`
- `generated_by_skill`
- `generated_at`
- `input_refs`
- `outputs`
- `sensitivity`
- `knowledge_base_sync.include`
- `knowledge_base_sync.status`

Example:

```yaml
run_id: FUNCEXT-20260702-REPORT-LOST-001
source_type: functional_extraction
module_id: CAP-CARD-REPORT-LOST-001
capability_slug: report-lost-replacement
generated_by_skill: legacy-current-state-discovery
generated_at: 2026-07-02
input_refs:
  - SRC-001
  - SRC-002
outputs:
  behavior_claim_ledger: current-state-discovery/behavior-claim-ledger.csv
  functional_report: current-state-discovery/functional-discovery-report.md
  traceability_matrix: current-state-discovery/traceability-matrix.csv
sensitivity: redacted
knowledge_base_sync:
  include: true
  status: ready_with_warnings
```

## 5. Prepare Drafts And BRD Outputs

Prepare working drafts under `modules/<CAP-ID>/drafts/` when the module needs draft artifacts before BRD output.

Update BRDs under `modules/<CAP-ID>/output/brd/`. Every requirement must link to evidence, SME approval, or a TBD. Each observed behavior, inferred business rule, modernization decision, functional requirement, non-functional requirement, acceptance criterion, and TBD should use a stable ID.

Approved BRDs are immutable snapshots. Later changes must create a new version instead of overwriting the approved artifact.

## 6. Open GitHub PR for SME Review

Open a GitHub PR containing the module output. The PR is the primary SME review and control surface.

SME comments, requested changes, approval, and final acceptance are tracked in GitHub. Do not duplicate PR comments into repo files unless explicitly requested.

If comments must be captured in files, record SME review under `modules/<CAP-ID>/reviews/REVIEW-<CAPABILITY-SLUG>-NNN/`. Track comment resolution inside the same review folder, usually as `resolution-log.md`. Every SME comment should have a stable `CMT` ID and a disposition of `accepted`, `rejected`, `deferred`, or `needs_clarification`.

## 7. Resolve PR Comments

Address requested changes in the PR until the reviewable output is accepted. The PR history records the comment resolution path.

## 8. Merge Approved Output

Merge the approved PR to `main`. The merged state on `main` is the approved repository snapshot.

Later changes should be made through a new branch and PR rather than rewriting the approved history.

## 9. Prepare Atlas Knowledge Base Sync

Atlas Knowledge Base may periodically sync approved Markdown, YAML, and CSV artifacts from this repository. The sync can extract relationships among functions, behavior claims, programs, files, tables, interfaces, gaps, and evidence.

Before marking a run ready for sync:

- Confirm the run is redacted, approved-for-agent, or approved-for-knowledge-base.
- Confirm `raw/` paths are not referenced as syncable outputs.
- Confirm `manifest.yaml` has `knowledge_base_sync.include` and `knowledge_base_sync.status`.
- Prefer syncing curated `merged-knowledge` indexes when available, while preserving links back to `code-scan`, `functional-extraction`, evidence, review, BRD, and approval artifacts.
- Treat unknown sensitivity as blocked.

## 10. Optional Local Approval Artifacts

If the delivery process requires local approval artifacts, place them under `modules/<CAP-ID>/output/signoff/`. Otherwise, GitHub PR approval and merge history may serve as the approval record.

The approval record must identify the exact artifact version approved, approval date, scope, conditions, and unresolved items when those details are required outside the GitHub PR record.

## 11. Prepare Handoff

Prepare downstream handoff under `modules/<CAP-ID>/output/handoff/`. Exported downstream files belong under `modules/<CAP-ID>/output/exports/`. The handoff package should reference the approved BRD snapshot, evidence ledger, review and resolution logs, approval record, open TBDs, risks, dependencies, and delivery notes.

## 12. Manage Cross-Module Items

Put only genuinely cross-module items in `shared/`:

- glossary terms used by multiple modules
- cross-module modernization decisions
- cross-module TBDs
- shared evidence references

Do not place module-specific inputs, evidence, drafts, reviews, BRDs, signoffs, exports, or handoff packages in `shared/`.
