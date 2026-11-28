---
name: write-quickbase-records
description: Create or update Quickbase records with the PK Connector connector, always after the user confirms. Use when the user asks to mark something complete, change a field, add a record, or otherwise change data in Quickbase.
---

Writing is off unless the user's organization's plan includes it and an administrator has turned it on for that table and those fields. If `create_records` and `update_records` are not available, or a write is refused, tell the user that the change cannot be made here and offer to read the data instead. Do not look for another way to make the change.

## Before you change anything

1. Read the record first with `read_data`: find the table, the fields, and the record's **Record ID#** (include that field in `fields`; if it is not available, an update cannot be made). Use the exact table name and exact field names, as `read_data` shows them. A partial table name is not enough for a write.
2. Tell the user exactly what you are about to change: the table, the record, each field, the current value and the new value.
3. **Ask the user to confirm.** Do not call a write tool until they say yes. A request like "mark it complete" is the request to plan the change, not the confirmation of the details you read back.

## Making the change

- **Update:** `update_records` with records of `{record_id, values}`. Only the fields you list change. A `record_id` that does not exist is reported, and a record is never created by an update.
- **Create:** `create_records` with a list of records, each a map of field name to value. A null or empty value clears a field.
- At most 25 records per call. For more, split them into batches, and confirm the whole plan before the first batch.
- Changes run under the user's own Quickbase permissions. Calculated fields (formula, lookup, summary), attachment fields and fields Quickbase sets itself (such as Record ID#) cannot be changed, even if asked.
- There is no delete tool. Do not try to delete anything or suggest a workaround.

## After the call

- Report each record's result as the tool gives it: `created`, `updated`, `unchanged` (it already had those values), `failed` (with Quickbase's message), `not_found` or `not_sent` (it was not sent to Quickbase). Say exactly which records were written and which were not. If some failed, say so plainly.
- **Never repeat a write** because of an error or an unclear answer. A change is made once and is never retried automatically. If the result says the outcome is unknown (it may or may not have been applied), do not send it again. Read the records back with `read_data` and tell the user what you find.
- A change is never made as the first request after the user switched organization in the portal. If the tool says nothing was changed for that reason, tell the user, and ask them to confirm which organization this chat is for before trying again.
- Every change is recorded in the organization's audit log, including the values written. You do not need to mention this each time, but answer honestly if asked.

See `read-quickbase-data` for finding tables, fields and Record ID# values.
