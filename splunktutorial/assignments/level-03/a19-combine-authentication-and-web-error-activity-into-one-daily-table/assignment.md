# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A19` |
| Assignment Title | Combine Authentication and Web Error Activity into One Daily Table |
| Level | `3 - Intermediate SPL` |
| Category | Combining Searches / Operations Reporting |
| Query File | `A19_daily_activity_summary.spl` |

### 1. Overview

The Buttercup Games operations manager reviews two things every morning: failed SSH logins on the web servers, and server errors (status codes in the 500s) on the same servers. Today she opens two separate screens and compares them by eye.

She wants **one table, one row per day**, with both numbers side by side. The two numbers come from **different logs** that have no field in common except time, so one search cannot count both directly.

### 2. Assignment

Build a table with these columns, in this order: the day, the number of **failed password events** on `www1`, `www2` and `www3`, and the number of **5xx web errors** on the same three servers. One row per day, oldest day first.

You must:

1. Report the final table (all rows).
2. **Check your work:** add up each column, and show that each total equals the number of events returned by a plain base search for that data. State all four numbers.
3. Explain in one or two sentences why the two counts cannot come from one base search, and what you did to combine them.
4. After you combine the two result sets, but **before** you merge them by day, describe what the table looks like (how many rows, and where the values sit). Explain why that shape is not yet the table the manager wants.
5. State what your table shows for a day on which one of the two searches finds **no events**, and how you would make that cell show zero instead.
6. Explain the limits of the command you used to attach the second search: when would it be a poor choice for a large or slow search? State what you know and mark anything you did not verify.

### 3. Hint

Each count can be produced by its own search, summarized per day. A command can add the rows of a second search **below** the rows of the first, inside the same results. After that, the day appears in two separate rows, one per search, and each row has only one of the two number columns filled in. A second summary, grouped by the day, can collapse those rows into one. Remember that the day field in each part must have the same name and the same format for the rows to merge. Check how your authentication events and your web events fall on the calendar.

### 4. Requirements

**Scope**

- **Allowed:** `timechart` or `stats` for the per-day counts, `append`, `eval`, `fillnull`, `rex`, `sort`, `table`, and `where`.
- **Not allowed yet:** `join`, `appendcols`, `eventstats`, `streamstats`, `multisearch`, lookups, and any other command not listed above.

**Search requirements**

- Scope each part to your tutorial index and the right sourcetype, with host filters and message or status filters as in earlier assignments.
- Time range: **All time**.
- Use a case-insensitive match for the failed password text.
- Do not hard-code counts.
- Save the final search in the `.spl` file, with a comment line above each part (use the comment syntax from A13). The check searches do not need to be saved.
