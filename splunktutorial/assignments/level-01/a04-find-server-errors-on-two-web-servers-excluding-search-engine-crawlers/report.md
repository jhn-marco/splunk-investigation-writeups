# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Find web access events with a 5xx status on www1 and www2 in index tutorial (time range: All time), excluding Googlebot, so the operations team can see how many errors affect real visitors.

## 2. SPL Query
```spl
index=tutorial sourcetype="access_combined_wcookie" status=5* (host=www1 OR host=www2) NOT "Googlebot"
```

## 3. Query Explanation
-index=tutorial and sourcetype="access_combined_wcookie" limit the search to the web access logs.
-status=5* matches any status starting with 5, so the codes are not listed one by one.
-(host=www1 OR host=www2) keeps only the two hosts. The parentheses group the OR so it applies only to the host condition.
-NOT "Googlebot" removes events whose raw text contains Googlebot. Keyword matching ignores case.
-Time range: All time.

## 4. Screenshots / Evidence
![screenshot 01.png](screenshots/01.png)

## 5. Findings and Conclusion
Conclusion: 1,307 server error events on www1 and www2 are not attributed to Googlebot.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
The result is called "real visitors" only by assumption. I did not verify that the remaining events are all human traffic.

## 7. Recommendations
The operations team should review the status values and hosts in these events next, because the count alone does not show where the errors come from.

**End of Investigation Report**