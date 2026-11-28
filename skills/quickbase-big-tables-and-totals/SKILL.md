---
name: quickbase-big-tables-and-totals
description: Count, total or summarize large Quickbase tables with the PK Connector connector. Use when the user asks how many records match, wants counts per status or category, asks for totals across a big table, or a read comes back partial or cut short.
---

Large tables need a different approach from small ones: ask Quickbase for a count or a grouped count instead of pulling every record into the conversation.

## Pick the cheapest read that answers the question

1. **A single number:** call `read_data` with `table`, `filters` and `count_only: true`. This returns only the number of matching records, as `total`.
2. **Counts per value:** call `read_data` with `table` and `group_by` set to a field name, for example status. Add `filters` to narrow it first. The result lists each value with its `count`.
3. **A short list:** read records with `filters`, `sort` and a small `limit`. The default is 50 and the maximum is 200 per page. Ask for only the `fields` the question needs.
4. **Everything:** only when the user needs every record. Page through with `nextCursor`, passing it back with exactly the same request (same table, fields, filters and sort), until `nextCursor` is null. Counts and grouped counts do not use a cursor.

## Limits to say out loud

- `group_by` scans at most 5,000 records, and lists at most the 100 largest groups. When it cut the scan short, the result says so (`partial: true`, with a note saying how many records were counted). Tell the user the counts cover only part of the table, and suggest a filter, such as a date range, to bring the table under the limit.
- Totals of a number field: use a totals option only if the tool's own description or parameters list one. Otherwise follow the current guidance: narrow the records with filters and read them, and add them up yourself only when the number of records is small and the result is not `partial`. For a large table, say the total could not be computed reliably here and suggest a report or summary field in Quickbase.
- Long cells are cut to 1,000 characters, and a response is capped in size. Records are cut, never the notes from the administrators.
- A result with `partial: true` is incomplete, and `partialReason` says why: `size` (response size limit), `time` (time limit for one call), `rate_limited` (Quickbase is rate limiting the token) or `unavailable` (Quickbase became unavailable part-way). Never present a partial answer as complete. Say what is missing, and continue with `nextCursor` or narrow the filters.
- If the generic `query_records` tool is used, it takes Quickbase field IDs and its own query syntax (see its description). A large read can come back partial with a `nextSkip`. Keep calling with `skip` set to `nextSkip` until it is null, or use `count_only` for just `totalMatching`. Its default `limit` is 100 and the maximum is 5,000, and the output is also capped by size.
- Quickbase limits how fast it answers. If a call is rate limited, wait and try fewer, narrower calls rather than repeating the same one.

## How to report it

State the number, the filters you used, and anything that limits it ("counted over the first 5,000 records"). If the user then needs the records behind a count, offer to list them in pages.

See `read-quickbase-data` for how to find tables and fields first.
