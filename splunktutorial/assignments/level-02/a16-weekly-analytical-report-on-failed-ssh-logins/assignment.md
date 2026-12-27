# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A16` |
| Assignment Title | Weekly Analytical Report on Failed SSH Logins |
| Level | `2 - Data Analysis` |
| Category | Combined Analysis / Authentication Activity |
| Query File | `A16_failed_ssh_weekly_report.spl` |

### 1. Overview

The Buttercup Games security lead wants a short weekly report on failed SSH logins on the three web servers. She asks two questions:

1. **How does the volume change from day to day**, and how much of it is aimed at accounts that **exist** on the server and how much at accounts that **do not**?
2. **Which source IPs are responsible for the most failures**, and over what period was each one active?

This assignment combines what you have practiced in Level 2: filtering, text extraction, calculated fields, aggregation and time-based analysis. It is the closing exercise of the level.

### 2. Assignment

Part A: Build a table of failed password events **per day**, with one row per day and **two columns**: attempts against accounts that exist, and attempts against accounts that do not. The message text tells you which is which, so use it. Do not guess.

Part B: Build a table of the **top 5 source IPs by number of failed attempts**, with these columns, in this order: the source IP, the number of attempts, the number of distinct usernames tried, the time of its **first** failed attempt, and the time of its **last** failed attempt. The two times must be readable, formatted as year-month-day hour:minute:second.

You must:

1. Report the table of Part A and say which day has the highest total.
2. Report the table of Part B.
3. **Check your work:** add up all the counts in Part A, and show that the total equals the number of events your base search returns. Also show that the two columns of Part A add up to that total. State all the numbers.
4. Explain how your search decides that an account "exists" or "does not exist", and what the message text actually says about it.
5. Run Part A's idea once with **hourly** buckets for a single day, and describe what you see. State what this tells you about analyzing these events by time of day.
6. Write a **three-sentence summary** for the security lead: what the volume does over the week, how the two account types compare, and how concentrated the top 5 IPs are. Describe only what your tables show. Do not call anything an attack, and do not guess intent.

### 3. Hint

Reuse your extraction from A12 and A14, and make sure it handles every message shape. The wording that distinguishes the two account types is part of the message itself, so capture it as part of the pattern, then turn its presence or absence into a label. A calculated field can hold that label. Part A then needs a time-based summary split by that label. Part B needs a summary per IP with several measures, including the earliest and latest event time, which are stored as numbers until you convert them. Check the extraction against your event total before you trust anything.

### 4. Requirements

**Scope**

- **Allowed:** a base search, then `rex`, `eval` (including `if`, `isnotnull`, `strftime`), `stats` (with `count`, `dc`, `min`, `max`), `timechart`, `rename`, `sort`, `head`, `where`, and `table`.
- **Not allowed yet:** `eventstats`, `streamstats`, `join`, `append`, lookups, `mvexpand`, and any other command not listed above.

**Search requirements**

- Scope to your tutorial index, the authentication sourcetype, and the three web server hosts. Filter on the failed password text.
- Time range: **All time**.
- Use a case-insensitive pattern.
- Do not hard-code any count, IP address or username in Parts A and B.
- Save both searches in the `.spl` file, with a comment line above each (use the comment syntax from A13). The hourly test in requirement 5 does not need to be saved.
