# Penetration Test Report: Multi-Subnet Internal Infrastructure

**Date:** November 23, 2026  
**Targets:** `10.0.2.3` (pivot host) and `10.0.2.4` / `DC-1` (`10.0.2.0/24` internal subnet)  
**Author:** imsecure ([GitHub](https://github.com/imad457))  
**Methodology:** Black-box penetration testing covering SMB enumeration, web exploitation, local privilege escalation, network pivoting, persistence, and post-exploitation review

## Executive Summary

This report documents a multi-host penetration test starting from a Kali Linux testing host (`192.168.56.1`) against an initial pivot host (`192.168.56.11` / `10.0.2.3`) and an internal host (`10.0.2.4`, `DC-1`) on the `10.0.2.0/24` subnet. Attack paths spanned unauthenticated SMB share enumeration, WordPress `mail-masta` Local File Inclusion chained with local SMTP mailbox injection for remote code execution (`helios`), `PATH` hijacking via SUID `/opt/statuscheck` for root access, Ligolo-ng tunneling into `10.0.2.0/24`, Drupalgeddon 2 exploitation on `DC-1` (`www-data`), cron persistence, database credential inspection, and SUID `find` privilege escalation to `root`.

## Key Findings & Severity (CVSS v3.1)

1. **Unsecured SMB Share & Information Disclosure** (*Medium — CVSS 3.1: 6.5*)  
   Guest/unauthenticated Samba access (`ports 139/445`) exposed user hints (`helios`, `Zeus`) and internal web path details (`/h31105/`).
2. **WordPress Mail Masta Local File Inclusion (LFI)** (*High — CVSS 3.1: 8.6*)  
   Vulnerable `mail-masta` plugin endpoint (`count_of_send.php?pl=`) allowed reading arbitrary files on the filesystem.
3. **SMTP Mailbox Injection & Remote Code Execution** (*Critical — CVSS 3.1: 9.0*)  
   Injecting a PHP payload via Postfix SMTP (`port 25`) into `/var/mail/helios` and including it via LFI achieved command execution and a reverse shell as `helios`.
4. **Insecure SUID Binary Privilege Escalation (`/opt/statuscheck`)** (*Critical — CVSS 3.1: 9.3*)  
   Executing `curl` without an absolute path in a SUID-root binary enabled `PATH` hijacking (`/tmp/curl`) to escalate to `root`.
5. **Internal Subnet Exposure & Network Pivoting (`10.0.2.0/24`)** (*High — CVSS 3.1: 8.1*)  
   Dual-homed access on `10.0.2.3` allowed routing traffic into `10.0.2.0/24` via Ligolo-ng (`TUN` interface and listener forwarding) to reach `10.0.2.4` (`DC-1`).
6. **Drupal 7 Remote Code Execution & Persistence on DC-1 (`10.0.2.4`)** (*Critical — CVSS 3.1: 9.8*)  
   Exploiting Drupal 7 (`drupal_drupalgeddon2`) on port 80 yielded `www-data` access, followed by `/tmp/rev.sh` and cron persistence (`/tmp/mycron`) and PTY shell stabilization.
7. **SUID `find` Binary Privilege Escalation on DC-1 (`10.0.2.4`)** (*Critical — CVSS 3.1: 9.3*)  
   Abusing SUID `find` (`-exec /bin/sh`) escalated privileges from `www-data` to `root` on `DC-1`.
8. **Sensitive Database Configuration Exposure (`sites/default/settings.php`)** (*High — CVSS 3.1: 7.5*)  
   Readable Drupal configuration exposed database credentials (`drupaldb` / `dbuser`) and allowed querying MySQL `users` table password hashes (`admin`, `Fred`).

## Tools & Operational Notes

Here are the main tools and operational fixes covered in the report:

- **Reconnaissance & Web:** Nmap, SMB enumeration utilities, WPScan, cURL, Telnet
- **Pivoting & Exploitation:** Ligolo-ng (`proxy` & `agent`), Metasploit Framework (`drupal_drupalgeddon2`), Netcat, Python HTTP server
- **Stability & Limits:** Raised open file descriptors with `ulimit -n 65535` during Ligolo-ng tunneling and replaced unstable initial Metasploit shell sessions with cron-backed Bash reverse shells and PTY upgrades[cite: 22, 47, 48]

## Key Remediations

Here are the main defensive recommendations from the report:

- **SMB & Credentials:** Disable guest/unauthenticated SMB access, restrict ports `139/445`, remove sensitive notes/hints, enforce strong passwords, and rotate exposed database and CMS credentials[cite: 48]
- **Web & Mail Hardening:** Update or remove vulnerable WordPress plugins (`mail-masta`) and patch Drupal 7 (`SA-CORE-2018-002`), sanitize file inclusion inputs, restrict `/var/mail/` and `sites/default/settings.php` (`chmod 440` owned by `root:www-data`), and audit `/tmp` and user crontabs[cite: 48, 49]
- **SUID & Network Segmentation:** Remove unnecessary SUID bits, use full binary paths and sanitize `PATH` in custom binaries like `/opt/statuscheck`, and enforce firewall segmentation and egress filtering across `10.0.2.0/24`

## Repository Contents

- `2-Host-Pivot-Report.pdf.pdf` — Full penetration test report, findings, PoC steps, post-exploitation notes, and remediation guidance[cite: 17, 18, 47, 48].

## Disclaimer

For authorized security testing, lab environments, and defensive educational purposes only. Do not use against systems without explicit permission.
