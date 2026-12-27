# PART 2: INVESTIGATION REPORT

## Investigation Objective
Check whether the lookup http_status_codes_v1 covers every status code in the web access logs. Part A counts matched and unmatched events. Part B lists the missing codes. Part C repeats Part A after the lookup is fixed

## SPL Queries & Evidence
--- Query 1 ---
```spl
index=tutorial sourcetype="access_combined_wcookie"
| lookup http_status_codes_v1 status OUTPUT status_name
| eval lookup_result=if(isnotnull(status_name), "Matched", "Not Matched")
| stats
    count AS total_events
    count(eval(lookup_result="Matched")) AS matched
    count(eval(lookup_result="Not Matched")) AS unmatched
```

### Query Explanation
passes every event through the lookup. An event counts as matched if the lookup filled in status_name, and as not matched if the field is empty. One row shows the total, matched and unmatched numbers.

### Evidence
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
```spl
index=tutorial sourcetype="access_combined_wcookie"
| lookup http_status_codes_v1 status OUTPUT status_name, status_class
| where isnull(status_name)
| stats count BY status
| sort - count
```

### Query Explanation
keeps only the events with no match and counts them by status code, largest first. This shows which codes are missing from the table.

### Evidence
![screenshot 02.png](screenshots/02.png)

--- Query 3 ---
```spl
index=tutorial sourcetype="access_combined_wcookie"
| lookup http_status_codes status OUTPUT status_name
| eval lookup_result=if(isnotnull(status_name), "Matched", "Not Matched")
| stats
    count AS total_events
    count(eval(lookup_result="Matched")) AS matched
    count(eval(lookup_result="Not Matched")) AS unmatched
```

### Query Explanation
repeats Part A with the corrected lookup to confirm that no event is left unmatched

### Evidence
![screenshot 03.png](screenshots/03.png)

## Recommendations
The platform team should replace the colleague's file with the fixed one, because the original misses 406 and 505

**End of Investigation Report**
