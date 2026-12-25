# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Count web access events for each host and status code combination in index tutorial (time range: All time), sorted largest first, so the operations manager gets a one-table health overview of the three web servers.

## 2. SPL Query
```spl
index=tutorial sourcetype="access_combined_wcookie"
| stats count as event_count by host, status
| sort - event_count
```

## 3. Query Explanation
-index=tutorial sourcetype="access_combined_wcookie" limits the search to the web access logs from all three web servers.
-stats count AS event_count BY host, status makes one row per host and status combination and counts the events in each. Its output is a new table, so the original events and fields are no longer available after it.
-sort - event_count orders the rows by count, largest first.

## 4. Screenshots / Evidence
![screenshot 01.png](screenshots/01.png)

## 5. Findings and Conclusion
Conclusion: www1, www2 and www3 each have a large number of status 200 events (11,835, 11,261 and 11,186 in the visible rows). The next largest groups are far smaller, mostly 503 and 4xx codes in the 246 to 329 range.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
The table shows how many events each group has, but hides the individual events. It can't show which URLs, client IPs or times are behind a status code.

## 7. Recommendations
The operations manager should review the 503 rows on each host, because they are the largest non-200 group in the visible rows

**End of Investigation Report**