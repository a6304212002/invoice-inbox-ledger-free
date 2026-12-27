# Invoice Inbox Ledger for n8n

Archive invoice and receipt emails, keep a Google Sheets ledger, and send a monthly missing-invoice reminder. The free pack uses only built-in n8n nodes plus Gmail, Google Drive, and Google Sheets.

Text-based PDFs are read with n8n Extract from File and a rule-based parser. Scanned-image OCR is not part of the free pack. Archival and missing-invoice reminders work at $0 without OCR. If a scan has no text layer, fill the amount on the `needs_review` row by hand.

**Paid packs:** Standard ($29) and Pro ($49) are available on Gumroad: [https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n](https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n)

## Get the free files

```bash
git clone https://github.com/a6304212002/invoice-inbox-ledger-free.git
cd invoice-inbox-ledger-free
```

GitHub Download ZIP: open the repository page, click **Code**, then **Download ZIP**. Unpack the archive and open the extracted folder. The free workflows live in `workflows/`.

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

Paid files, commercial licenses, and ZIP archives are not part of `free-mit-repo`.

## Known limitations

- The free Gmail workflow records one invoice per run. When several invoice emails arrive at once, they need several runs.
- The free workflow dedupes on `message_id` + `attachment_hash` only. There is no `vendor_invoice_key` (vendor + invoice number + total) check, so the same invoice sent twice as different emails or files can create two ledger rows.

The Standard and Pro packs process every matching invoice in a run and add the `vendor_invoice_key` dedupe.

## Verification boundary

All 12 workflows were imported into a clean self-hosted local n8n 2.50.20 instance. A local mock-transport dry-run covered Free, Standard, and Pro key paths, including optional BYOK OCR against a loopback mock.

Live Google Sheets OAuth2, live Google Drive OAuth2, live Gmail OAuth2, live Slack OAuth2, and n8n Cloud have not yet been verified end-to-end with real credentials. Import into a test instance before activating.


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

## License

All files in `free-mit-repo` are released under the MIT License. See LICENSE.
