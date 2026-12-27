# PART 2: INVESTIGATION REPORT

## Investigation Objective
Find the 5 source IPs with the most failed SSH logins on www1, www2 and www3 (index tutorial, All time). Then use that list automatically to summarize their web activity.

## SPL Queries & Evidence
--- Query 1 ---
```spl
index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
| rex "(?i)failed password for (?:invalid user )?(?<ssh_user>\S+) from (?<clientip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count AS failed_attempts BY clientip
| sort 5 - failed_attempts
```

### Query Explanation
pulls the source IP from the raw text and counts failed attempts per IP. It keeps the 5 with the most.

### Evidence
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
```spl
index=tutorial sourcetype="access_combined_wcookie"
    [ search index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
      | rex "(?i)failed password for (?:invalid user )?(?<ssh_user>\S+) from (?<clientip>\d{1,3}(?:\.\d{1,3}){3})"
      | stats count AS failed_attempts BY clientip
      | sort 5 - failed_attempts
      | fields clientip ]
| stats count AS web_requests, dc(uri_path) AS distinct_pages BY clientip
| sort - web_requests
```

### Query Explanation
runs the Part A search inside square brackets first. It keeps only the IP column, and the outer search then looks only at web events from those IPs. It counts requests and distinct pages per IP, largest first.

### Evidence
![screenshot 02.png](screenshots/02.png)

## Recommendations
The security lead should review the pages requested by these five IPs before drawing conclusions, because the counts do not show what they did.

**End of Investigation Report**
