# Redaction Policy

## Raw Evidence Location

Raw evidence belongs only in gitignored `raw/` directories, such as:

- `00_intake/raw/`
- `modules/<module-id>/raw/`
- any other path matching `**/raw/`

Raw evidence must not be committed.

## Redacted Evidence Location

Redacted or explicitly approved-for-agent materials may be placed in tracked delivery areas, such as:

- `00_intake/redacted/`
- `modules/<CAP-ID>/input/redacted/`
- `modules/<CAP-ID>/evidence/redacted/`
- `shared/`, only when the material is genuinely cross-module

## Content That Must Be Redacted

Redact or remove customer-sensitive information, including:

- customer names and personal names
- addresses, email addresses, phone numbers, and user identifiers
- production accounts, hostnames, IP addresses, database names, queue names, and service endpoints
- tokens, API keys, passwords, certificates, private keys, and credentials
- exact financial amounts, account balances, transaction values, and regulated financial data
- protected personal information, health information, legal identifiers, and other regulated data
- proprietary source code or configuration not explicitly approved for agent use

## Shape Preservation

When needed for analysis, redaction should preserve field shape, length, decimal scale, nullability, code formats, boundary values, and edge cases. Replace sensitive values with neutral placeholders that retain analytical properties.

## Default Handling

Unknown sensitivity defaults to blocked. Do not commit or use the material in an agent workflow until it is reviewed and marked redacted or approved-for-agent.
