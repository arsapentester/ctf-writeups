# ctf-writeups
# CTF Writeups

A collection of boot2root / CTF machine writeups documenting methodology, enumeration, exploitation, and privilege escalation — written up as structured references for learning offensive security workflow.

---

## 📁 Index

### VulnHub

| Machine | Difficulty | Highlights | Writeup |
|---|---|---|---|
| **Haste1** | Easy–Medium | Nmap + dirb recon, RCE foothold, PwnKit (CVE-2021-4034) privesc | [Vulnhub/Hastevm/README.md](./Vulnhub/Hastevm/README.md) |
| **Basic Pentesting (VTSEC)** | Easy–Medium | WordPress brute-force, PHP reverse shell, Mail Masta 1.0 LFI, PwnKit privesc, persistence | [Vulnhub/VTSEC/README.md](./Vulnhub/VTSEC/README.md) |

---

## 🧰 Common Tools Used Across Writeups

- **Recon:** `nmap`, `netdiscover`, `arp-scan`
- **Web enumeration:** `dirb`, `gobuster`, manual browsing
- **Exploitation:** Metasploit Framework, custom/public PoCs
- **Privilege escalation enumeration:** [LinPEAS](https://github.com/carlospolop/PEASS-ng)
- **Shell handling:** Python `pty.spawn`, Meterpreter

---

## 🗂 Repo Structure

```
ctf-writeups/
└── Vulnhub/
    ├── Hastevm/
    │   └── README.md
    └── VTSEC/
        └── README.md
```

---

## 📌 Notes

Each writeup follows a consistent structure:

1. Objective & environment setup
2. Reconnaissance (network + web)
3. Initial foothold
4. Shell stabilization
5. Privilege escalation enumeration & exploitation
6. Root cause analysis
7. Remediation recommendations
8. Lessons learned

More machines will be added here as they're completed.
