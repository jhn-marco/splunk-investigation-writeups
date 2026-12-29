# PART 2: INVESTIGATION REPORT

## Investigation Objective
Build a per-IP table of failed SSH logins on www1, www2 and www3 and web requests (index tutorial, All time). Part A uses join. Part B produces the same table with a single search. Then compare the two approaches.

## SPL Queries & Evidence
--- Query 1 ---
```spl
index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
| rex "(?i)failed password for (?:invalid user )?\S+ from (?<clientip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count AS failed_ssh BY clientip
| join type=left clientip
    [ search index=tutorial sourcetype="access_combined_wcookie"
      | stats count AS web_requests BY clientip ]
| fillnull value=0 web_requests
| sort 10 - failed_ssh
| table clientip, failed_ssh, web_requests
```

### Query Explanation
counts failed logins per IP, then attaches each IP's web request count from a second search. A left join keeps IPs that have no web activity, and fillnull shows them as 0.

### Evidence
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
```spl
(index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password")
OR (index=tutorial sourcetype="access_combined_wcookie")
| rex "(?i)failed password for (?:invalid user )?\S+ from (?<clientip>\d{1,3}(?:\.\d{1,3}){3})"
| eval is_ssh=if(sourcetype="secure-2", 1, 0), is_web=if(sourcetype="access_combined_wcookie", 1, 0)
| stats sum(is_ssh) AS failed_ssh, sum(is_web) AS web_requests BY clientip
| where failed_ssh>0
| sort 10 - failed_ssh
| table clientip, failed_ssh, web_requests
```

### Query Explanation
reads both logs in one search and labels each event as SSH or web. It then counts both kinds per IP. where failed_ssh>0 drops IPs that only appear in the web log, which matches the "IPs with failed logins" scope of Part A.

### Evidence
![screenshot 02.png](screenshots/02.png)

## Recommendations
use the single-search version for the daily view, because it avoids subsearch limits.

**End of Investigation Report**
