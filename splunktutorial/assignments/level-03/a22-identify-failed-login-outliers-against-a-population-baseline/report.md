# PART 2: INVESTIGATION REPORT

## Investigation Objective
find which source IPs have far more failed SSH logins than the typical IP. The data is failed password events on www1, www2 and www3 in index tutorial, over All time. An IP is flagged if its count is more than 3 times the average across all IPs.

## SPL Queries & Evidence
```spl
index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
| rex "(?i)failed password for (?:invalid user )?\S+ from (?<clientip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count AS failed_attempts BY clientip
| eventstats avg(failed_attempts) as baseline_raw
| where failed_attempts > 3 * baseline_raw
| eval baseline = round(baseline_raw, 2), multiple = round(failed_attempts / baseline_raw, 2)
| sort - failed_attempts
| table clientip, failed_attempts, baseline, multiple
```

### Query Explanation
count the failed logins for each IP first. Then eventstats works out the average of those counts and puts it on every row, so I can compare each IP to it without losing any rows. The where keeps only the IPs above 3 times the average. I round the numbers last, only so the table is easier to read.

### Evidence
![screenshot 01.png](screenshots/01.png)

## Recommendations
team should look at these 3 IPs first, because they are well above the average

**End of Investigation Report**
