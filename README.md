# Legacy Modernization Delivery

This is one shared delivery repository for one client, system, or modernization project. It is a lightweight, traceable evidence and BRD version-control repo for Legacy Modernization and IBM i modernization delivery work.

The repository manages concrete project delivery documents from SME input through redaction, AI-assisted first draft generation, SME review, comment resolution, BRD approval, and handoff package preparation.

This is not the skill or template factory repository. `legacy-spec-factory` manages reusable skills, templates, scripts, and generation logic. This repository manages project-specific delivery documents, traceability ledgers, review records, approvals, and immutable BRD snapshots.

## Multi-Module Delivery Model

Multiple business modules can be worked on in parallel. The primary working unit is `modules/<CAP-ID>/`, and all concrete module delivery work must be organized there.

Do not organize work by person. Different contributors should usually work in different module directories to reduce Git conflicts. If two contributors must work on the same module, coordinate ownership of the specific subfolder or artifact before editing.

Shared cross-module information belongs in `shared/`. Module-specific inputs, evidence, drafts, reviews, SME comments, resolution logs, BRDs, signoff records, exports, and handoff packages belong inside that module folder.

SMEs do not need to use Git directly. Git is used internally for version control, comment resolution, approval records, and auditability.

## Delivery Workflow

1. Register incoming SME input in `00_intake/intake-register.md` while it is unassigned or being routed.
2. Store raw input only in gitignored `raw/` directories.
3. Redact sensitive material before it enters agent workflows or version control.
4. Place all module-specific inputs under `modules/<CAP-ID>/input/`.
5. Register module-specific evidence under `modules/<CAP-ID>/evidence/evidence-ledger.yaml`.
6. Generate module-specific drafts under `modules/<CAP-ID>/drafts/`.
7. Record SME comments and resolution logs under `modules/<CAP-ID>/reviews/`.
8. Place module-specific outputs under `modules/<CAP-ID>/output/`.
9. Put only genuinely cross-module items in `shared/`.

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
    brd/
      BRD-<CAPABILITY-SLUG>-001.draft.md
      BRD-<CAPABILITY-SLUG>-001.approved.md
    signoff/
      approval-record.md
    handoff/
      handoff-package.md
    exports/
```

## Shared Folder

Use `shared/` only for cross-module artifacts:

- `shared/glossary.md`
- `shared/cross-module-decisions.md`
- `shared/cross-module-tbds.md`
- `shared/shared-evidence-ledger.yaml`

Do not place module-specific inputs, drafts, SME comments, BRDs, resolution logs, approvals, exports, or handoff packages in `shared/`.

Top-level `00_intake/` is only a temporary landing area for unassigned materials. Top-level `01_evidence/` is not used for normal module work; use module evidence ledgers, or `shared/shared-evidence-ledger.yaml` for genuinely cross-module evidence references.

## Package Import Convention

A generated package may be a single folder with multiple subfolders. It does not need to contain a manifest, but the importer must know the target `CAP-ID` and capability slug.

Preferred package shape:

```text
package/
  input/
  evidence/
  output/
```

Default import mapping:

```text
package/input/    -> modules/<CAP-ID>/input/redacted/
package/evidence/ -> modules/<CAP-ID>/evidence/redacted/
package/output/   -> modules/<CAP-ID>/drafts/ and modules/<CAP-ID>/output/
```

If `package/output/` contains a first-draft file, place it at:

```text
modules/<CAP-ID>/drafts/draft-001.md
```

If `package/output/` contains a BRD draft file, place it at:

```text
modules/<CAP-ID>/output/brd/BRD-<CAPABILITY-SLUG>-001.draft.md
```

If file names are ambiguous, inspect the package structure before importing and record the chosen mapping in the module notes or PR summary.

Each package import should also initialize or update:

- `modules/<CAP-ID>/module.yaml`
- `modules/<CAP-ID>/input/sme-input-index.md`
- `modules/<CAP-ID>/evidence/evidence-ledger.yaml`
- `modules/<CAP-ID>/reviews/REVIEW-<CAPABILITY-SLUG>-001/sme-comments.md`
- `modules/<CAP-ID>/reviews/REVIEW-<CAPABILITY-SLUG>-001/resolution-log.md`

Package import inputs required from the delivery lead:

- package folder path
- target `CAP-ID`
- capability slug

If the package contains unredacted customer material, that material must only be placed under a gitignored `raw/` path, such as:

```text
modules/<CAP-ID>/input/raw/
```

Only redacted or explicitly approved-for-agent package content may be imported into tracked paths.

## Evidence Boundary

Never commit real customer raw evidence. Raw inputs belong in gitignored `raw/` directories only. Commit only redacted or explicitly approved-for-agent materials. When sensitivity is unknown, treat the material as blocked until reviewed.

## Starter Files

The `templates/` directory contains reusable Markdown and YAML templates. The `00_intake/` directory contains the project-level intake register. Each module should copy the needed templates into its own module folder.
