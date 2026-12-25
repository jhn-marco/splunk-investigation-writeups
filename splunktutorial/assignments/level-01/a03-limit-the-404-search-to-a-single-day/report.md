# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Find web access events with HTTP status 404 on 28 November 2026 in index tutorial (time picker: All time, window set inside the search), so the web team knows whether errors were noticeable on promotion day.

## 2. SPL Query
```spl
index=tutorial sourcetype="access_combined_wcookie" status=404 earliest="11/28/2026:00:00:00" latest="11/29/2026:00:00:00"
```

## 3. Query Explanation
-index=tutorial limits the search to the index found in A01.
-sourcetype="access_combined_wcookie" keeps only the web access logs.
-status=404 filters on the status field.
-earliest="11/28/2026:00:00:00" starts the window at 00:00:00 on 28 November 2026.
-latest="11/29/2026:00:00:00" ends the window at 00:00:00 on 29 November 2026. The end time is not included, so the window covers exactly one day.
-The time picker is set to All time. The time terms in the search take precedence over it.

## 4. Screenshots / Evidence
![screenshot 03.png](screenshots/03.png)
![screenshot 02.png](screenshots/02.png)

## 5. Findings and Conclusion
the search with earliest and latest, the All time picker and the 105 event count, from the job status line.
The A02 search with the time picker set to Last 7 days returns 0 events (window 12/12/26 6:00 PM to 12/19/26 6:39 PM)

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
Not applicable

## 7. Recommendations
The web team should compare this count with other days before deciding whether the promotion caused a noticeable increase, because 105 alone gives no baseline.

**End of Investigation Report**