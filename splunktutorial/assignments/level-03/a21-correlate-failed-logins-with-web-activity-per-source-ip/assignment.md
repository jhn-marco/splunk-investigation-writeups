# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A21` |
| Assignment Title | Correlate Failed Logins with Web Activity per Source IP |
| Level | `3 - Intermediate SPL` |
| Category | Correlation / Join |
| Query File | `A21_join_logins_web.spl` |

### 1. Overview

The SOC needs a per-IP view that combines authentication failures with web traffic, to prioritize source addresses for review. Authentication and web events share one correlation key: the source IP. Your objective is to build the view with `join`, then determine whether `join` was necessary.

### 2. Task

**Part A: join-based correlation**

For every source IP with failed password events on `www1`, `www2` and `www3`, return: source IP, failed attempts, and web requests. Include IPs with **no** web activity (web requests shown as 0). Sort by failed attempts, descending. Return the top 10.

**Part B: single-search equivalent**

Produce the same table **without** `join`.

**Validation**

1. Report the row count of Part A with an inner join and with a left join, before the top 10 limit. Explain the difference.
2. Reconcile column totals: failed attempts against the failed-password baseline, and web requests against the access-log baseline. State all four numbers.
3. Confirm that Parts A and B return identical top 10 rows.
4. State which approach you would deploy, and why. Cover performance, subsearch limits, and maintainability. Mark anything you did not verify in your instance.

### 3. Hint

`join` enriches the results of a main search with fields from a subsearch, matched on a shared key. The join type decides what happens to rows with no match. A single search can often compute the same result by reading both sourcetypes and grouping on the shared key. Normalize the key name across both sources first.

### 4. Requirements

**Scope**

- **Allowed:** `join` (with `type`), `rex`, `stats` (with `count`, `sum`), `eval`, `fillnull`, `sort`, `head`, `where`, `table`.
- **Not allowed yet:** `appendcols`, `eventstats`, `streamstats`, `multisearch`, lookups, and any other command not listed.

**Search requirements**

- Scope: tutorial index; authentication sourcetype with the three web hosts and a case-insensitive failed-password match; access sourcetype for web events.
- Time range: **All time**.
- No hard-coded IPs or counts.
- Save Parts A and B in the `.spl` file with a comment above each (comment syntax from A13).
