# PART 1: ASSIGNMENT

## Assignment Information

| Field | Details |
|---|---|
| Assignment ID | `A22` |
| Assignment Title | Identify Failed-Login Outliers Against a Population Baseline |
| Level | `3 - Intermediate SPL` |
| Category | Group Statistics / Authentication Activity |
| Query File | `A22_failed_login_outliers.spl` |

### 1. Overview

The SOC needs a repeatable way to separate unusually active source IPs from normal background noise. A raw count is not enough: it must be compared with the **population baseline**. Your objective is to attach the baseline to each IP and flag the outliers.

### 2. Task

For failed password events on `www1`, `www2` and `www3`, return one row per source IP with:

| Column | Definition |
|---|---|
| Source IP | Extracted from the message |
| Failed attempts | Count per IP |
| Baseline | Mean failed attempts across **all** source IPs, rounded to 2 decimals |
| Multiple | Failed attempts divided by the baseline, rounded to 2 decimals |

Keep only IPs whose failed attempts exceed **3 times the baseline**. Sort by failed attempts, descending.

### 3. Validation

1. Report the number of source IPs before the threshold filter.
2. Verify the baseline independently: total failed attempts divided by number of IPs. State all three numbers.
3. Report how many IPs exceed the threshold, and show that the threshold decision uses the **unrounded** baseline. State what could go wrong otherwise.
4. Explain why `stats` alone cannot produce this table, and what `eventstats` retains that `stats` discards.

### 4. Hint

The baseline is a property of the whole population, but every row needs access to it. Compute it without collapsing the rows, then compare each row against it. Order matters: aggregate per IP first, then compute the population statistic over the aggregated rows. Round only for display.

### 5. Requirements

**Scope**

- **Allowed:** `rex`, `stats`, `eventstats`, `eval` (including `round`), `where`, `sort`, `table`.
- **Not allowed yet:** `streamstats`, `join`, `append`, lookups, and any other command not listed.

**Search requirements**

- Scope: tutorial index, authentication sourcetype, the three web hosts, case-insensitive failed-password match.
- Time range: **All time**.
- No hard-coded counts, IPs or thresholds other than the multiplier 3.
- Save the search in the `.spl` file with a comment above it (comment syntax from A13).
