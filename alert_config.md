# Splunk Alert Configuration

**Alert Name:** Brute Force Login Alert  
**Description:** Detects excessive failed login attempts in short time frames

---

### ✅ Trigger Condition
More than **10 failed login attempts** in **5 minutes**

### 🔔 Alert Action
- Email security team
- Include user + source IP in message

---

### 📌 SPL Used for Alert Trigger
```spl
index=* EventCode=4625
| stats count by user
| where count > 10
```
