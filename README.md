# Atlas Legacy Knowledge Source Repository

This is one shared project repository for one client, system, or modernization project. It is the Atlas Legacy Knowledge Source Repository for Legacy Modernization and IBM i modernization delivery work.

The repository manages concrete project knowledge artifacts from SME input through redaction, legacy system discovery, source-generated scan outputs, GitHub PR review, BRD approval, and handoff package preparation. It is also the approved source that Atlas Knowledge Base can sync from to build an old-system LLM wiki and knowledge graph.

This is not the skill or template factory repository. `legacy-spec-factory` manages reusable skills, templates, scripts, and generation logic. `legacy-modernization-delivery` manages project-specific delivery documents, structured discovery outputs, traceability ledgers, review records, approvals, curated knowledge indexes, and immutable BRD snapshots.

## Multi-Module Delivery Model

Multiple business modules can be worked on in parallel. The primary working unit is `modules/<CAP-ID>/`, and all concrete module delivery work must be organized there.

Do not organize work by person. Different contributors should usually work in different module directories to reduce Git conflicts. If two contributors must work on the same module, coordinate ownership of the specific subfolder or artifact before editing.

Shared cross-module information belongs in `shared/`. Module-specific inputs, generated outputs, evidence, drafts, review records, BRDs, signoff records, exports, and handoff packages belong inside that module folder.

SMEs do not need to use Git directly unless the team chooses to use GitHub PR review with SME reviewers. GitHub PR review is the primary control surface for comments, requested changes, approval, and merge to `main`.

## Delivery And Knowledge Workflow

The knowledge workflow is intentionally simple:

1. Put code scan results into the module as program-level evidence.
2. Put functional extraction results into the same module when document, RAG, or SME-note discovery is available.
3. Create a merged result that combines code scan and functional extraction outputs into curated Atlas knowledge indexes.
4. Let Atlas Knowledge Base sync from those three output types to build the LLM wiki and knowledge graph.

The delivery workflow still applies around that core:

1. Register incoming SME input in `00_intake/intake-register.md` while it is unassigned or being routed.
2. Store raw input only in gitignored `raw/` directories.
3. Redact sensitive material before it enters agent workflows or version control.
4. Place all module-specific inputs under `modules/<CAP-ID>/input/`.
5. Register module-specific evidence under `modules/<CAP-ID>/evidence/evidence-ledger.yaml`.
6. Copy generated outputs unchanged under the relevant `modules/<CAP-ID>/output/source-output/` run folder.
7. Prepare drafts, BRDs, review artifacts, signoff records, handoff packages, and exports only when the module reaches those delivery stages.
8. Open a GitHub PR for SME review and approval.
9. Merge the approved PR to `main` as the approved repository snapshot.
10. Put only genuinely cross-module items in `shared/`.

## Standard Module Structure

Each module should use a stable module ID, for example `CAP-CREDIT-CHECK-001`, and should avoid renumbering once reviewed.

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

A module may start as code-scan-only. Do not create empty `functional-extraction`, `merged-knowledge`, BRD, review, signoff, or handoff folders just to match the recommended structure. Add those folders only when the corresponding artifact exists or the delivery workflow reaches that stage.

## Shared Folder

Use `shared/` only for cross-module artifacts:

- `shared/glossary.md`
- `shared/cross-module-decisions.md`
- `shared/cross-module-tbds.md`
- `shared/shared-evidence-ledger.yaml`

Do not place module-specific inputs, generated outputs, drafts, SME comments, BRDs, resolution logs, approvals, exports, or handoff packages in `shared/`.

Top-level `00_intake/` is only a temporary landing area for unassigned materials. Top-level `01_evidence/` is not used for normal module work; use module evidence ledgers, or `shared/shared-evidence-ledger.yaml` for genuinely cross-module evidence references.

## Source Output Import Convention

A source-generated output may be a code scan, a functional extraction run, or a curated merged-knowledge run. Each run should contain a `manifest.yaml` and should be copied into the matching run folder under `modules/<CAP-ID>/output/source-output/`.

The default rule is simple: copy each generated run folder unchanged into the module output area.

```text
code-scan/<RUN-ID>/ -> modules/<CAP-ID>/output/source-output/code-scan/<RUN-ID>/
functional-extraction/<RUN-ID>/ -> modules/<CAP-ID>/output/source-output/functional-extraction/<RUN-ID>/
merged-knowledge/<RUN-ID>/ -> modules/<CAP-ID>/output/source-output/merged-knowledge/<RUN-ID>/
```

The three source-output layers serve different purposes:

- `code-scan` stores program-level code evidence, such as program analysis, flow analysis, data model output, screen/report analysis, and code traceability. It is closest to observed behavior.
- `functional-extraction` stores functional extraction output from documents, RAG notes, and SME-derived current-state discovery, such as `functional-discovery-report`, `behavior-claim-ledger`, `function-catalog`, `validation-catalog`, and `traceability-matrix`. It is closest to business context and current-state functional discovery.
- `merged-knowledge` stores curated indexes that combine code scan and functional extraction results for Atlas Knowledge Base, the old-system LLM wiki, and knowledge graph extraction. It does not replace source evidence.

Do not split, rename, summarize, or reorganize generated run internals during import unless the delivery lead explicitly asks for a curated artifact. The `code-scan`, `functional-extraction`, and `merged-knowledge` folders are routing layers; run contents should preserve the generator-native layout when practical.

Each package import should also initialize or update:

- `modules/<CAP-ID>/module.yaml`
- `modules/<CAP-ID>/output/source-output/`

Package import inputs required from the delivery lead:

- source output folder path
- target `CAP-ID`
- capability slug
- run ID and source type when not already present in `manifest.yaml`

If the source output contains unredacted customer material, do not import it into tracked paths. It must first be redacted or explicitly approved for version control and agent use.

GitHub PR review controls SME comments and approval. Requested changes should be addressed in the PR until the reviewable output is approved and merged to `main`.

## Scan Run Manifest

Each scan run should have a `manifest.yaml`. The manifest makes sync behavior explicit and lets Atlas Knowledge Base understand what was generated, from which input references, and whether it can be ingested.

Required manifest fields:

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

## Atlas Knowledge Base Sync Principles

Atlas Knowledge Base syncs from tracked, approved project knowledge artifacts only.

- By default, sync only `redacted`, `approved-for-agent`, or `approved-for-knowledge-base` content.
- Never sync `raw/` directories.
- Require a `manifest.yaml` for every code-scan, functional-extraction, and merged-knowledge run.
- Treat `knowledge_base_sync.include: true` as an explicit include signal, not as a sensitivity override.
- Use `knowledge_base_sync.status` to distinguish `ready`, `ready_with_warnings`, `blocked`, `superseded`, or `retired` runs.
- Atlas KB may extract relationships among functions, behavior claims, programs, files, tables, interfaces, gaps, and evidence from Markdown, YAML, and CSV files for LLM wiki and knowledge graph construction.
- Atlas KB should treat `code-scan`, `functional-extraction`, and `merged-knowledge` as the three primary syncable output families.
- Curated `merged-knowledge` indexes should point back to source evidence instead of copying unneeded detail.

## Evidence Boundary

Never commit real customer raw evidence. Raw inputs belong in gitignored `raw/` directories only. Commit only redacted or explicitly approved-for-agent materials. When sensitivity is unknown, treat the material as blocked until reviewed.

## Starter Files

The `templates/` directory contains reusable Markdown and YAML templates. The `00_intake/` directory contains the project-level intake register. Each module should copy the needed templates into its own module folder.
