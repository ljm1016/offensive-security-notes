#webapplications

When the web box runs a CMS, the fast path is almost always: **identify the CMS → get the exact version → `searchsploit`/known-CVE, or default-cred the admin panel → RCE**. Don't assume WordPress — identify it first. (WordPress specifics: [[WordPress]] / [[wpscan]].)

## 1. Identify the CMS
```bash
whatweb http://<ip>/            # names the CMS + version if it can
curl -s http://<ip>/ | grep -i generator        # <meta name="generator" content="Joomla! 3.9">
curl -s -I http://<ip>/                           # headers: X-Powered-By, Set-Cookie names
```
Tell-tale paths / cookies per CMS:

| CMS | Fingerprints | Admin panel | Version file |
|---|---|---|---|
| **WordPress** | `/wp-login.php`, `/wp-content/`, `wp-json` | `/wp-admin/` | `/readme.html` |
| **Joomla** | `/administrator/`, `Joomla` generator, `/media/jui/` | `/administrator/` | `/administrator/manifests/files/joomla.xml`, `/language/en-GB/en-GB.xml` |
| **Drupal** | `X-Generator: Drupal`, `/sites/default/`, `Drupal.settings` | `/user/login` | `/CHANGELOG.txt`, `/core/CHANGELOG.txt` |
| **Magento** | `/skin/frontend/`, `Mage.Cookies` | `/admin` | — |
| **Ghost** | `X-Powered-By`, `/ghost/` | `/ghost/` | — |
| **Custom / none** | nothing matches | hunt for `/admin`, `/login` | — treat as a generic app |

## 2. Get the exact version, then look up exploits
```bash
curl -s http://<ip>/CHANGELOG.txt | head        # Drupal
curl -s http://<ip>/administrator/manifests/files/joomla.xml   # Joomla version
searchsploit joomla 3.9
searchsploit drupal 7            # Drupalgeddon2 (CVE-2018-7600) is unauth RCE
```
The version string → Exploit-DB is ROE-permitted and often the whole box.

## 3. CMS scanners
```bash
# Joomla
joomscan --url http://<ip>/
# Drupal
droopescan scan drupal -u http://<ip>/
# WordPress  -> see [[wpscan]]
wpscan --url http://<ip>/ --enumerate vp,u
# generic, if unsure
nuclei -u http://<ip>/           # tech-detect + known CVE templates  -> [[Nuclei]]
```

## 4. Admin panel → RCE
- **Default / weak creds** first: `admin:admin`, `admin:password`, CMS-specific defaults → [[Web Login Brute Force]].
- Once in the admin panel, most CMSs give code execution by design:
  - **WordPress** → edit a theme/plugin PHP file, or upload a malicious plugin → [[Web Shells]].
  - **Joomla** → Templates → edit `index.php` of the active template → paste a PHP webshell.
  - **Drupal** → enable the PHP Filter module (≤7) or use a known RCE module.
- No panel access? Fall back to generic web vulns on the CMS's parameters: [[SQL Injection]], [[Local File Inclusion]], [[File Upload Vulnerabilities]], [[Server Side Template Injection]].

## Quick checklist
- [ ] `whatweb` + generator meta + cookies → which CMS
- [ ] exact version (version file) → `searchsploit` / CVE
- [ ] run the CMS scanner (joomscan / droopescan / wpscan / nuclei)
- [ ] find admin panel → default creds → built-in code exec → webshell
- [ ] else: generic web vulns on its parameters

---
Related: [[1. Where to even start]] · [[WordPress]] · [[wpscan]] · [[Nuclei]] · [[Web Shells]] · [[Web Login Brute Force]] · [[Initial Runlist]]
