#methodology #checklist

The first 15–20 minutes of a black-box internal engagement: orient → discover → scan → first-look enumeration → get organized. Tuned to the **CYBR401 final ROE** (3 servers on `10.90.X.0/24`, unauthenticated start, grab `user.txt` + `root.txt`). After this, branch to the per-service notes. Reusable for any internal black-box box.

> **OS note:** the ROE doesn't state the OS, but all signs point to **standalone Linux** — `root.txt` is in `/root`, the §6.2 evidence command is bash (`cat user.txt; date; echo`), the testing machine is a Linux desktop, and the instructor **confirmed no Active Directory**. Treat all three as Linux; still glance at `nmap -O` / banners per host. (A lone Windows box is unlikely but not impossible — if you ever see 3389/5985, fall back to [[00 Windows Privesc Checklist]].)

> **Scope discipline (ROE):** only the **three** servers are in scope. The gateway, other testers' environments, the lab platform/D2L, and any other device that answers discovery are **OUT**. **No DoS.** Capture evidence **before** any lab reset (a reset reissues all flags). Window is **2 hours** — move.

---

## 0. Orient — lock scope before touching anything (1 min)
```bash
ip -brief a           # read THIS machine's IP -> that gives you X in 10.90.X.0/24
ip route              # confirm the subnet / gateway (gateway is OUT of scope)
```
- Write your subnet down: `SUBNET=10.90.X.0/24`. Everything below targets only that /24.
- Targets to find: **archive** (file transfer), **newsroom** (blog), **intranet** (staff portal).
- Set up loot/evidence dirs now:
```bash
mkdir -p ~/exam/{scans,loot,evidence}; cd ~/exam
```

## 1. Host discovery — find the 3 servers (2 min)
```bash
sudo nmap -sn 10.90.X.0/24 -oA scans/hosts        # ping sweep
# if that's thin, a quick top-ports sweep also reveals live hosts:
nmap -T4 --top-ports 50 10.90.X.0/24 -oA scans/sweep
```
- Expect your own box + gateway + maybe noise. **Pick the three that match the server roles.** Other devices may answer — they are **not** targets.
- Jot the IPs: `archive=10.90.X.__  newsroom=10.90.X.__  intranet=10.90.X.__`
- → see [[CYBR401 Lab 2 - Scanning and Networking]]

## 2. Full port scan — all three, in parallel (3–5 min)
```bash
# full TCP SYN scan, fast, one file per host
for ip in <archive> <newsroom> <intranet>; do
  sudo nmap -p- --min-rate 3000 -T4 $ip -oA scans/allports_$ip &
done; wait
grep -h '/tcp' scans/allports_*.nmap | grep open     # eyeball open ports
```
- `-p-` matters — the interesting service is often on a high port (your Lab 2 had 50000, 31337, 51337). Don't trust the top-1000 only.
- Note UDP only if TCP is dry: `sudo nmap -sU --top-ports 20 <ip>` (slow — last resort).

## 3. Service/version + default scripts on the open ports (3 min)
```bash
# feed back ONLY the open ports you found, per host
sudo nmap -sV -sC -p <csv_ports> <ip> -oA scans/enum_$ip
```
- `-sC` runs safe default scripts (http-title, ftp-anon, smb-os-discovery, ssl-cert…) — often hands you the first foothold hint.
- Read **every** line: versions → Exploit-DB/`searchsploit`, titles, anon access, cert names, redirects to hostnames.

## 4. Map services → the right playbook
Add any discovered hostnames to `/etc/hosts` first (vhosts/web apps often need the name):
```bash
echo "<ip> archive newsroom intranet lab.internal" | sudo tee -a /etc/hosts
```

| What you see | First move | Note |
|---|---|---|
| **21 FTP** (archive) | anonymous login, mirror everything, version→searchsploit | [[FTP Enumeration & Exploitation]] · [[CYBR401 Lab 3 - Service Exploitation & PCAP Analysis]] |
| **22 SSH** | note version; park it — come back with creds/keys you loot | [[SSH Brute Force & Attacks]] |
| **80/443 + high HTTP** (web box) | `curl -I`, root, `/robots.txt`; fingerprint → CMS or app server | [[CMS Enumeration]] · [[App Server Footholds]] · [[1. Where to even start]] |
| **111 / 2049 NFS** | `showmount -e <ip>`; mount read-only; `no_root_squash`? | [[NFS Enumeration]] |
| **139/445 SMB** | `smbclient -L //<ip> -N`, `enum4linux -a <ip>` | [[SMB + SNMP Enum]] · [[Enum4Linux]] |
| **Other high port** | `nc -nv <ip> <port>` — grab the banner, read what it says | [[netcat]] |

## 5. Web first-look — the one web box (expect only one)
```bash
whatweb http://<ip>/ ; curl -s -I http://<ip>/      # server, framework, any CMS + version
curl -s http://<ip>/robots.txt                       # disallowed paths often point at the app
# content discovery (your Lab 6 workhorse)
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/raft-medium-words.txt \
     -u http://<ip>/FUZZ -e .php,.txt,.bak,.html,.zip -ac -o scans/ffuf_<ip>.csv -of csv
```
**Fingerprint first, then branch:**
- **A CMS** (don't assume WordPress — could be Joomla, Drupal, Ghost, or a custom one): identify it, get the **exact version**, then `searchsploit` / scanner / default-cred the admin panel → [[CMS Enumeration]].
- **An app server / management UI** (Tomcat, Jenkins, phpMyAdmin, exposed `.git`…), often on a high HTTP port: default creds → built-in deploy/exec → [[App Server Footholds]].
- **A custom app**: admin/login panel, parameters, cookies → [[1. Where to even start]], [[Broken Access Control]], [[SQL Injection]], [[File Upload Vulnerabilities]], [[Local File Inclusion]]; default creds always worth a try ([[Web Login Brute Force]]).
- Either way, a **version string → `searchsploit` / Exploit-DB** is permitted by the ROE and is often the fastest path in.

## 6. Foothold → user.txt → privesc → root.txt (per server)
For each shell you land:
```bash
cat user.txt; date; echo "Liam McElligott, CYBR 401"   # EVIDENCE command (ROE §6.2) — screenshot this
```
- Then run privesc enumeration **immediately**: [[00 Linux Privesc Checklist]] (`sudo -l` first, then SUID / caps / cron / creds). Your Lab 8 boxes map straight onto it.
- Repeat the evidence command for `root.txt`.

## 7. Discipline while you work
- **Submit each flag the moment you read it** (lab platform) — don't hoard; a reset or the clock will cost you.
- **Screenshot before reset.** Evidence first, always.
- One scans/loot/evidence folder per host; name files by IP so nothing gets crossed.
- Stay in the `/24`. If something out of scope answers, ignore it.
- Point values: intranet (100) > newsroom (70) > archive (30). If stuck, bank the easy flags first, then spend time on the big one.

---
**Branch points:** [[CYBR401 Lab 2 - Scanning and Networking]] (recon) · [[CYBR401 Lab 3 - Service Exploitation & PCAP Analysis]] (services) · [[CYBR401 Lab 6 - Web Exploitation I]] (web) · [[00 Linux Privesc Checklist]] (privesc) · [[Pentest Methodology]] (full flow)
