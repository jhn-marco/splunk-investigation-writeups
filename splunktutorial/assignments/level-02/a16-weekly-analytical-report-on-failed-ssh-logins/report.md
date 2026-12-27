# PART 2: INVESTIGATION REPORT

## Investigation Objective
Report failed SSH logins on www1, www2 and www3 (index tutorial, All time). Part A splits the daily volume by account type. Part B ranks the top 5 source IPs and shows when each was active.

## SPL Queries & Evidence
--- Query 1 ---
```spl
index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
| rex "(?i)failed password for (?<invalid_part>invalid user )?(?<ssh_user>\S+) from (?<ssh_src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| eval account_type=if(isnotnull(invalid_part), "nonexistent account", "existing account")
| timechart span=1d count BY account_type
```

### Query Explanation
pulls the username and IP out of the raw text. It also captures the words "invalid user" when they are present. It labels an event "nonexistent account" if those words are there and "existing account" if not. It then counts events per day for each label.

### Evidence
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
```spl
index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
| rex "(?i)failed password for (?<invalid_part>invalid user )?(?<ssh_user>\S+) from (?<ssh_src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count AS attempts, dc(ssh_user) AS usernames, min(_time) AS first_seen, max(_time) AS last_seen BY ssh_src_ip
| sort 5 - attempts
| eval first_seen=strftime(first_seen, "%Y-%m-%d %H:%M:%S"), last_seen=strftime(last_seen, "%Y-%m-%d %H:%M:%S")
| table ssh_src_ip, attempts, usernames, first_seen, last_seen
```

### Query Explanation
counts attempts and distinct usernames for each source IP and records the earliest and latest event time. It keeps the 5 IPs with the most attempts and converts the two times to readable text after the ranking.

### Evidence
![screenshot 02.png](screenshots/02.png)

## Recommendations
The security lead should review the activity of the top 5 IPs by server and username before acting, because the counts show volume, not intent.

**End of Investigation Report**
