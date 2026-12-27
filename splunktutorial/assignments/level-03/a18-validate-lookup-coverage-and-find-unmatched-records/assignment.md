# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A18` |
| Assignment Title | Validate Lookup Coverage and Find Unmatched Records |
| Level | `3 - Intermediate SPL` |
| Category | Lookups / Data Quality |
| Query File | `A18_lookup_coverage_check.spl` |

### 1. Overview

The Buttercup Games operations manager received a status code reference table from a colleague, and your team is about to build weekly reports on it. Before anyone trusts those reports, you must check whether the table **covers every status code that actually appears in the logs**. A lookup that silently misses some values produces reports with blank cells and wrong totals, and nobody notices.

### 2. Prerequisite: create the lookup

Create a file named `http_status_codes_v1.csv` with exactly this content:

```
status,status_name,status_class
200,OK,Success
400,Bad Request,Client Error
403,Forbidden,Client Error
404,Not Found,Client Error
408,Request Timeout,Client Error
500,Internal Server Error,Server Error
503,Service Unavailable,Server Error
```

Add it as a **lookup table file**, and create a **lookup definition** named `http_status_codes_v1`. This is the same process as in A17 (Settings menu, Lookups). If you created the A17 lookup, you already know how.

**Needs validation in Splunk:** whether your account can create lookup files and definitions. If it cannot, tell me what you see.

### 3. Assignment

Part A: Run **all** web access events through the lookup and produce one row with three numbers: the **total** number of events, the number the lookup **matched**, and the number it did **not** match.

Part B: List the status codes that the lookup did **not** match, with the number of events for each, largest first.

Part C: After you fix the lookup, repeat Part A and show that every event is matched.

You must:

1. Report the three numbers of Part A.
2. Report the table of Part B, and say which codes are missing from the CSV.
3. **Check your work:** show that the matched and unmatched numbers add up to the total, and that the total equals the number of events a plain base search returns. State all the numbers.
4. Explain how your search decides that an event is "matched", and what the lookup puts in the added fields when there is no match.
5. State what the **business effect** would be if the weekly report used this lookup as it is: which events would appear with blank names, and what that would do to a count by status name.
6. Describe the fix you made to the lookup (which rows you added, and in which file), and report the result of Part C.

### 4. Hint

A lookup adds fields to the events it matches and leaves the other events unchanged, so the added fields are **empty** for them. You can count events where a field has a value, and events where it does not, in one summary. The unmatched values themselves are in the **original** field, so group by that to see which codes are missing. To fix the table, add the missing rows with the correct class and name, using standard HTTP meanings, then run the same search again. Check which fields the lookup adds in **your** results, and do not assume.

### 5. Requirements

**Scope**

- **Allowed:** a base search, then `lookup`, `eval` (including `isnull`, `isnotnull`), `stats` with `count`, `sort`, `where`, and `table`.
- **Not allowed yet:** `join`, `append`, `eventstats`, `streamstats`, `inputlookup`, `outputlookup`, and any other command not listed above.

**Search requirements**

- Scope to your tutorial index and the access log sourcetype.
- Time range: **All time**.
- Use the lookup definition, not the file name.
- Do not hard-code any counts or status codes in Parts A and B.
- Save the three searches in the `.spl` file, with a comment line above each (use the comment syntax from A13).
