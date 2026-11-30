# TryHackMe - Lookback (Active Directory)

A penetration test against a rushed Active Directory and Microsoft 
Exchange deployment. The scenario: a company called "Lookback" 
rushed its AD integration ahead of a deadline, leaving two separate, 
independent vulnerabilities exposed. This report documents both, 
from discovery through to proof of impact.

## Summary

| # | Vulnerability | Impact |
|---|---|---|
| 1 | ProxyShell (CVE-2021-34473) — unpatched Exchange Server | Remote Code Execution as NT AUTHORITY\SYSTEM |
| 2 | Weak default credentials + Command Injection on a leftover `/test` debug endpoint | Arbitrary file read, command execution as thm\admin |

Three flags were recovered across both vulnerabilities:
- **Service user flag:** `THM{Security_Through_Obscurity_Is_Not_A_Defense}`
- **User flag:** `THM{Stop_Reading_Start_Doing}`
- **Root flag:** `THM{Looking_Back_Is_Not_Always_Bad}`

## Tools used
- nmap
- gobuster
- curl
- Metasploit
- PowerShell

## Reconnaissance

### 1. Initial Nmap Scan
Initial nmap scan of the target shows three open ports: 80 (HTTP, 
IIS 10.0), 443 (HTTPS) and 3389 (RDP). Confirms the target is a 
Windows machine.

![nmap scan](screenshots/01-nmap-scan.png)

### 2. Website - 403 Forbidden
The web server (Microsoft IIS 10.0) on port 80/443 returns a 403 
Forbidden on the root page, confirmed via both browser and curl. 
Prompted a directory search for hidden content.

![403 forbidden](screenshots/02-website-403-forbidden.png)

### 3. OWA Login Page Discovered
Gobuster scan on port 443 revealed `/owa`, an Outlook Web Access 
login page, confirming Exchange is running and tied to Active 
Directory.

![owa login](screenshots/03-owa-login-page.png)

### 4. SSL Certificate Reveals Domain Name
SSL certificate on the OWA site reveals the internal domain name 
thm.local and server hostname WIN-12OUO7A66M7.

![ssl certificate domain](screenshots/04-ssl-cert-domain-thm-local.png)

## Vulnerability 1: ProxyShell (CVE-2021-34473)

### 5. Exploit Successful - Meterpreter Session Opened
Supplied administrator@thm.local as the target email for the 
ProxyShell exploit via Metasploit's exchange_proxyshell_rce module. 
It successfully assigned the 'Mailbox Import Export' role, planted 
a webshell via a crafted draft email attachment, and triggered the 
payload — resulting in a Meterpreter session on the target.

![proxyshell exploit success](screenshots/05-proxyshell-exploit-success-meterpreter-session.png)

### 6. SYSTEM-Level Access Confirmed
Confirmed access level using getuid — returned NT AUTHORITY\SYSTEM, 
the highest privilege level on Windows, granted in a single step 
with no separate escalation needed.

![system access confirmed](screenshots/06-system-level-access-confirmed.png)

### 7. Root Flag Recovered
Searched the C: drive for flag files. Found flag.txt in 
C:\Users\Administrator\Documents, containing 
THM{Looking_Back_Is_Not_Always_Bad}.

![root flag found](screenshots/07-root-flag-found.png)

### 8. User Flag Found in dev's Desktop Folder
Found user.txt on the dev service account's Desktop, containing 
THM{Stop_Reading_Start_Doing}.

![user flag found](screenshots/08-user-flag-found.png)

### 9. TODO File Reveals Root Cause and Valid Usernames
Found TODO.txt on dev's Desktop, written by an admin. It confirms 
the MS Exchange security update was never installed — the root 
cause of the ProxyShell vulnerability — and that a leftover "log 
analyzer" tool and LAPS were both still pending. It also reveals 
three real usernames: joe@thm.local, carol@thm.local, and 
dev-infrastracture-team@thm.local.

![todo file findings](screenshots/09-todo-file-misconfigurations-and-users.png)

## Vulnerability 2: Weak Credentials + Command Injection on /test

### 10. Basic Authentication Prompt on /test Endpoint
Gobuster had flagged `/test` early on as a page protected by basic 
authentication, but it wasn't investigated until later. Returning 
to it and trying the weak default credentials admin:admin prompted 
this login dialog.

![test page auth prompt](screenshots/10-test-page-weak-credentials.png)

### 11. Weak Credentials Granted Access
Logging in with admin:admin succeeded, revealing the service user 
flag (THM{Security_Through_Obscurity_Is_Not_A_Defense}) and the 
same "Log Analyzer" tool mentioned in TODO.txt as "to be removed" — 
a Path input and Run button that take user input and execute it.

![test page after login](screenshots/11-test-page-after-login.png)

### 12. Command Injection Confirmed
The Log Analyzer tool passes user input directly into a PowerShell 
Get-Content() call with no sanitization. Submitting 
`test'); whoami; ('` closed the quote early and executed an 
injected `whoami` command, confirming the web process runs as 
thm\admin — a full OS command injection vulnerability.

![command injection confirmed](screenshots/12-command-injection-confirmed.png)

### 13. Command Injection - Arbitrary File Read Demonstrated
To demonstrate real impact, the same technique was used to read 
C:\Users\dev\Desktop\user.txt directly through the Log Analyzer, 
returning THM{Stop_Reading_Start_Doing}. Confirms the vulnerability 
allows arbitrary file read as thm\admin.

![command injection reads user flag](screenshots/13-command-injection-reads-user-flag.png)

## Remediation Recommendations
- Apply all pending Microsoft Exchange security updates to close 
  the ProxyShell vulnerability.
- Remove debug/test endpoints like `/test` before production 
  deployment — a "temporary" interface is a common source of 
  real-world breaches.
- Never use default or weak credentials (admin:admin), even on 
  internal-only tools.
- Sanitize or avoid passing user input into shell commands; use 
  parameterized calls instead of string concatenation.
- Implement LAPS to prevent shared/weak local admin credentials 
  across machines.

## Conclusion
This assessment identified two independent, high-impact 
vulnerabilities stemming from a rushed deployment: an unpatched 
Exchange server (ProxyShell) and a forgotten debug interface with 
weak credentials and command injection. Both led to full compromise 
of the target, demonstrating how deadline pressure and leftover 
development tools can undermine an otherwise standard Active 
Directory setup.

## Screenshots
See `/screenshots` folder.
