# Invoice Inbox Ledger for n8n

Archive invoice and receipt emails, keep a Google Sheets ledger, and send a monthly missing-invoice reminder. The free pack uses only built-in n8n nodes plus Gmail, Google Drive, and Google Sheets.

Text-based PDFs are read with n8n Extract from File and a rule-based parser. Scanned-image OCR is not part of the free pack. Archival and missing-invoice reminders work at $0 without OCR. If a scan has no text layer, fill the amount on the `needs_review` row by hand.

**Paid packs:** Standard ($29) and Pro ($49) are available on Gumroad: [https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n](https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n)

## Get the free files

Download the public Invoice Inbox Ledger free repository ZIP from https://github.com/a6304212002/invoice-inbox-ledger-free (**Code**, then **Download ZIP**), or clone that repository, then open the extracted folder. The free workflows live in `workflows/`.

## Google Sheets templates

Create a Google Sheet with 4 tabs by importing the CSV files in `sheets/`. Keep the tab names and column names unchanged:

- `sheets/Invoices.csv` → tab `Invoices`
- `sheets/Expected_Vendors.csv` → tab `Expected_Vendors`
- `sheets/Activity_Log.csv` → tab `Activity_Log`
- `sheets/Error_Log.csv` → tab `Error_Log`

## How the free workflows fit together

```mermaid
flowchart LR
  Gmail["Gmail invoice or receipt"] --> F1["free-1-gmail-archive-ledger.json"]
  F1 --> Drive["Google Drive YYYY/MM"]
  F1 --> Inv["Invoices"]
  F1 --> Act["Activity_Log"]
  F1 --> Err["Error_Log"]
  Exp["Expected_Vendors"] --> F2["free-2-monthly-missing-reminder.json"]
  Inv --> F2
  Err --> F2
  Act --> F2
  F2 --> Mail["One internal Gmail reminder"]
```

## Free vs Standard vs Pro

| Capability | Free MIT | Standard $29 | Pro $49 |
| --- | --- | --- | --- |
| Workflow count | 2 | 4 | 6 |
| Sheet tabs | Invoices, Expected_Vendors, Activity_Log, Error_Log | Those tabs plus Vendor_Rules and Config | Standard tabs plus Reconciliation_Alerts |
| Gmail archive and ledger | Yes | Yes, with Vendor_Rules | Yes, with Vendor_Rules |
| Drive YYYY/MM archive | Yes | YYYY/MM/Vendor | YYYY/MM/Vendor |
| Drive watch-folder intake | No | Yes | Yes |
| Dual dedupe | message_id + attachment_hash | Plus vendor + invoice_no + total | Plus vendor + invoice_no + total |
| Monthly missing reminder | Yes | Yes | Yes, with category breakdown |
| Monthly summary | No | Yes, basic email digest | Multi-currency roll-up plus accounting CSV file |
| Reconciliation alerts | No | No | Yes |
| Optional BYOK OCR | No | No | Yes, Config.ocr_enabled default FALSE |
| Historical backfill | No | No | Yes |
| License | MIT | Single-company commercial | Single-company commercial |

Standard ($29) and Pro ($49): [https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n](https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n)

Paid files, commercial licenses, and ZIP archives are not part of this free repository.

## Known limitations

- The free Gmail workflow books every invoice candidate from one poll. It processes those invoices one at a time, so a poll with several new invoices writes one ledger row per invoice.
- An exact replay of the same `message_id` + `attachment_hash` is skipped, including a malformed invoice that was already written as `needs_review`.
- The free workflow dedupes on `message_id` + `attachment_hash` only. There is no `vendor_invoice_key` (vendor + invoice number + total) check, so the same invoice sent twice as different emails or files can create two ledger rows.

The Standard and Pro packs add the `vendor_invoice_key` dedupe and Vendor_Rules.

## Verification boundary

Tested on self-hosted n8n 3.0.0, 3.4.1, 3.6.8 and 3.7.6 (real import and mock-transport runs). Imports on self-hosted n8n 2.50.20 (import only; 3.x recommended). n8n Cloud and live Google OAuth2 have not been verified.

## Related tools

Other free starters:

- [Inbound Lead Desk for n8n (free starter)](https://github.com/a6304212002/inbound-lead-desk-free): free n8n workflows for intake, validation, deduplication, rule-based scoring, and overdue follow-up reminders for your own inbound leads.
- [AI Coding Guardrails Kit (free starter)](https://github.com/a6304212002/agent-guardrails-starter): free MIT starter with plain-text AI coding guardrail rules and a zero-dependency Python pre-commit checker.
- [Release Gate & Rollback Kit (free starter)](https://github.com/a6304212002/release-gate-starter): free offline MIT starter for a local pre-release check and a short rollback plan template.
- [Support Inbox Desk for n8n (free starter)](https://github.com/a6304212002/support-inbox-desk-free): free self-hosted n8n starter that triages support mail with deterministic rules, writes a ticket row, and creates a Gmail draft for review.

Paid kits and APIs:

- [Inbound Lead Desk for n8n](https://grokbotuser62.gumroad.com/l/inbound-lead-desk-n8n): paid Standard and Pro packs that add owner assignment, follow-up deadlines, reply drafts, and a weekly summary.
- [AI Coding Guardrails Kit](https://grokbotuser62.gumroad.com/l/ai-coding-guardrails-kit): paid Standard and Pro packs with larger rule libraries, a CLI runner, and setup guides.
- [Release Gate & Rollback Kit](https://grokbotuser62.gumroad.com/l/release-gate-rollback-kit): paid kits with fuller release checklists, rollback plans, and gate scripts.
- [Support Inbox Desk for n8n](https://grokbotuser62.gumroad.com/l/support-inbox-desk-n8n): paid Standard and Pro packages for support ticket triage, including a daily open-ticket digest.
- [Email DNS Audit API](https://rapidapi.com/lopsidedbrittlestar/api/email-domain-security-dns-audit-api): checks a domain's email authentication and DNS security records.
- [OpenAPI Breaking-Change Diff API](https://rapidapi.com/lopsidedbrittlestar/api/openapi-breaking-change-diff-api): compares two OpenAPI specs and reports breaking changes.

Ops and reliability starters:

- [On-Call & Incident Command Kit (free starter)](https://github.com/a6304212002/incident-command-starter): free MIT starter with a first 10 minutes response card, a short severity table, a blank postmortem template, and one synthetic timeline.
- [Database Incident Runbook Kit (free starter)](https://github.com/a6304212002/db-incident-starter): free MIT starter with a first-10-minutes triage card and one small read-only quick-health SQL check each for PostgreSQL and MySQL.
- [Git Disaster Recovery Kit (free starter)](https://github.com/a6304212002/git-recovery-starter): free MIT starter with a read-only snapshot script and a recovery command card for the first hour after losing work in Git.

## Support

Contact the seller through the Gumroad product page or your Gumroad receipt.

## License

All files in this free repository are released under the MIT License. See LICENSE.

## Related Field Guides & Companion Kits

- [Inbound Lead Desk for n8n (free starter)](https://github.com/a6304212002/inbound-lead-desk-free)
- [Support Inbox Desk for n8n (free starter)](https://github.com/a6304212002/support-inbox-desk-free)
- [All field guides](https://github.com/a6304212002/dev-incident-tools/tree/main/guides)
- [n8n Operations Trio (companion kit bundle)](https://grokbotuser62.gumroad.com/l/n8n-operations-trio?utm_source=github&utm_medium=readme&utm_campaign=invoice_inbox_ledger_free)
