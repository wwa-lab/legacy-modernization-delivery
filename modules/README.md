# Modules

All concrete project knowledge and delivery work belongs under `modules/<CAP-ID>/`. The primary working unit is the module folder.

Use one module folder per business capability or delivery module. Do not organize work by contributor, SME, meeting, or artifact type across the whole repository.

A module can start with only program-level code scan results. Add functional extraction, merged knowledge, BRD, review, signoff, and handoff folders only when those artifacts exist.

## Standard Layout

```text
modules/<CAP-ID>/
  module.yaml
  input/
    raw/
    redacted/
    sme-input-index.md
  evidence/
    evidence-ledger.yaml
    redacted/
  drafts/
    draft-001.md
  reviews/
    REVIEW-<CAPABILITY-SLUG>-001/
      sme-comments.md
      resolution-log.md
  output/
    source-output/
      code-scan/
        <RUN-ID>/
          manifest.yaml
          programs/
          program-analysis/
          flow-analysis/
          data-model/
          screen-report/
          traceability/
      functional-extraction/
        <RUN-ID>/
          manifest.yaml
          current-state-discovery/
            discovery-index.yaml
            document-master-index.md
            behavior-claim-ledger.csv
            functional-discovery-report.md
            function-catalog.yaml
            validation-catalog.yaml
            calculation-catalog.yaml
            interface-register.yaml
            traceability-matrix.csv
            open-questions-and-gaps.md
      merged-knowledge/
        <RUN-ID>/
          manifest.yaml
          module-knowledge-index.md
          behavior-index.yaml
          function-index.yaml
          interface-index.yaml
          gap-index.yaml
          evidence-crosswalk.csv
    brd/
      BRD-<CAPABILITY-SLUG>-001.draft.md
      BRD-<CAPABILITY-SLUG>-001.approved.md
    reviews/
      <optional review package exports>
    signoff/
      approval-record.md
    handoff/
      handoff-package.md
    exports/
```

## Placement Rules

- All module-specific inputs must live under `modules/<CAP-ID>/input/`.
- All module-specific outputs must live under `modules/<CAP-ID>/output/`.
- Module-specific evidence must live under `modules/<CAP-ID>/evidence/`.
- Module-specific drafts must live under `modules/<CAP-ID>/drafts/`.
- Module-specific SME comments and resolution logs must live under `modules/<CAP-ID>/reviews/` when they are captured as files.
- `modules/<CAP-ID>/output/reviews/` is only for optional review package exports or final review artifacts required by the delivery process.
- Source-generated output must be copied unchanged into the matching `modules/<CAP-ID>/output/source-output/` layer.
- Code scan output belongs under `modules/<CAP-ID>/output/source-output/code-scan/<RUN-ID>/`.
- Functional extraction output belongs under `modules/<CAP-ID>/output/source-output/functional-extraction/<RUN-ID>/`.
- Curated Atlas knowledge indexes belong under `modules/<CAP-ID>/output/source-output/merged-knowledge/<RUN-ID>/`.
- Each scan run should include `manifest.yaml`.
- Top-level `00_intake/` is only a temporary landing area for unassigned materials.
- Top-level `01_evidence/` should not be used for normal module work.
- `shared/` is only for cross-module glossary, decisions, TBDs, and shared evidence references.

## Source-Output Layers

The source-output directory has three layers:

- `code-scan` stores program-level code evidence, including program analysis, flow analysis, data model output, screen/report analysis, and traceability. It is closest to observed behavior.
- `functional-extraction` stores current-state functional discovery from redacted documents, RAG notes, and SME input. It is closest to business context.
- `merged-knowledge` stores curated indexes that combine code scan and functional extraction results for Atlas Knowledge Base, LLM wiki, and knowledge graph extraction. It should reference source evidence instead of replacing those sources.

Atlas Knowledge Base sync should include only redacted, approved-for-agent, or approved-for-knowledge-base Markdown, YAML, and CSV artifacts from `code-scan`, `functional-extraction`, and `merged-knowledge`. `raw/` directories must never be synced.

## Manifest Example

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

## Parallel Work

Multiple contributors should usually work in different module folders. This keeps Git conflicts small and makes review ownership clear.

If multiple contributors need to work in the same module, coordinate by subfolder or file before editing. GitHub PR review should be used to control SME feedback, requested changes, approval, and merge to `main`.

## Module Setup

When creating a module:

1. Create `modules/<CAP-ID>/` using a stable capability ID.
2. Copy `templates/module.yaml` to `modules/<CAP-ID>/module.yaml`.
3. Copy `templates/sme-input-index.md` to `modules/<CAP-ID>/input/sme-input-index.md`.
4. Copy `templates/evidence-ledger.yaml` to `modules/<CAP-ID>/evidence/evidence-ledger.yaml`.
5. Copy source-generated scan runs unchanged into the matching `modules/<CAP-ID>/output/source-output/` layer.
6. Add or verify each run's `manifest.yaml`.
7. Create `functional-extraction/<RUN-ID>/` when functional extraction output exists.
8. Create `merged-knowledge/<RUN-ID>/` only when curated Atlas KB indexes are needed.
9. Copy review templates into `modules/<CAP-ID>/reviews/` when comments must be captured in files.
10. Open a GitHub PR for SME review and approval.
11. Copy BRD, approval, review export, and handoff templates into `modules/<CAP-ID>/output/` only when local artifacts are required beyond the PR record.

Do not renumber reviewed IDs.
