# Sheet schema iil-1

All column names are lowercase snake_case.

## Invoices

invoice_id, received_at, message_id, attachment_hash, attachment_name, sender, subject, vendor, invoice_date, invoice_no, subtotal, tax, total, currency, period, drive_file_id, drive_folder, status, parse_notes, dedupe_key, vendor_invoice_key, source, category

`dedupe_key` is `message_id + attachment_hash`.
Status values: archived, needs_review, exception.

## Expected_Vendors

vendor, sender_pattern, subject_pattern, expected_day, category, baseline_amount, active, notes

## Activity_Log

activity_id, occurred_at, idempotency_key, message_id, workflow, event_type, detail, execution_id

Monthly reminder idempotency key: `missing_reminder:YYYY-MM`.

## Error_Log

error_id, occurred_at, workflow, node, message_id, attachment_name, error_code, error_summary, retryable, payload_excerpt, resolved, execution_id, status
