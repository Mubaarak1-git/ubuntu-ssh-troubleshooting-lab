
# 🔐 SSH Failure Scenarios – Ubuntu Troubleshooting Lab

This section documents two common SSH failure scenarios: **Connection Refused** and **Port Blocked**. Each includes setup, error output, diagnosis, and resolution steps.

---

### 🚫 Scenario 1: SSH “Connection Refused”

**🧪 Simulated Setup**  
Stop the SSH service:
```bash
sudo systemctl stop ssh
```

**💥 Error Output**
```bash
ssh username@localhost
ssh: connect to host localhost port 22: Connection refused
```

**🔍 Diagnosis**
- SSH service is not running
- No process is listening on port 22

**🛠 Resolution**
```bash
sudo systemctl start ssh
sudo systemctl status ssh
```

**✅ Outcome**  
SSH service restored and accepting connections.

---

### 🔒 Scenario 2: SSH “Port Blocked”

**🧪 Simulated Setup**  
Enable firewall and block port 22:
```bash
sudo ufw enable
sudo ufw deny 22
```

**💥 Error Output**
```bash
ssh username@localhost
ssh: connect to host localhost port 22: No route to host
```
Or:
```bash
Connection timed out
```

**🔍 Diagnosis**
- Firewall is blocking incoming SSH traffic
- Port 22 is unreachable

**🛠 Resolution**
```bash
sudo ufw allow 22
sudo ufw status
```

**✅ Outcome**  
Port 22 is now open and SSH connections succeed.

---

### 🧠 Reflection

These scenarios simulate real-world SSH failures often encountered in cloud environments. They demonstrate:
- Service-level vs network-level issues
- Use of `systemctl` and `ufw` for diagnosis
- Clear separation of symptoms and solutions

---


