# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
List one row per client IP for web access events with a 5xx status and action=purchase in the query string, in index tutorial (time range: All time), showing each IP's most recent failure, newest first, for the customer support team.

## 2. SPL Query
```spl
index=tutorial sourcetype="access_combined_wcookie" status=5* uri_query="*action=purchase*"
| dedup clientip
| table _time, clientip, host, status, uri_path
```

## 3. Query Explanation
-index=tutorial sourcetype="access_combined_wcookie" limits the search to the web access logs from all three web servers.
-status=5* filters on the status field and matches any code starting with 5.
-uri_query="*action=purchase*" filters on the uri_query field, the same field used in A05 and A06, to keep purchase requests.
-dedup clientip keeps the first event for each client IP. Because the newest is first, that is the most recent failure for each IP.
-table _time, clientip, host, status, uri_path keeps only these five fields, in this order.

## 4. Screenshots / Evidence
![screenshot 01.png](screenshots/01.png)

## 5. Findings and Conclusion
Conclusion: 143 distinct client IPs had a failed purchase request. Support can start from the top row, which is the freshest case.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
A 5xx status shows a server error. It does not prove the purchase failed for the customer, so support may contact visitors who completed the purchase on a retry.

## 7. Recommendations
The support team should check each visitor's later activity before contacting them, because a retry may have succeeded.

**End of Investigation Report**