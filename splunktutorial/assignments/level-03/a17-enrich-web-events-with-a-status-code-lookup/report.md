# PART 2: INVESTIGATION REPORT

## Investigation Objective
Enrich web access events (index tutorial, All time) with a readable status name and class from the lookup http_status_codes. Part A shows 10 enriched events. Part B counts all events by class and name.

## SPL Queries & Evidence
--- Query 1 ---
```spl
index=tutorial sourcetype="access_combined_wcookie"
| lookup http_status_codes status OUTPUT status_name, status_class
| head 10
| table _time, host, status, status_name, status_class
```

### Query Explanation
matches each event's status to the lookup and adds the name and class. It shows the 10 newest events.

### Evidence
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
```spl
index=tutorial sourcetype="access_combined_wcookie"
| lookup http_status_codes status OUTPUT status_name, status_class
| stats count BY  status_class, status_name 
| sort - count
```

### Query Explanation
adds the same two fields to every event, counts events per class and name, and lists the largest group first.

### Evidence
![screenshot 02.png](screenshots/02.png)

## Recommendations
The operations manager should use status_class in weekly reports, because it replaces codes she/he has to look up

**End of Investigation Report**
