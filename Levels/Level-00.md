# OverTheWire Bandit | Level 0 — SSH Fundamentals

| Category | Details |
|----------|---------|
| Difficulty | Beginner |
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Protocol | SSH |
| Default SSH Port | 22 |
| Lab Port | 2220 |
| Status | ✅ Completed |

## 1. Objective

My objective was to establish a secure remote connection
to the Bandit server using Secure Shell (SSH) and understand
the fundamentals of remote authentication.

## 2. Concepts Learned

- Secure Shell (SSH)
- Remote Authentication
- Hostname Resolution
- Default and Non-Standard Ports
- Remote User Identification
- Basic Network Troubleshooting

## 3. Practical Implementation

### Step 1 – Understanding Connection Requirements

I identified the hostname, username, password and port
required to establish an SSH connection.

### Step 2 – Establishing an SSH Connection

I opened my Kali Linux terminal and executed the SSH command.

```bash
ssh -p 2220 USERNAME@bandit.labs.overthewire.org
```

### Command Breakdown

| Component | Description |
|-----------|-------------|
| `ssh` | Establishes an encrypted remote connection |
| `-p` | Specifies the destination port |
| `2220` | Custom SSH port |
| `USERNAME` | Remote user account |
| `@` | Separates username and hostname |
| `bandit.labs.overthewire.org` | Remote server hostname |

### Step 3 – Authentication

I entered the required password when prompted.

I observed that the terminal did not display any
characters while entering the password.

### Step 4 – Login Verification

After successful authentication, I cleared the terminal
and verified my current user account.

```bash
clear
whoami
```

### Practical Screenshot

![SSH Login Verification](../Screenshots/Level-00/01-SSH-Login-Verification.png)

## 4. Challenges Faced and Troubleshooting

### Error Encountered

```text
Could not resolve hostname:
Name or service not known
```

### Root Cause

I accidentally added an extra tilde (~) at the end
of the hostname while executing the SSH command.

Incorrect hostname:

```text
bandit.labs.overthewire.org~
```

Correct hostname:

```text
bandit.labs.overthewire.org
```

### Resolution

I removed the extra character and executed the
corrected SSH command. The connection was successful.

### Lesson Learned

Even a single incorrect character in a hostname
can cause a hostname resolution failure.

I learned to verify command syntax and hostnames
before investigating network connectivity issues.

## 5. What I Learned

- How SSH establishes a secure remote connection.
- How to connect using a non-standard SSH port.
- How to verify the current user using whoami.
- How incorrect hostnames affect connectivity.
- The difference between local and remote sessions.
- The importance of reading error messages carefully.

## 6. SOC Analyst Perspective

SSH is commonly used for remote system administration.

From a defensive security perspective, a SOC Analyst
may investigate:

- Multiple failed authentication attempts.
- Unexpected successful logins.
- Suspicious source IP addresses.
- Unusual login timestamps.
- SSH connections on non-standard ports.

This exercise helped me understand why monitoring
SSH activity should include more than port 22.

## 7. Result

Successfully established an SSH connection to the
Bandit server and verified the remote user account.

**Level Status:** ✅ Successfully Completed

## 8. References

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- [Bandit Level 0](https://overthewire.org/wargames/bandit/bandit0.html)
- [SSH Manual](https://man.openbsd.org/ssh)

---

Credentials have been excluded from this documentation.

**Credits:** OverTheWire Community
