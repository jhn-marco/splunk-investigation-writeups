# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A20` |
| Assignment Title | Trace the Web Activity of the Top Failed-Login IPs |
| Level | `3 - Intermediate SPL` |
| Category | Subsearches / Cross-Source Investigation |
| Query File | `A20_web_activity_of_top_ips.spl` |

### 1. Overview

The Buttercup Games security lead has the list of the source IPs with the most failed SSH logins. She now asks a follow-up: **did those same addresses also visit the web store, and what did they do there?**

The answer is in a different log, and the list of IPs is not fixed. It changes as new data arrives, so you must not type the addresses by hand. One search must **produce the list**, and a second search must **use it**.

### 2. Assignment

Part A: Produce the list of the **5 source IPs with the most failed password events** on `www1`, `www2` and `www3`. Show each IP with its number of failed attempts.

Part B: Using that list **automatically**, summarize the **web access activity** of those five IPs. Show one row per IP with these columns, in this order: the IP, the number of web requests, and the number of distinct pages requested. Largest number of requests first.

You must:

1. Report the table of Part A.
2. Report the table of Part B.
3. **Check your work:** type the five IPs from Part A by hand into a plain web search, and show that the total number of events it returns equals the total of the web requests column in Part B. State both numbers.
4. Explain how the five values get from the first search into the second, and why the field name returned by the first search matters. Say what you did to make the names agree.
5. Run the first search on its own and show what it returns. Describe what Splunk effectively does with those results when it uses them in the main search.
6. Explain in one or two sentences why a subsearch was a good fit here, and when it would be a poor fit. State what you know about its limits, and mark anything you did not verify in your instance.

### 3. Hint

A search placed inside square brackets runs first, and its results are turned into search conditions for the outer search. For that to work, the field in the inner results must have the same name as the field in the events you are searching. The inner search should return only what the outer search needs, and nothing else. Check the inner search alone before you embed it, because an error there fails silently.

### 4. Requirements

**Scope**

- **Allowed:** a base search, then a subsearch in square brackets, `rex`, `stats` (with `count` and `dc`), `rename`, `fields`, `sort`, `head`, `table`, and `eval`.
- **Not allowed yet:** `join`, `append`, `eventstats`, `streamstats`, lookups, `format` beyond viewing the inner results, and any other command not listed above.

**Search requirements**

- Part A scope: your tutorial index, the authentication sourcetype, the three web server hosts, and the failed password text, with a case-insensitive pattern.
- Part B scope: your tutorial index and the access log sourcetype.
- Time range: **All time**.
- Do not hard-code any IP address in Part B. The hand-typed addresses belong only to the check in requirement 3.
- Save Parts A and B in the `.spl` file, with a comment line above each (use the comment syntax from A13). The checks do not need to be saved.
