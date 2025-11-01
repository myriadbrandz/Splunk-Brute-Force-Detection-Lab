# SPL Queries — Brute Force Detection

## 🔍 Identify failed login attempts
```spl
index=* "failed password" OR EventCode=4625
| stats count by src_ip, user
| sort -count
```

## ⚠️ Detect brute-force patterns
```spl
index=* EventCode=4625
| stats count by user
| where count > 10
```
