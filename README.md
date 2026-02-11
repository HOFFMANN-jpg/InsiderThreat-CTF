# InsiderThreat CTF

![Difficulty](https://img.shields.io/badge/Difficulty-Easy--Medium-yellow)
![Theme](https://img.shields.io/badge/Theme-Insider_Threat-red)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-blue)
![License](https://img.shields.io/badge/License-Educational-green)

---

## ⚠️ DISCLAIMER

**This is an intentionally vulnerable machine for educational purposes ONLY.**

### Legal & Ethical Use

✅ **ALLOWED:**
- Educational learning and security training
- Penetration testing practice in isolated environments
- CTF competitions and challenges
- Security research and awareness

❌ **PROHIBITED:**
- Deploying in production environments
- Using techniques on systems without explicit authorization
- Any illegal or unethical activities
- Circumventing security controls on live systems

**By using this project, you agree to use it ethically and legally.**

---

## Overview

**InsiderThreat** is a CTF machine simulating a realistic insider threat scenario in a corporate environment. A disgruntled employee (codename "Shadow") recently left SecureTech Corp, potentially leaving security vulnerabilities and backdoors.

**Your mission:** Perform a security assessment and achieve root access.

---

## Download

### CTF Machine File

📥 **[Download InsiderThreat.ova from Google Drive](https://drive.google.com/drive/folders/1nU1Qu8mlhrvXchE-77rFgeqCnlpRrq1-?usp=drive_link)**

**File Details:**
- **Size:** ~2.5 GB
- **Format:** OVA (Open Virtualization Appliance)
- **Platform:** VirtualBox 6.0+
- **SHA256:** `732AD8D6ABE773F80A783145FCCAE5FFC5750F4A63C9B9250F9044FBD0232336`

**Note:** Due to GitHub's file size limits, the VM is hosted on Google Drive.

---

## Quick Start

### Import Instructions

**VirtualBox:**
1. **File → Import Appliance**
2. Select `InsiderThreat_CTF_ViniciusHofman.ova`
3. Click **Import**
4. Wait for completion (~5 minutes)

### Network Configuration (REQUIRED)

After import, configure Port Forwarding:

1. Select VM → **Settings → Network → Adapter 1**
2. **Advanced → Port Forwarding**
3. Add these rules:

| Name | Protocol | Host IP   | Host Port | Guest IP   | Guest Port |
|------|----------|-----------|-----------|------------|------------|
| SSH  | TCP      | 127.0.0.1 | 2222      | 10.0.2.15  | 22         |
| HTTP | TCP      | 127.0.0.1 | 8080      | 10.0.2.15  | 80         |

### Access

**Webapp:**
```
http://127.0.0.1:8080
```

**Test Git exposure:**
```
http://127.0.0.1:8080/.git/config
```

**SSH (after exploitation):**
```bash
ssh developer@127.0.0.1 -p 2222
```

---

## Attack Path (Spoilers)

<details>
<summary>Click to reveal complete attack path</summary>

**Step 1: Foothold - Git Repository Exposure**
- Exposed `.git/` directory via HTTP
- Credentials leaked in Git history
- SSH access as 'developer' user

**Step 2: Lateral Movement - Slack Logs**
- Chat backup logs in `/var/log/securetech/`
- alice's password in plaintext
- Privilege escalation via `su alice`

**Step 3: Root Escalation - PATH Hijacking**
- Sudo misconfiguration for alice
- Vulnerable deployment script
- PATH manipulation → root shell

**Flag:** `/root/flag.txt`

</details>

---

## Learning Objectives

- Git repository exposure and information disclosure
- Credential leakage in version control systems
- Analyzing logs and documentation for sensitive data
- Lateral movement techniques in corporate networks
- Linux privilege escalation via sudo misconfiguration
- PATH hijacking attacks
- Insider threat detection and mitigation

---

## Vulnerabilities

- **CWE-200:** Information Exposure (Git repository)
- **CWE-798:** Hard-coded Credentials
- **CWE-256:** Plaintext Password Storage
- **CWE-426:** Untrusted Search Path
- **CWE-250:** Execution with Unnecessary Privileges

---

## Technical Details

### System Specifications
- **OS:** Ubuntu Server 22.04 LTS
- **RAM:** 2 GB (minimum 1 GB)
- **Disk:** 20 GB (dynamic allocation)
- **Services:** SSH (22), HTTP (80)

### Default Accounts (For Admin Only - NOT for solving!)
- Username: `developer`
- Password: `DevTest2026!`

**⚠️ Do NOT log in directly. Solve the challenge by exploiting vulnerabilities.**

---

## Security Notice

### Network Isolation

This VM is designed to run in **NAT mode** (default), providing network isolation.

**The machine is NOT accessible from:**
- Your local network (other devices)
- The internet
- Other virtual machines

Access is **only** through localhost (`127.0.0.1`) on the host machine.

### Do NOT:
- ❌ Change network mode to Bridged Adapter on untrusted networks
- ❌ Expose this VM to the internet
- ❌ Use real/personal passwords
- ❌ Run 24/7 in production environments

### Intentional Vulnerabilities:
- No firewall configured
- No fail2ban protection
- Weak sudo configuration
- Exposed Git repository
- Plaintext passwords in logs

**These are FEATURES for educational purposes, not bugs!**

---

## Documentation

Complete writeup with detailed solutions and mitigation strategies:

📚 **[View WRITEUP.md](WRITEUP.md)**

---

## Credits & Attribution

### Original Work

This CTF machine was **created from scratch** by Vinicius Hofman specifically for the Hackerin Security Team selection process.

**All original content:**
- ✅ SecureTech Corp fictional company and branding
- ✅ "Shadow" character and narrative
- ✅ Custom Slack chat logs
- ✅ Personal notes and easter eggs
- ✅ HTML/CSS web interface
- ✅ Bash scripts and configurations
- ✅ Attack path design and implementation

### Inspired By

This project draws inspiration from **publicly available security concepts**:
- OWASP Top 10 vulnerabilities
- CWE (Common Weakness Enumeration)
- Real-world corporate security failures
- CTF platforms like HackTheBox, TryHackMe, VulnHub (general methodology)

**No copyrighted material from any platform was used.**

---

## License

MIT License - See [LICENSE](LICENSE) file for details.

---

## Author

**Vinicius Hofman**  
📧 [hoffmanndevsecops@gmail.com]
🔗 [GitHub](https://github.com/HOFFMANN-jpg)

---

## Contributing

This project is primarily educational. For suggestions or improvements, feel free to open an issue.

---

**Created with ❤️ for educational purposes**