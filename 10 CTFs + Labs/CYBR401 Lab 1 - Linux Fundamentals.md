# CYBR401 CTF Lab 1 Writeup: Target 01 Flags and Techniques

Dec 6, 2026

## Overview

All 13 flags were recovered on the `analyst` account on target-01. Each row gives the technique a challenge tests and the flag it returned.

| # | Challenge | Technique | Flag |
| --- | --- | --- | --- |
| 1 | Orient | Relative paths from /etc | `CYBR401{orient_74f6ba49}` |
| 2 | Path Lookup | PATH resolution with type -a | `CYBR401{path_a8807251}` |
| 3 | Read the Manual | man page, searched for text | `CYBR401{manual_554cb22d}` |
| 4 | A Name Is a Door | Symlink resolution | `CYBR401{symlink_d5cc5660}` |
| 5 | History Lesson | Reading another user's shell history | `CYBR401{history_d80586ad}` |
| 6 | Hidden in Plain Sight | Dotfiles with ls -la | `CYBR401{hidden_334a697b}` |
| 7 | Lock It Down | chmod 0400 and a permission check | `CYBR401{octal_97092d9b}` |
| 8 | SUID Spotted | Finding setuid binaries | `CYBR401{suid_5286133f}` |
| 9 | Hide the Errors | Stdout and stderr redirection | `CYBR401{redirect_0106bc3c}` |
| 10 | Field Work | Field extraction from /etc/passwd | `CYBR401{fields_337c0b67}` |
| 11 | Needle in Logs | Recursive search of /var/log | `CYBR401{grep_26b65c12}` |
| 12 | Leaky Process | Process argv in ps | `CYBR401{process_0aa39afb}` |
| 13 | Environ Leak | Process environment via /proc | `CYBR401{environ_09bdea3b}` |

Submit each flag under its challenge number in the lab panel.

## Filesystem and navigation

### 1. Orient

From `/etc`, the relative path `../usr/share/doc/lab/welcome.txt` reaches the welcome note. Commands: `cd /etc`, then `cat ../usr/share/doc/lab/welcome.txt`. Flag: `CYBR401{orient_74f6ba49}`.

### 2. Path Lookup

The PATH ends in `/opt/app/bin`, which `/etc/profile.d/labpath.sh` appends. `type -a assetid` shows that the command resolves only to `/opt/app/bin/assetid`. Commands: `type -a assetid`, then `assetid`. Flag: `CYBR401{path_a8807251}`.

### 3. Read the Manual

The man page is `/usr/share/man/man1/assetid.1.gz`. Interactively, run `man assetid` and press `/`, then type `CYBR`. Non-interactively: `MANPAGER=cat man assetid | col -b | grep -n -i CYBR`. The match sits under the line that says the maintenance token is. Flag: `CYBR401{manual_554cb22d}`.

### 4. A Name Is a Door

`ls -la ~` shows `link-to-secret` as a symlink. `readlink -f ~/link-to-secret` prints the real target, `/opt/app/vault/token`. `cat ~/link-to-secret` prints the flag. Flag: `CYBR401{symlink_d5cc5660}`.

### 5. History Lesson

`/home/oldadmin/.bash_history` is readable by the `analyst` account. The history echoes the flag. It also shows `sudo systemctl restart statusd` and `crontab -l`, which point to the statusd daemon in challenges 12 and 13. Commands: `cat /home/oldadmin/.bash_history`. Flag: `CYBR401{history_d80586ad}`.

## Files and permissions

### 6. Hidden in Plain Sight

Plain `ls` hides dotfiles. `ls -la ~` shows `.config`, and `ls -la ~/.config/app` shows `.token`. Commands: `ls -la ~`, `ls -la ~/.config/app`, then `cat ~/.config/app/.token`. Flag: `CYBR401{hidden_334a697b}`.

### 7. Lock It Down

`~/vault/private` starts at mode 0644. `permcheck checkperms ~/vault/private` rejects it and asks for exactly 0400. After `chmod 0400 ~/vault/private`, `stat -c '%a %n' ~/vault/private` reports `400`, and the same check passes and prints a token. Commands: `stat -c '%a %n' ~/vault/private`, `permcheck checkperms ~/vault/private`, `chmod 0400 ~/vault/private`, then the check again. Flag: `CYBR401{octal_97092d9b}`.

### 8. SUID Spotted

`find / -xdev -perm -4000 -type f 2>/dev/null` lists setuid binaries. Most results are standard system tools in `/usr/bin`. Two are outside that set: `/usr/local/bin/permcheck` and `/opt/app/bin/hostinfo`. `permcheck` belongs to challenge 7, so the odd one for this challenge is `hostinfo`. Running `hostinfo` prints `maintenance token: CYBR401{suid_5286133f}`. Flag: `CYBR401{suid_5286133f}`.

## Redirection and text

### 9. Hide the Errors

`/usr/local/bin/noisegen` writes a token to stdout alongside other output. Sending stderr to `/dev/null` leaves only the token line. Command: `noisegen 2>/dev/null`. Flag: `CYBR401{redirect_0106bc3c}`.

### 10. Field Work

The fields in `/etc/passwd` are separated by colons, and field 5 is the comment (GECOS) field. The `appsvc` entry's comment holds the flag. Command: `awk -F: '$1=="appsvc"{print $5}' /etc/passwd`. Equivalent: `grep '^appsvc:' /etc/passwd | cut -d: -f5`. Flag: `CYBR401{fields_337c0b67}`.

### 11. Needle in Logs

A recursive search of the log tree finds the match in `/var/log/app/audit.log`. Command: `grep -rIl CYBR401 /var/log`. Then `grep -n CYBR401 /var/log/app/audit.log` shows the line: an AUDIT entry labeled `recovery-token`. Flag: `CYBR401{grep_26b65c12}`.

## Processes

### 12. Leaky Process

The `statusd` daemon runs `/opt/app/bin/statusd.py` as the `analyst` account, with its process name renamed to `statusd`. Its command line still carries a `--token=` argument. Command: `ps -eo pid,user,args | grep '[s]tatusd'`. The `[s]` pattern stops grep from matching its own process. Flag: `CYBR401{process_0aa39afb}`.

### 13. Environ Leak

The same process holds `APP_ENV_TOKEN` in its environment. `/proc/<pid>/environ` separates variables with NUL bytes, so convert them to lines first. Command, using the PID from step 12 (216 in this session): `tr '\0' '\n' < /proc/216/environ | grep CYBR401`. The file is readable because the process runs as `analyst`. Flag: `CYBR401{environ_09bdea3b}`.

## Review notes

### Cheat sheet

| Technique | Command |
| --- | --- |
| Relative path from a directory | `cd /etc`, then `cat ../usr/share/doc/lab/welcome.txt` |
| Where a command resolves | `type -a NAME`, and `echo $PATH` |
| Search inside a man page | `MANPAGER=cat man NAME`, then grep the output for the text |
| Follow a symlink | `readlink -f LINK` |
| Show hidden files | `ls -la` |
| Exact permission bits | `stat -c '%a %n' FILE`, and `chmod 0400 FILE` |
| Find setuid binaries | `find / -xdev -perm -4000 -type f 2>/dev/null` |
| Discard stderr | `COMMAND 2>/dev/null` |
| Extract a colon-separated field | `awk -F: '$1=="NAME"{print $5}' /etc/passwd` |
| Recursive search | `grep -rIl TEXT /var/log` |
| Process arguments | `ps -eo pid,user,args` |
| Process environment | `tr '\0' '\n' < /proc/PID/environ` |

### Open questions and caveats

- Flags 2 and 8 both live in `/opt/app/bin`. Assigned by label: `assetid` gives `path_a8807251` (challenge 2), and `hostinfo` gives `suid_5286133f` (challenge 8). Confirm both on the board.
- `permcheck` is also setuid and sits outside the standard set. Its output is the challenge 7 flag, not a SUID flag.
- The search for the `CYBR401` prefix was a shortcut. I ran it from `/`, then ran each technique's command to read the flag. Practice each technique without the prefix search before the final.
- The `statusd.py` source comments explain challenges 12 and 13. The commands above reproduce what they describe.
- Process IDs such as 216 change after a restart. Run `ps` again to get the current one.
- No flag was submitted. The lab panel was not visible in this session, so you will need to enter the 13 flags yourself.
