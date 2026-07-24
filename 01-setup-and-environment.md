[🏠 Index](README.md) · [Next: Windows HTB Methodology Framework ▶](02-methodology-framework.md)

---

# 01 · HTB Windows Setup & Environment

## 1.1 HTB VPN & Account Setup

HackTheBox provides authorized intentionally vulnerable Windows machines. All activity is legal within the platform on assigned machines.

```bash
# Connect to HTB VPN (Linux attacker — Kali recommended)
sudo openvpn --config YOUR_USERNAME.ovpn

# Verify tun0 interface has an IP
ip addr show tun0
# Your HTB IP: 10.10.14.x or 10.10.16.x            (your LHOST for callbacks)

# Export attacker and target variables for convenience
export LHOST=$(ip addr show tun0 | grep 'inet ' | awk '{print $2}' | cut -d/ -f1)
export TARGET=10.10.11.xxx
echo "Attacker: $LHOST -> Target: $TARGET"
```

## 1.2 Essential Windows Pentesting Tools

| Tool | Category | Purpose | Install |
| --- | --- | --- | --- |
| nmap | Recon | Port scan, service/OS detection, SMB scripts | sudo apt install nmap |
| crackmapexec / | SMB/AD | SMB enum, spray, PTH, command | sudo apt install crackmapexec |
| nxc |  | exec, module suite |  |
| impacket-suite | AD/Windows | secretsdump, PSExec, WMIExec, GetUserSPNs, etc. | pip3 install impacket |
| evil-winrm | Shell | WinRM interactive shell (port 5985/5986) | sudo gem install evil-winrm |
| BloodHound | AD Graph | AD attack path visualization and analysis | sudo apt install bloodhound |
| bloodhound-python | AD Collection | Collect BloodHound data remotely from Kali | pip3 install bloodhound |
| Responder | NTLM Capture | NBT-NS/LLMNR poisoning to capture NTLMv2 hashes | sudo apt install responder |
| kerbrute | Kerberos | User enumeration and password spray via Kerberos | go install + kerbrute binary |
| Rubeus (Windows) | Kerberos | Kerberoast, AS-REP, ticket requests, PTT | Pre-compiled from GitHub |
| mimikatz | Creds | LSASS dump, NTLM hash, | From GitHub releases |
| (Windows) |  | cleartext, tickets |  |
| chisel | Tunneling | TCP tunneling for pivoting to internal services | GitHub jpillora/chisel |
| certipy | AD CS | Active Directory Certificate Services attacks | pip3 install certipy-ad |
| xfreerdp / rdesktop | RDP | RDP client for Windows desktop access | sudo apt install freerdp2-x11 |

## 1.3 Windows CTF Workspace Setup

```bash
# Create structured workspace per machine
MACHINE='MachineName'

TARGET='10.10.11.xxx'
mkdir -p ~/htb/$MACHINE/{nmap,smb,web,ldap,exploits,loot,shells,notes,bloodhound}
cd ~/htb/$MACHINE

# tmux session with named windows
tmux new-session -s $MACHINE -d
tmux rename-window -t $MACHINE:0 'recon'
tmux new-window -t $MACHINE -n 'attack'
tmux new-window -t $MACHINE -n 'listeners'
tmux new-window -t $MACHINE -n 'loot'
tmux attach -t $MACHINE

# /etc/hosts setup — Windows machines always use hostnames
echo "$TARGET machinename.htb machinename" | sudo tee -a /etc/hosts

# Windows machines almost always have a domain name
# Discover it during enumeration, then add:
# echo '10.10.11.xxx domain.local dc01.domain.local dc01' | sudo tee -a /etc/hosts

CRITICAL FOR WINDOWS MACHINES: /etc/hosts
```

Windows HTB machines almost always require hostname resolution. Services like SMB, Kerberos, WinRM, and LDAP use NetBIOS names and domain names — not just IPs. The very first thing to do after port scanning is discover the machine's hostname and domain name, then add them to

/etc/hosts. Kerberos authentication in particular WILL fail if you use an IP instead of the hostname.

## 1.4 Windows Pentesting Note-Taking Template

```bash
cat > notes.md << 'EOF'
# Machine: TargetName
# IP: 10.10.11.xxx
# Hostname: MACHINENAME
# Domain: domain.local
# OS: Windows Server 20xx / Windows 10
# Difficulty: Easy/Medium/Hard/Insane

## Open Ports
| Port | Service     | Version / Info |
|-------|------------|----------------|
| 445 | SMB          |                |
| 88    | Kerberos   | (DC present)   |
| 389 | LDAP         |                |
| 5985 | WinRM       |                |

## Credentials Found
| Source   | Domain   | Username | Password / Hash |
|----------|----------|----------|-----------------|

## Users Discovered
| Username | RID | Groups | Notes |

## Attack Path

1. Foothold:
2. Lateral Move:
3. Privilege Escalation:
EOF
```

---

[🏠 Index](README.md) · [Next: Windows HTB Methodology Framework ▶](02-methodology-framework.md)
