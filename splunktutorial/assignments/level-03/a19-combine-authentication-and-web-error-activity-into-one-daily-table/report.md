# PART 2: INVESTIGATION REPORT

## Investigation Objective
Build one daily table with failed password events and 5xx web errors on www1, www2 and www3 side by side.

## SPL Queries & Evidence
```spl
index=tutorial sourcetype="secure-2" host IN (www1, www2, www3) "failed password"
| timechart span=1d count AS failed_ssh
| append [ search index=tutorial sourcetype="access_combined_wcookie" host IN (www1, www2, www3) status=5*| timechart span=1d count AS web_5xx ]
| stats sum(failed_ssh) AS failed_ssh, sum(web_5xx) AS web_5xx BY _time
| fillnull value=0 fail ed_ssh web_5xx
| sort _time
| eval Day=strftime(_time, "%Y-%m-%d")
| table Day, failed_ssh, web_5xx
```

### Query Explanation
each search counts events per day. append puts the web error rows below the SSH rows. The second stats groups by day and collapses them into one row per day. fillnull turns empty cells into 0, and the table is sorted oldest day first.

### Evidence
![screenshot 01.png](screenshots/01.png)

## Recommendations
The operations manager should use this table as the morning view, because it replaces two screens.

**End of Investigation Report**
