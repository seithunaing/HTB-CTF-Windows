<div align="center">

# 🪟 HackTheBox — Windows Machine CTF Guide

### Complete Methodology — Enumeration to Admin/ Domain Admin

**`Easy`** • **`Medium`** • **`Hard`** • **`Insane`** — All Levels Covered

`Enumeration → Foothold → Privilege Escalation → Lateral Movement → Domain Admin`

</div>

---

> [!WARNING]
> **Authorized Use Only.** This material is intended for use against **HackTheBox lab machines** and other explicitly authorized, controlled environments for educational purposes. All techniques documented here are for legal penetration-testing practice only. Do not use them against systems you do not own or have written permission to test.

---

## 📖 About

A complete, hands-on methodology reference for rooting HackTheBox Windows machines across every difficulty tier — from initial enumeration through Active Directory compromise to Domain Admin. Each chapter is a standalone Markdown file, wired together with prev/index/next navigation for easy reading on GitHub.

**Version 1.0 · 2026 · Windows Edition**

## 🎯 Difficulty Overview

| Tier | Typical Chain | Key Concepts |
| --- | --- | --- |
| 🟢 **Easy** | 1–2 step foothold, service-account privesc | SMB null session, default creds, public CVE, `SeImpersonate` potato, unquoted service path |
| 🟡 **Medium** | 2–3 step chain, AD almost always present | Kerberoasting / AS-REP, NTLM relay, password spray, ACL abuse, Pass-the-Hash |
| 🔴 **Hard** | 3–4 step chain, deep AD misconfiguration | BloodHound paths, delegation attacks, AD CS abuse, DCSync / Golden Ticket |
| 🟣 **Insane** | Multi-stage, research + binary exploitation | Forest trusts, ADCS ESC1–ESC8 chains, advanced DPAPI, Shadow Credentials, DCShadow |

## 📚 Table of Contents

| # | Chapter | Focus |
| --- | --- | --- |
| 01 | [HTB Windows Setup & Environment Configuration](01-setup-and-environment.md) | Account, VPN, tooling, workspace, notes template |
| 02 | [Windows HTB Methodology Framework](02-methodology-framework.md) | Phase cycle, decision flow, time budgets |
| 03 | [Windows Enumeration — Complete Methodology](03-windows-enumeration.md) | Port scan, SMB, LDAP, RID cycling, service enum |
| 04 | [SMB & Active Directory Attack Techniques](04-smb-and-ad-attacks.md) | NTLM relay, Kerberoasting, AS-REP, password spray |
| 05 | [Web Application Attacks on Windows Targets](05-web-attacks.md) | IIS, upload bypass, web app to foothold |
| 06 | [Initial Access — Gaining a Windows Foothold](06-initial-access.md) | Shells, evil-winrm, PSExec, stabilisation |
| 07 | [Windows Privilege Escalation — Complete Methodology](07-privilege-escalation.md) | Potato attacks, SeBackup, unquoted paths, AlwaysInstallElevated |
| 08 | [Easy Windows Machines — Methodology](08-easy-machines.md) | Standard workflow, common foothold vectors |
| 09 | [Medium Windows Machines — Methodology](09-medium-machines.md) | AD enumeration, chained privesc, lateral movement |
| 10 | [Hard Windows Machines — Methodology](10-hard-machines.md) | Delegation, AD CS, complex ACL chains |
| 11 | [Insane Windows Machines — Methodology](11-insane-machines.md) | Forest trusts, ESC chains, binary exploitation |
| 12 | [Active Directory — Comprehensive Attack Reference](12-active-directory-attacks.md) | BloodHound, DCSync, full impacket suite |
| 13 | [Credential Attacks & Hash Cracking](13-credential-attacks.md) | Hash cracking, DPAPI, credential hunting |
| 14 | [Lateral Movement & Pivoting — Windows](14-lateral-movement.md) | Pass-the-Hash, Pass-the-Ticket, tunneling |
| 15 | [Post-Exploitation — Flags & Domain Dominance](15-post-exploitation.md) | Flags, persistence, loot, cleanup |
| 16 | [AMSI Bypass & Windows Defender Evasion](16-amsi-defender-evasion.md) | AMSI bypass, Defender evasion techniques |
| 17 | [Master Cheatsheet — All Windows Levels](17-master-cheatsheet.md) | Decision trees, quick references |

## 🧰 Core Toolkit

`nmap` · `crackmapexec` / `netexec` · `impacket` · `evil-winrm` · `BloodHound` · `Responder` · `kerbrute` · `Rubeus` · `mimikatz` · `certipy` · `chisel` · `john` / `hashcat`

## 🧭 The Golden Rules

1. **Add hostname AND domain to `/etc/hosts`** before attempting any Kerberos authentication.
2. **Try every credential on every protocol** — SMB, WinRM, RDP, LDAP, MSSQL. Credential reuse is everywhere.
3. **Run BloodHound the moment you have valid domain creds** — it shows you the path to Domain Admin.
4. **Check `whoami /priv` immediately after every shell** — `SeImpersonatePrivilege` is your fastest route to SYSTEM.
5. **Password-spray with Season+Year patterns** (`Winter2024!`, `Spring2025!`) — highly effective on real HTB machines.
6. **Read user AD `description` fields** — a shocking number of machines store credentials there.
7. **AMSI bypass FIRST** before running any PowerShell tooling.
8. **Always run `certipy find`** — AD CS is present and misconfigured on a large share of Hard/Insane machines.

---

<div align="center">

**Happy Hacking on HackTheBox Windows! 🪟⚔️**

</div>
