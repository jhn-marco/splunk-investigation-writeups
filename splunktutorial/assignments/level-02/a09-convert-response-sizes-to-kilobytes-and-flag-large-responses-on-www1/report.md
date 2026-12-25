# PART 2: INVESTIGATION REPORT

## 1. Investigation Objective
Create a kilobyte field and a large/normal label for all web access events on www1 in index tutorial (time range: All time), show a 15-row sample, and count events per label, so the infrastructure team can see how much www1 traffic is large.

## 2. SPL Query
```spl
--- Query 1 ---
index=tutorial sourcetype="access_combined_wcookie" host=www1
| eval response_kb=round(bytes/1024, 2), size_label=if(bytes>3072, "large", "normal")
| sort 15 - bytes
| table _time, uri_path, bytes, response_kb, size_label

--- Query 2 ---
index=tutorial sourcetype="access_combined_wcookie" host=www1
| eval size_label=if(bytes>3072, "large", "normal")
| stats count BY size_label
```

## 3. Query Explanation
--- Query 1 ---
- `index=tutorial sourcetype="access_combined_wcookie" host=www1` limits the search to `www1` web access events using field filters.
- `| eval response_kb=round(bytes/1024, 2)` divides `bytes` by 1024 and rounds to two decimals.
- `size_label=if(bytes>3072, "large", "normal")` sets `large` when `bytes` is greater than 3,072, otherwise `normal`.
- `| sort 15 - bytes` orders by `bytes`, largest first, and keeps 15 rows.
- `| table _time, uri_path, bytes, response_kb, size_label` shows the five columns in the required order.

--- Query 2 ---
- The base search is the same. Part B needs its own search because `stats` removes fields it does not use.
- `| eval size_label=if(bytes>3072, "large", "normal")` recreates the label with the same rule.
- `| stats count BY size_label` counts the events in each label.
- Time range: `All time` for both.

## 4. Screenshots / Evidence
--- Query 1 ---
![screenshot 01.png](screenshots/01.png)

--- Query 2 ---
![screenshot 02.png](screenshots/02.png)

## 5. Findings and Conclusion
Conclusion: 3,254 of 13,628 www1 events (the large group) are over 3 KB. The sample shows the top responses are all 3,999 to 4,000 bytes.

## 6. False Positive / False Negative Assessment
### False Positives
Not applicable

### False Negatives
Not applicable

### Detection Limitations
Not applicable

## 7. Recommendations
The infrastructure team should review the pages in the large group, because 3,254 www1 events are over 3 KB.

**End of Investigation Report**