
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

### 🔐 Scenario 3: `Permission denied (publickey)`

#### 💡 What It Means
SSH is trying to authenticate using a **public key**, but the server **doesn't accept** the key you're offering.

#### 🔍 Common Causes
- **No matching public key** in the server’s `~/.ssh/authorized_keys`
- Wrong **file permissions** on `.ssh` or `authorized_keys`
- You're using the **wrong private key** locally
- SSH agent isn't forwarding the key (especially in remote setups)

#### 🛠️ How to Fix
- Ensure your public key is correctly added to the server:
  ```bash
  cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
  ```
- Set correct permissions:
  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/authorized_keys
  ```
- Use the correct private key:
  ```bash
  ssh -i ~/.ssh/id_rsa user@host
  ```
- Check SSH config:
  ```bash
  cat ~/.ssh/config
  ```

---

### 🔄 Scenario 4: **SSH key mismatch**

#### 💡 What It Means
The server has a **different fingerprint** than expected—your client thinks the server’s identity has changed.

#### 🔍 Common Causes
- Server was **reinstalled** or its SSH keys were regenerated
- You're connecting to a **different server** at the same IP
- Possible **man-in-the-middle attack** (rare but serious)

#### 🛠️ How to Fix
- View the warning:
  ```bash
  ssh user@host
  ```
- Remove the old key from known hosts:
  ```bash
  ssh-keygen -R host_or_ip
  ```
- Reconnect and accept the new fingerprint:
  ```bash
  ssh user@host
  ```

---









