# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A17` |
| Assignment Title | Enrich Web Events with a Status Code Lookup |
| Level | `3 - Intermediate SPL` |
| Category | Lookups / Web Operations |
| Query File | `A17_status_lookup_enrichment.spl` |

### 1. Overview

The Buttercup Games operations manager reads weekly web reports, and she keeps asking what "503" or "406" means. The access logs store only the **number**. She wants every report to show a **readable name** and a **class** (success, client error, server error) next to each status code.

That information is not in the logs. It lives in a small reference table, which Splunk can join to events at search time. This is called a **lookup**.

### 2. Prerequisite: create the lookup

Create a file named `http_status_codes.csv` with exactly this content:

```
status,status_name,status_class
200,OK,Success
400,Bad Request,Client Error
403,Forbidden,Client Error
404,Not Found,Client Error
406,Not Acceptable,Client Error
408,Request Timeout,Client Error
500,Internal Server Error,Server Error
503,Service Unavailable,Server Error
505,HTTP Version Not Supported,Server Error
```

Then add it to your Splunk instance as a **lookup table file**, and create a **lookup definition** for it named `http_status_codes`. Both are done in the Splunk settings menu under Lookups, and both need permission in the app you are using.

**Needs validation in Splunk:** whether your account is allowed to create lookup files and definitions. If it is not, tell me what you see, and I will adjust the assignment. I cannot test your permissions.

### 3. Assignment

Part A: Show the **10 newest** web access events with these columns, in this order: the event time, the host, the status code, the status name, and the status class. The name and class must come from the lookup.

Part B: Summarize **all** web access events by status class and status name, with the count of events in each, largest first.

You must:

1. Confirm that the lookup works: report the exact names of the fields your lookup adds to the events, as they appear in your results.
2. Report the table of Part B.
3. **Check your work:** show that the counts of Part B add up to the number of events a plain base search returns. State both numbers.
4. Show that **no event is left unmatched**: find a way to count the events where the lookup added nothing, and report the result.
5. **Unmatched test:** take a single event, replace its status code with a value that is **not** in your CSV (for example 999), run it through the lookup, and report what the lookup adds. Explain what that means for a report that depends on the lookup.
6. Explain in one or two sentences what the lookup does to each event, and how that differs from joining two searches.

### 4. Hint

A lookup command takes a field from each event, finds the matching row in the reference table, and adds the other columns of that row to the event. The field names in your events must match the column used for matching. Think about what you want the command to add, and whether the added fields could clash with fields that already exist. Events whose value is not in the table are **not removed**, and that fact matters for requirements 4 and 5.

### 5. Requirements

**Scope**

- **Allowed:** a base search, then `lookup`, `eval` (including `isnull`, `isnotnull`), `stats` with `count`, `sort`, `head`, `where`, and `table`.
- **Not allowed yet:** `join`, `append`, `eventstats`, `streamstats`, `inputlookup`, `outputlookup`, and any other command not listed above.

**Search requirements**

- Scope to your tutorial index and the access log sourcetype.
- Time range: **All time**.
- Use the lookup definition, not the file name.
- Do not hard-code counts or status names in your searches.
- Save both searches in the `.spl` file, with a comment line above each (use the comment syntax from A13). The checks in requirements 4 and 5 do not need to be saved.
