# Modules

All concrete delivery work belongs under `modules/<CAP-ID>/`. The primary working unit is the module folder.

Use one module folder per business capability or delivery module. Do not organize work by contributor, SME, meeting, or artifact type across the whole repository.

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
    brd/
      BRD-<CAPABILITY-SLUG>-001.draft.md
      BRD-<CAPABILITY-SLUG>-001.approved.md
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
- Module-specific SME comments and resolution logs must live under `modules/<CAP-ID>/reviews/`.
- Top-level `00_intake/` is only a temporary landing area for unassigned materials.
- Top-level `01_evidence/` should not be used for normal module work.
- `shared/` is only for cross-module glossary, decisions, TBDs, and shared evidence references.

## Parallel Work

Multiple contributors should usually work in different module folders. This keeps Git conflicts small and makes review ownership clear.

If multiple contributors need to work in the same module, coordinate by subfolder or file before editing. For example, one contributor can update `evidence/` while another prepares a draft in `drafts/` or an output package in `output/`.

## Module Setup

When creating a module:

1. Create `modules/<CAP-ID>/` using a stable capability ID.
2. Copy `templates/module.yaml` to `modules/<CAP-ID>/module.yaml`.
3. Copy `templates/sme-input-index.md` to `modules/<CAP-ID>/input/sme-input-index.md`.
4. Copy `templates/evidence-ledger.yaml` to `modules/<CAP-ID>/evidence/evidence-ledger.yaml`.
5. Copy review templates into `modules/<CAP-ID>/reviews/` as work reaches SME review.
6. Copy BRD, approval, and handoff templates into `modules/<CAP-ID>/output/` as work reaches those stages.

Do not renumber reviewed IDs.
