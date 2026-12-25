# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Find the 10 largest successful (status 200) responses on www3 in index tutorial (time range: All time), largest first, and show them as a six-column table for the infrastructure team.

## 2. SPL Query
```spl
index=tutorial sourcetype="access_combined_wcookie" status=200 host=www3
| sort 10 - bytes
| table _time, host, clientip, status, bytes, uri_path
```

## 3. Query Explanation
-index=tutorial sourcetype="access_combined_wcookie" status=200 host=www3 limits the search to successful web access events on www3, using field filters.
-| sort 10 - bytes sorts by bytes from largest to smallest (the - sets the direction) and keeps only the first 10 results. The 10 replaces head, so I did not use head.
-| table _time, host, clientip, status, bytes, uri_path keeps only these six fields as columns, in this order.
-Time range: All time.

## 4. Screenshots / Evidence
![screenshot 01.png](screenshots/01.png)

## 5. Findings and Conclusion
Conclusion: The largest successful responses on www3 are 3997 to 4000 bytes. The values are very close together, so the top 10 shows little separation between pages.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
Not applicable

## 7. Recommendations
The analyst should review the tie at the cut-off before treating this as the final top 10.

**End of Investigation Report**