# Repository Rules for AI Coding Agents

This repository manages delivery documentation and BRD version control for one Legacy Modernization / IBM i modernization delivery project. It is not the skill/template factory repo.

## Evidence Safety

- Never commit real customer raw evidence.
- Raw evidence must remain only in gitignored `raw/` directories.
- Unredacted materials must not enter agent workflows.
- Only redacted or explicitly approved-for-agent materials may be committed.
- If sensitivity is unknown, treat the material as blocked.
- Do not write customer-sensitive information, production accounts, hostnames, IP addresses, tokens, exact financial amounts, names, addresses, or other regulated data into version control.

## Module Ownership

- Never organize delivery work by contributor or person.
- All module-specific delivery artifacts must live under `modules/<CAP-ID>/`.
- All module-specific inputs must live under `modules/<CAP-ID>/input/`.
- All module-specific outputs must live under `modules/<CAP-ID>/output/`.
- Module-specific evidence must live under `modules/<CAP-ID>/evidence/`.
- Module-specific drafts must live under `modules/<CAP-ID>/drafts/`.
- Module-specific SME comments and resolution logs must live under `modules/<CAP-ID>/reviews/`.
- Never place module-specific BRDs, drafts, SME comments, approval records, handoff packages, exports, or resolution logs in a shared flat folder.
- Each module owns its own `input/`, `evidence/`, `drafts/`, `reviews/`, and `output/` folders.
- Top-level `00_intake/` is only a temporary landing area for unassigned materials.
- Top-level `01_evidence/` should not be used for normal module work.
- `shared/` is only for cross-module glossary, cross-module decisions, cross-module TBDs, and shared evidence references.
- When creating a new module, copy templates into `modules/<CAP-ID>/` and preserve stable IDs.
- Source repo generated output should be copied unchanged into `modules/<CAP-ID>/output/source-output/`.
- Do not split, rename, summarize, or reorganize source output during import unless explicitly requested.

## Traceability

- Each module must use a stable ID, such as `CAP-CREDIT-CHECK-001`.
- Every BRD requirement must link to evidence, SME approval, or a TBD.
- BRD, review sessions, evidence, business rules, TBDs, and comments must support stable IDs and traceability.
- Reviewed IDs must not be renumbered. If an item changes meaning, create a new ID and mark the old item `superseded` or `retired`.
- GitHub PR review is the primary control surface for SME comments, requested changes, approvals, and merge to `main`.
- If comments are captured only in GitHub PR, do not duplicate them into repo files unless explicitly requested.

## Knowledge Separation

Keep these categories separate in all artifacts:

- Observed behavior: what the legacy system demonstrably does.
- Inferred business rule: a rule inferred from evidence or SME explanation.
- Modernization decision: a design or implementation choice for the target state.
- Unknown TBD: an unresolved question, gap, or dependency.

Do not collapse observations into decisions, or decisions into business rules, without explicit traceability.

## BRD Versioning

- Approved BRDs are immutable snapshots.
- Do not overwrite an approved BRD directly.
- Later changes must create a new version and link back to the prior approved snapshot.
- Approval records must identify the exact artifact version approved and live under `modules/<CAP-ID>/output/signoff/`.

## SME Workflow

SMEs do not need to use Git directly unless the team chooses to use GitHub PR review with SME reviewers. When review happens in GitHub, the PR discussion, requested changes, approval, and merge history are the review record.
