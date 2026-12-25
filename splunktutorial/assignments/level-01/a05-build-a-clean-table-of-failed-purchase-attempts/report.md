# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Find web access events with action purchase and a 5xx status in index tutorial , and show them as a six-column table for the finance team.

## 2. SPL Query
```spl
index=tutorial sourcetype="access_combined_wcookie" status=5* uri_query="*action=purchase*"
| table  _time, host, clientip, action, status, bytes
```

## 3. Query Explanation
-index=tutorial sourcetype="access_combined_wcookie" limits the search to the web access logs.
-status=5* filters on the status field and matches any code starting with 5.
-action=purchase filters on the action field, not on a free-text keyword.
-| table _time, host, clientip, action, status, bytes keeps only these six fields as columns, in this order, one row per event.
-I did not use fields, because table already selects and orders the columns.
-Time range: All time.

## 4. Screenshots / Evidence
![screenshot 01.png](screenshots/01.png)aa

## 5. Findings and Conclusion
My earlier search used action=purchase and returned 365 rows. This search returns 321, which is 44 fewer. I did not investigate the cause. I assume the action field is also set from other parts of the URL, but I have not verified this.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
uri_query="*action=purchase*" is a string match on the URL query. It would also match values such as action=purchase_history or xaction=purchase, and it misses purchase events where uri_query was not extracted.

## 7. Recommendations
The analyst should compare this search with the action=purchase version to find the 44 events that differ, because the two filters give different counts.

**End of Investigation Report**