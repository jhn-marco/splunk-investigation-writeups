# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Find all web access events with HTTP status 404 in index tutorial (time range: All time), so the web team knows how many "page not found" events exist.

## 2. SPL Query
```spl
index=tutorial sourcetype=access_combined_wcookie status=404
```

## 3. Query Explanation
-index=tutorial limits the search to the index found in A01.
-sourcetype=access_combined_wcookie keeps only the web access logs and excludes the authentication and vendor logs.
-status=404 filters on the status field, not on a free-text number, so only events with that status are returned.
-Time range: All time.

## 4. Screenshots / Evidence
![screenshot 01.png](screenshots/01.png)

## 5. Findings and Conclusion
Fact: The field sidebar shows a status field. In the raw text, the code 404 appears after the quoted request (for example HTTP 1.1" 404 240), but there is no status= label. The field exists because Splunk extracted it.
Conclusion: The search isolates 404 events from the web access logs. Customer complaints are backed by 690 logged events.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
The search only counts events logged with status 404, so "page not found" errors that the server logged with a different status code would be missed.

## 7. Recommendations
The web team should review these 690 events to find which pages are affected, because the count confirms the problem is real.

**End of Investigation Report**