# Lab 10 — Windows & Active Directory

CYBR401 Final Exam Study Writeup · All 7 Challenges Solved

**Contents**

1. [Who Are You — Domain User Enumeration](#c1)
2. [Your Groups, Your Privileges — Local Admin Group](#c2)
3. [The Domain, from a Standard User — Domain Admins](#c3)
4. [Services, the Registry and the SAM — TermService Registry](#c4)
5. [Service Principal Names and Kerberos — SPN Enumeration](#c5)
6. [Listening Ports and Processes — NETLOGON Share](#c6)
7. [The One Change — ADSI/LDAP Group Attributes](#c7)

## Challenge 1: Who Are You 10 pts

### Objective

Query the domain controller for your own account details and find the flag hidden in the account properties.

### Hint

"Ask the domain, not the local machine, what it holds about your own account. Read every line that comes back."

### Solution

The key distinction is `/domain` — without it, `net user` queries the local SAM database. With it, the request is forwarded to a domain controller. The flag is embedded in the **Comment** field of the domain user object.

```
PS C:\Users\student> net user student /domain
```

This produces output including:

```
User name               student
Full Name
Comment                 CYBR401{aut6xnm3kfghy}
User's comment
Country/region code     000 (System Default)
Account active          Yes
Account expires         Never
Password last set       11/5/2026 10:54:05 AM
Password expires        Never
...
Global Group memberships     *Domain Users       *Workstation Admins
```

Flag: CYBR401{aut6xnm3kfghy}

**Key Concept:** `net user <username> /domain` queries Active Directory for a user's properties. This is one of the first commands in domain enumeration — it reveals group memberships, password policy, logon scripts, and description fields that administrators sometimes use to store sensitive notes.

## Challenge 2: Your Groups, Your Privileges, This Machine 10 pts

### Objective

List the most powerful local group on WS01 and find the flag in its description.

### Hint

"List the most powerful local group on WS01. The group itself carries a note, not only its members."

### Solution

The most powerful local group on any Windows machine is `Administrators`. Using `net localgroup` (no `/domain`) queries the local Security Account Manager. The flag is in the group's **Comment** field.

```
PS C:\Users\student> net localgroup Administrators
```

Output:

```
Alias name     Administrators
Comment        Local admins. Build ticket CYBR401{0ouj1vebmkarl}

Members
-------------------------------------------------------------------------------
Administrator
LAB\Domain Admins
The command completed successfully.
```

Flag: CYBR401{0ouj1vebmkarl}

**Key Concept:** `net localgroup` vs `net group /domain` — local groups live in the machine's SAM; domain groups live in AD. Notice that `LAB\Domain Admins` is a member of the local Administrators group. This is how domain administrators get local admin rights on domain-joined machines — it's the default nesting that Group Policy creates when a machine joins the domain. Attackers check this to understand privilege escalation paths.

## Challenge 3: The Domain, from a Standard User 10 pts

### Objective

As a standard domain user, read the Domain Admins group and find the flag in its description.

### Hint

"A standard user may still read the group that runs the whole domain. Ask the domain for it and read its description."

### Solution

By default, any authenticated domain user can read the properties of domain groups, including Domain Admins. This is not a misconfiguration — it's how Active Directory works by default. The flag is in the **Comment** (description) field.

```
PS C:\Users\student> net group "Domain Admins" /domain
```

Output:

```
The request will be processed at a domain controller for domain lab.local.

Group name     Domain Admins
Comment        CYBR401{28qgcb9wk5egv}

Members
-------------------------------------------------------------------------------
Administrator            labadmin
The command completed successfully.
```

Flag: CYBR401{28qgcb9wk5egv}

**Key Concept:** Authenticated users in AD have broad read access by default. Any domain user can enumerate groups, users, OUs, GPOs, and more. This is the foundation of tools like BloodHound — they rely on these default read permissions to map attack paths. The Domain Admins group is the highest-privilege group in the domain (members have full control over all domain-joined machines and the directory itself). Knowing its members is step one in targeting privileged accounts.

## Challenge 4: Services, the Registry and the SAM on WS01 10 pts

### Objective

Find where the registry stores the Remote Desktop service's settings and read a hidden value.

### Hint

"Remote Desktop is a service. Find where the registry keeps that service's settings and read every value, not only the one you expect."

### Solution

Windows services are configured under `HKLM\SYSTEM\CurrentControlSet\Services\`. The Remote Desktop service is called **TermService** (Terminal Services). The flag is stored as a custom registry value named `LabNote` that you'd only find by reading *all* values, not just the standard ones.

```
PS C:\Users\student> reg query HKLM\SYSTEM\CurrentControlSet\Services\TermService
```

Output (key values):

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\TermService
    DependOnService    REG_MULTI_SZ    RPCSS
    Description        REG_SZ    @%SystemRoot%\System32\termsrv.dll,-267
    DisplayName        REG_SZ    @%SystemRoot%\System32\termsrv.dll,-268
    ErrorControl       REG_DWORD    0x1
    ImagePath          REG_EXPAND_SZ    %SystemRoot%\System32\svchost.exe -k NetworkService
    ObjectName         REG_SZ    NT Authority\NetworkService
    Start              REG_DWORD    0x3
    Type               REG_DWORD    0x20
    LabNote            REG_SZ    CYBR401{ufi0yvkj20pfk}
```

Flag: CYBR401{ufi0yvkj20pfk}

**Key Concept:** Every Windows service has its configuration stored in the registry under `HKLM\SYSTEM\CurrentControlSet\Services\<ServiceName>`. Key values include `Start` (boot type: 2=Automatic, 3=Manual, 4=Disabled), `ObjectName` (the account the service runs as), and `ImagePath` (the executable). Attackers check these to find services running as privileged accounts or with writable paths (for privilege escalation via service binary hijacking). The lesson here: always read *all* values — custom or unexpected entries can hide configuration data, credentials, or flags.

## Challenge 5: Service Principal Names and Kerberos Tickets 15 pts

### Objective

Find the domain account behind the SQL service by its Service Principal Name, then look up that account's properties.

### Hint

"A service runs under a domain account and advertises itself with a service principal name. Find the account behind the SQL service, then look it up the way you did in challenge 1."

### Solution

This is a multi-step process. First, use `setspn` to discover SPNs for SQL Server. Then determine the account's sAMAccountName (since the CN and logon name can differ) and query it.

### Step 1 — Find the SPN

```
PS C:\Users\student> setspn -Q MSSQLSvc/*
```

Output:

```
Checking domain DC=lab,DC=local
CN=SQL Service,OU=Service,DC=lab,DC=local
        MSSQLSvc/sql01.lab.local:1433

Existing SPN found!
```

The SPN is registered to the object `CN=SQL Service,OU=Service,DC=lab,DC=local`. But the CN (Common Name) is not the same as the sAMAccountName (the logon name that `net user` expects).

### Step 2 — Get the sAMAccountName via ADSI

```
PS C:\Users\student> ([ADSI]"LDAP://CN=SQL Service,OU=Service,DC=lab,DC=local").sAMAccountName
svc_sql
```

### Step 3 — Query the account

```
PS C:\Users\student> net user svc_sql /domain
```

Output:

```
User name               svc_sql
Full Name
Comment                 CYBR401{x1cq4vmh5qd6k}
...
Global Group memberships     *Domain Users
```

Flag: CYBR401{x1cq4vmh5qd6k}

**Key Concept:** Service Principal Names (SPNs) are how Kerberos identifies services. When a client needs to authenticate to a service (like SQL Server), it asks the KDC for a ticket for that SPN. The KDC encrypts the ticket with the service account's password hash.\
\
This is the basis of **Kerberoasting**: any authenticated user can request a service ticket for any SPN, then crack the ticket offline to recover the service account's password. The `setspn -Q` command is the first step — finding which accounts have SPNs registered. Service accounts with SPNs that run under domain user accounts (not machine accounts) are prime Kerberoasting targets. Note also the distinction between CN (display name in AD) and sAMAccountName (logon name) — they're often different for service accounts.

## Challenge 6: Listening Ports and the Processes Behind Them 10 pts

### Objective

Browse the domain controller's logon script share and read what someone left behind.

### Hint

"Port 445 is open on both machines. The domain controller shares the folder that hands out logon scripts. Browse it and read what someone left behind."

### Solution

Port 445 is SMB (Server Message Block). The domain controller's NETLOGON share (`\\DC01\NETLOGON`) is a standard share used for logon scripts and is readable by all authenticated domain users. Someone left an `onboarding.txt` file there.

### Step 1 — List the share

```
PS C:\Users\student> dir \\DC01\NETLOGON

    Directory: \\DC01\NETLOGON

Mode         LastWriteTime     Length Name
----         -------------     ------ ----
-a----  11/11/2026  10:07 PM     183  onboarding.txt
```

### Step 2 — Read the file

```
PS C:\Users\student> type \\DC01\NETLOGON\onboarding.txt

New starter checklist (IT, lab.local)

1. Map the shared drive from \\DC01\SYSVOL
2. Change your password at first sign-in
3. Ticket reference for this build: CYBR401{njw0lzn0oxtqp}
```

Flag: CYBR401{njw0lzn0oxtqp}

**Key Concept:** Every domain controller automatically shares two folders: `SYSVOL` (Group Policy objects, scripts, and domain-wide files) and `NETLOGON` (logon scripts that run when users sign in). Both are readable by all authenticated users. This is by design, but it's a goldmine for attackers — administrators sometimes leave scripts with hardcoded credentials, internal documentation, or other sensitive information in these shares. Always enumerate `\\DC\SYSVOL` and `\\DC\NETLOGON` during a pentest. The SYSVOL share has historically been vulnerable to **GPP password** attacks (MS14-025), where Group Policy Preferences stored encrypted passwords that could be trivially decrypted.

## Challenge 7: The One Change That Would Make You an Administrator 15 pts

### Objective

Query the Domain Admins group object via PowerShell/LDAP and find the flag in an attribute that `net group` doesn't show.

### Hint

"Challenge 3 named the group. The directory holds more about it than the net commands show. Query the group object from PowerShell and read its other attributes."

### Solution

The `net group` command only shows the CN, Comment (description), and members. But AD objects have many more attributes. Using ADSI (Active Directory Service Interfaces) via PowerShell lets you read all of them. The flag is in the `info` attribute (also known as the "Notes" field in the AD Users and Computers GUI).

```
PS C:\Users\student> ([ADSI]"LDAP://CN=Domain Admins,CN=Users,DC=lab,DC=local") | Format-List *
```

Key output fields:

```
objectClass            : {top, group}
cn                     : {Domain Admins}
description            : {CYBR401{28qgcb9wk5egv}}    # Challenge 3's flag
member                 : {CN=Lab Admin,OU=Staff,...
                          CN=Administrator,CN=Users,...}
info                   : {CYBR401{t6gm25cf3tmv3}}     # Challenge 7's flag
sAMAccountName         : {Domain Admins}
adminCount             : {1}
isCriticalSystemObject : {True}
memberOf               : {CN=Denied RODC Password Replication Group,...
                          CN=Administrators,CN=Builtin,...}
```

Flag: CYBR401{t6gm25cf3tmv3}

**Key Concept:** The `net` commands are convenient but limited — they only show a subset of AD attributes. PowerShell with ADSI or the ActiveDirectory module exposes the full LDAP schema. The `info` attribute (the "Notes" tab in ADUC) is frequently overlooked during audits but can contain sensitive data. The `adminCount` attribute being set to 1 means this group is protected by **AdminSDHolder** — its ACL is periodically reset to match the AdminSDHolder template, which is a defensive mechanism but also an indicator for attackers that this is a high-value target. The `memberOf` shows Domain Admins is itself nested into the local `Administrators` (Builtin) group and the Denied RODC Password Replication Group.

---

## Command Reference Summary

| Command | What It Does |
| --- | --- |
| `net user <name> /domain` | Query a domain user's properties from AD |
| `net localgroup <group>` | List a local group's members and description |
| `net group <group> /domain` | List a domain group's members and description |
| `reg query HKLM\...\Services\<svc>` | Read all registry values for a Windows service |
| `setspn -Q <SPN pattern>` | Search the domain for Service Principal Names |
| `[ADSI]"LDAP://<DN>"` | Bind to an AD object via LDAP to read all attributes |
| `dir \\DC\NETLOGON` | Browse the domain's logon script share |
| `type \\DC\NETLOGON\<file>` | Read a file from a remote SMB share |