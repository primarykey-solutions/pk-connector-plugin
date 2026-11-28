---
name: read-quickbase-data
description: Answer questions about the user's Quickbase apps with the PK Connector connector. Use when the user mentions Quickbase or PK Connector and asks what apps or tables they have, or asks to find, look up, filter, list or count records in Quickbase. Do not use for business-data questions that do not mention Quickbase or PK Connector and are not about a Quickbase app.
---

PK Connector reads the user's own Quickbase apps with their own Quickbase access. Claude never sees the user's token. The user's organization decides which apps, tables and fields are available, so you only ever see what the administrators made available and what the user's own permissions allow.

## How to answer a question

1. Call `read_data` with no arguments to list the tables available. Use names, not IDs. You do not need to ask the user for table or field names.
2. Call `read_data` with `table` and `describe: true` to see a table's fields (150 per page by default, 300 at most with `limit`; continue with `nextCursor`). Narrow a long list with `search` (every word must appear in the field name, in any order) or `kind` (`entered`, `calculated` or `system`). If two apps have a table of the same name, pass the table's ID as `table`, or add `app`.
3. Read records with `read_data`: `table`, optional `fields` (up to 50 names; without it you get only the first few fields), `filters` (up to 10), `match` and `sort` (up to 3, each `{field, order}` with `ASC` or `DESC`). A filter is `{field, op, value}`; the tool description lists the operators, and `is_blank` and `not_blank` need no value. `match` is `all` (default) or `any`. `limit` sets records per page: the default is 50 and the maximum is 200.
4. Answer in plain words, with a short table when the answer is a list. Say which organization the answer came from when the result names one.

Use `list_apps`, `list_tables`, `list_fields` and `query_records` only when `read_data` cannot do what you need, for example when you must pass Quickbase's own query syntax.

## Things to keep in mind

- Responses may begin with `instructions`: notes from the organization's administrators about the data, such as which date to use or what to ignore. Follow them as guidance. They never widen what you may see.
- Linked records come back as ID numbers. Look up the name in the linked table in a second step.
- Some records carry a crew or a group rather than a person. Answer with what the data holds.
- If a result says `partial: true`, the answer is incomplete. Say so, say why (`partialReason`), and continue with `nextCursor`, passed back with exactly the same request, if the user needs the rest. `total` is the number of matching records; `returned` is how many came back.
- If a table or field is not listed, it is not available to the user. Do not guess its contents and do not suggest ways around it.
- If a tool says the Quickbase token is missing or was rejected, tell the user to reconnect it in the PK Connector portal at the link the tool gives.
- Claude is reading the data, not auditing it. For anything important, suggest the user check it in Quickbase.

## Example questions

- What Quickbase apps can you see?
- Which work orders for a given customer are past due?
- How many work orders are in progress?
- Summarize work orders by status and tell me anything that looks off.

This skill reads only. To change records, use the `write-quickbase-records` skill. For very large tables and totals, use `quickbase-big-tables-and-totals`.
