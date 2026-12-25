# Synthetic test payloads

All addresses use reserved example.com and example.org domains.

| Case | Expected |
| --- | --- |
| T1 | Valid invoice PDF is archived and one Invoices row is written |
| T2 | Exact replay is skipped and Activity_Log records invoice_replayed |
| T3 | Non-invoice email is ignored |
| T4 | Unparseable amount is logged to Error_Log / needs_review |

Live Google Sheets, Drive, and Gmail OAuth2 are not required to read these fixtures.
