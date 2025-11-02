# Dashboard Panels — Brute Force Detection
Panels suggested:
1. Top source IPs by failed logins — table (src_ip, failed_count)
2. Top targeted users — bar chart (user, failed_count)
3. Time chart — failed logins over last 24h (timechart span=15m count)
4. Rapid failure heatmap — two-dimensional (src_ip vs user)

Example SPL for timechart:
```spl
index=windows EventCode=4625
| timechart span=15m count as failed_logins
```
