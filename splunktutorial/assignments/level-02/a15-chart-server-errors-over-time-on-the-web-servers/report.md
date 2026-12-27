# PART 2: INVESTIGATION REPORT

## Investigation Objective
Show how 5xx errors on www1, www2 and www3 change over time (index tutorial, access logs, All time). Part A is errors per day per server. Part B is errors per hour on 28 November 2026.

## SPL Queries & Evidence
--- Query 1 ---
```spl
index="tutorial" sourcetype="access_combined_wcookie" status=5* 
| timechart span=1d count by host
```

### Query Explanation
selects all 5xx events from the web access logs and groups them into one-day buckets, with one column per server.

### Evidence
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
```spl
index=tutorial sourcetype="access_combined_wcookie" status=5* earliest="11/28/2026:00:00:00" latest="11/29/2026:00:00:00"
| timechart span=1h count
```

### Query Explanation
limits the search to 28 November (the time window is inside the search, the picker stays on All time). It counts all 5xx events from all servers together in one-hour buckets.

### Evidence
![screenshot 02.png](screenshots/02.png)

## Recommendations
The analyst should split the 5xx errors by status code before drawing conclusions, because the current tables group them together.

**End of Investigation Report**
