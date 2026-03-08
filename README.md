# 📊 System Monitoring Script

A Bash script that monitors system health in real time —
checking CPU, memory, disk usage, and critical services,
with threshold-based alerts and logging.

---

## 📌 Why This Matters

Manual monitoring doesn't scale. This script automates
health checks — a core DevOps and sysadmin skill that
shows you think in automation.

---

## 🎯 What This Script Does

- ✅ Monitors CPU usage with configurable threshold
- ✅ Monitors RAM / memory usage
- ✅ Checks disk usage across all mounted filesystems
- ✅ Verifies critical services are running (sshd, httpd, firewalld)
- ✅ Displays top 5 processes by CPU and memory
- ✅ Checks network connectivity
- ✅ Logs all warnings and critical alerts to a log file
- ✅ Optional email alert support

---

## 🛠️ Tools & Concepts Used

| Tool / Command | Purpose |
|---|---|
| `top` / `ps` | CPU and process monitoring |
| `free` | Memory usage |
| `df` | Disk space usage |
| `systemctl` | Service status check |
| `ping` | Network connectivity test |
| `tee` + log file | Persistent alert logging |
| Bash functions | Modular script structure |

---

## 💻 Environment

- **OS:** Rocky Linux 9 / RHEL 9
- **Shell:** Bash
- **Log File:** `/var/log/system-health.log`

---

## 🚀 How to Run
```bash
# Give execute permission
chmod +x bash-monitoring-script.sh

# Run the script
./bash-monitoring-script.sh

# Run with email alerts
./bash-monitoring-script.sh --email admin@example.com
```

---

## ⚙️ Configure Thresholds

Edit the top of the script to set your own limits:
```bash
CPU_THRESHOLD=80    # Alert if CPU exceeds 80%
MEM_THRESHOLD=85    # Alert if memory exceeds 85%
DISK_THRESHOLD=90   # Alert if disk exceeds 90%
SERVICES=("sshd" "httpd" "firewalld")
```

---

## 📋 Sample Output
```
╔══════════════════════════════════════════════╗
║         🐧 Linux System Health Monitor        ║
╚══════════════════════════════════════════════╝

── CPU Usage ──────────────────────────────────
  CPU Usage : 23%
  [OK]    CPU usage is within normal range

── Memory Usage ────────────────────────────────
  Used      : 1.2 GB  (61%)
  [OK]    Memory usage is within normal range

── Service Status ──────────────────────────────
  [OK]    sshd is running
  [CRIT]  httpd is NOT running!
```

---

## 📋 Skills Demonstrated

- Bash scripting and automation
- System resource monitoring
- Conditional logic and threshold alerting
- Service health checking
- Log file management
- DevOps monitoring mindset

---

## 👤 Author

**Hubaib** — Desktop Engineer | Linux Enthusiast
🔗 [GitHub Profile](https://github.com/kphubaib)
