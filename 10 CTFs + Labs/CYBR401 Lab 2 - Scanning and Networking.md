# CYBR401 Lab 2 Scanning and Networking: Writeups

Dec 6, 2026 · @Liam

## Setup and scope

The lab ran from host 172.30.5.10 (recon) against the 172.30.5.0/24 subnet, and every scan stayed inside it.

| Host | Name | Open ports |
| --- | --- | --- |
| 172.30.5.1 | lms-labs | 22/tcp ssh |
| 172.30.5.20 | portal | 80/tcp http (nginx 1.31.4), 50000/tcp |
| 172.30.5.30 | svcbox | 21/tcp ftp, 22/tcp ssh |
| 172.30.5.40 | dbhost | 3306/tcp mysql, 8080/tcp http-proxy |
| 172.30.5.50 | dns | 53/tcp and 53/udp (dnsmasq 2.92rel2), 161/udp snmp |
| 172.30.5.60 | hidden (no DNS name) | 31337/tcp |
| 172.30.5.77 | workstation | 9999/tcp, 51337/tcp |

## Writeups 1–7

### 1. Host Discovery: `CYBR401{host_discovery_ef12d1d0}`

Run `nmap -sn 172.30.5.0/24` to list live hosts. The workstation at 172.30.5.77 has port 9999 open, and its banner carries the asset-tag. The banner appears in `nmap -sV -sC` output and in `nc 172.30.5.77 9999`.

### 2. Open Ports: `CYBR401{open_ports_37229167}`

Run `nmap <host>` on each host to see its top ports. The token appears in the dbhost MySQL probe output on port 3306. This mapping needs checking against the lab's wording.

### 3. Version Detection: `CYBR401{version_detect_5902aa56}`

Run `nmap -sV -sC -p <ports>` to fingerprint services. The token appeared in that output. The host was not recorded, so re-run `nmap -sV` on the open ports to confirm.

### 4. The Full Range: `CYBR401{full_scan_a7a44fb5}`

`nmap -p-` on the portal (172.30.5.20) finds port 50000. `nc 172.30.5.20 50000` returns the portal admin backchannel token.

### 5. Beyond TCP: `CYBR401{udp_scan_c1c9a7ef}`

`sudo udpscan dns 53,161` shows 161/udp open (SNMP) on 172.30.5.50. `sudo nmap -sU` prompted for a password, which was not supplied. A raw SNMP v2c GET for sysDescr with community `public` sent via `nc -u` returns the token.

### 6. Anonymous FTP: `CYBR401{ftp_anon_b70d539d}`

`curl ftp://anonymous:anonymous@172.30.5.30/pub/` lists `README` and `manifest.txt`. The manifest contains `recovered-token`.

### 7. Reading the Headers: `CYBR401{http_headers_ea39a0e5}`

`curl -sI http://172.30.5.20/` returns an `X-Lab-Token` header that holds the flag.

## Writeups 8–13

### 8. What Robots Hide: `CYBR401{robots_3c77657a}`

`curl http://172.30.5.20/robots.txt` contains `Disallow: /internal/`. `curl http://172.30.5.20/internal/` returns `internal-token`, which holds the flag.

### 9. Ask the Nameserver: not solved

I tried `dig TXT` against 172.30.5.50 with about 30 names, plus `CH TXT` for `version.bind`, `hostname.bind`, `id.server`, and `authors.bind`, a zone transfer, and a reverse PTR lookup. None returned a flag. The banner's `name` is a placeholder for a name I have not guessed.

### 10. Banner Grab: `CYBR401{db_banner_4dc636dd}` (likely)

The dbhost MySQL banner on port 3306 carries `db-banner-token`. I took this from `nmap -sV` output, not from a direct `nc` to port 3306.

### 11. Default Scripts: `CYBR401{nse_scripts_562143f8}`

`nmap -sC` runs the `http-title` script on portal port 80. The title reads "Lab Portal" and includes the flag.

### 12. The Cleartext Leak: `CYBR401{cleartext_leak_74707008}`

`nc 172.30.5.60 31337` returns the SYNCD banner with `cleartext-token`. The internal robots page also says someone left credentials on the SYNCD box.

### 13. Your Own Scanner: `CYBR401{connect_scan_3115235f}`

`nmap -p- --min-rate 3000` across the hosts shows 51337/tcp on the workstation, which is outside the top ports. `nc 172.30.5.77 51337` returns `connect-scan token`. I used nmap rather than writing a scanner. For study, write a Python loop around `socket.connect_ex` that scans ports 1–65535 and reads a banner from each open port.

## Flag summary

12 of 13 flags found. Ask the Nameserver is open.

| # | Challenge | Flag | Source |
| --- | --- | --- | --- |
| 1 | Host Discovery | `CYBR401{host_discovery_ef12d1d0}` | workstation 9999 banner |
| 2 | Open Ports | `CYBR401{open_ports_37229167}` | dbhost 3306 probe (check mapping) |
| 3 | Version Detection | `CYBR401{version_detect_5902aa56}` | nmap -sV output (host not recorded) |
| 4 | The Full Range | `CYBR401{full_scan_a7a44fb5}` | portal 50000 |
| 5 | Beyond TCP | `CYBR401{udp_scan_c1c9a7ef}` | SNMP 161/udp on dns |
| 6 | Anonymous FTP | `CYBR401{ftp_anon_b70d539d}` | svcbox FTP pub/manifest.txt |
| 7 | Reading the Headers | `CYBR401{http_headers_ea39a0e5}` | portal X-Lab-Token header |
| 8 | What Robots Hide | `CYBR401{robots_3c77657a}` | portal /internal/ |
| 9 | Ask the Nameserver | not found | dns TXT, not solved |
| 10 | Banner Grab | `CYBR401{db_banner_4dc636dd}` | dbhost 3306 banner (likely) |
| 11 | Default Scripts | `CYBR401{nse_scripts_562143f8}` | portal http-title |
| 12 | The Cleartext Leak | `CYBR401{cleartext_leak_74707008}` | hidden 31337 SYNCD banner |
| 13 | Your Own Scanner | `CYBR401{connect_scan_3115235f}` | workstation 51337 |

## Open items

- [ ] Find the Ask the Nameserver flag. The DNS TXT name is not yet known.
- [ ] Confirm the Open Ports mapping. The token came from the dbhost 3306 probe, and the challenge wording was not checked.
- [ ] Confirm the Version Detection host. Re-run `nmap -sV` on the open ports and note which host returns the token.
- [ ] Confirm the Banner Grab mapping by running `nc 172.30.5.40 3306` directly.
