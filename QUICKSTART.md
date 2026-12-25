# Quickstart

1. Create a Google Sheet with 4 tabs by importing the CSV files in `sheets/`: `sheets/Invoices.csv`, `sheets/Expected_Vendors.csv`, `sheets/Activity_Log.csv`, and `sheets/Error_Log.csv`. Keep the exact tab names and column names unchanged.
2. In n8n, import `workflows/free-1-gmail-archive-ledger.json` and `workflows/free-2-monthly-missing-reminder.json`.
3. Connect Gmail, Google Drive, and Google Sheets credentials. The exported files do not include credentials.
4. Replace `YOUR_SPREADSHEET_ID`, `YOUR_DRIVE_FOLDER_ID`, and `YOUR_REMINDER_EMAIL`.
5. Run Free 1 with the synthetic payloads in `test-data/`.
6. Run Free 2 after Expected_Vendors and Invoices have rows.

All 12 workflows were imported into a clean self-hosted local n8n 2.50.20 instance. A local mock-transport dry-run covered Free, Standard, and Pro key paths, including optional BYOK OCR against a loopback mock.

Live Google Sheets OAuth2, live Google Drive OAuth2, live Gmail OAuth2, live Slack OAuth2, and n8n Cloud have not yet been verified end-to-end with real credentials. Import into a test instance before activating.

