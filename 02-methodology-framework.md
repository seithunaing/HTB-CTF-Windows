[◀ Prev: HTB Windows Setup & Environment](01-setup-and-environment.md) · [🏠 Index](README.md) · [Next: Windows Enumeration ▶](03-windows-enumeration.md)

---

# 02 · Windows HTB Methodology Framework

## 2.1 Windows Attack Phase Cycle

| Phase | Windows-Specific Focus | Key Tools | Output |
| --- | --- | --- | --- |
| 1. Enumeration | Ports, SMB shares, users, domain name, services | nmap, enum4linux-ng, crackmapexec, rpcclient | Host map, user list, shares, domain info |
| 2. Foothold | Web exploits, exposed services, credential spray | hydra, crackmapexec, metasploit, impacket | Shell as low-priv user (WinRM, SMB exec, RDP) |
| 3. Local | whoami /all, services, tasks, | winPEAS, Seatbelt, PowerUp, | PrivEsc vector |
| Enumeration | registry, installed apps | manual checks | identified |
| 4. PrivEsc | Token abuse, service exploit, AD rights, misconfig | Rubeus, mimikatz, JuicyPotato, PowerUp | NT AUTHORITY\SYSTEM or Domain Admin |
| 5. AD | DCSync, NTDS.dit, Golden | secretsdump, mimikatz, | All domain hashes, full |
| Dominance | Ticket if DC | impacket, BloodHound | AD control |
| 6. Post-Exploit | Read flags, dump creds, document attack chain | Manual, mimikatz, secretsdump | user.txt + root.txt submitted |

## 2.2 Windows vs Linux HTB — Key Differences

| Aspect | Windows Machine | Linux Machine |
| --- | --- | --- |
| Primary protocols | SMB (445), WinRM (5985), Kerberos (88), RDP (3389) | SSH (22), HTTP (80/443), FTP (21) |
| Shell access | WinRM (evil-winrm), SMB exec, RDP, meterpreter | SSH, netcat reverse shell, bash |
| User context | Domain vs local, SYSTEM vs Administrator | root vs www-data vs service user |
| Credentials | NTLM hashes, Kerberos tickets, cleartext in registry | Passwords in files, SSH keys, shadow |
| AD presence | Most HTB Windows machines have Active Directory | Rarely — standalone Linux machines |
| PrivEsc focus | Token privileges, service permissions, AD rights | SUID, cron, sudo, kernel, capabilities |
| File paths | C:\Windows\, C:\Users\, HKLM registry | /etc, /home, /opt, /var/www |
| AV/Defender | Defender enabled on modern machines — use AMSI bypass | No AV typically |

## 2.3 When You Are Stuck — Windows Decision Tree

| Stuck At | Windows-Specific Check | Action |
| --- | --- | --- |
| No entry point | Did I check ALL ports? Is SMB accessible? WinRM? | Full port scan; try null session SMB; check WinRM |
| SMB but no access | Tried RID cycling? Guest account? Default creds? | enum4linux-ng; crackmapexec --rid-brute; kerbrute |
| Have credentials | Tried every protocol? WinRM, SMB, RDP, LDAP? | crackmapexec smb/winrm/rdp; evil-winrm; xfreerdp |
| Shell but not SYSTEM | Checked SeImpersonatePrivilege? winPEAS? Services? | whoami /all; winPEAS; PowerUp; check running services |
| Stuck on AD | Did I run BloodHound? Checked ACLs? Tried Kerberoast? | bloodhound-python -c All; check owned node paths |
| Credential found | Tried Pass-the-Hash? Password reuse all users? | crackmapexec spray; PTH with impacket; spray all users |
| Nothing in linpeas | Checked DPAPI? Credentials | Credential Manager; DPAPI blobs; |
| equiv | manager? Interesting files? | C:\Users\*\AppData |

---

[◀ Prev: HTB Windows Setup & Environment](01-setup-and-environment.md) · [🏠 Index](README.md) · [Next: Windows Enumeration ▶](03-windows-enumeration.md)
