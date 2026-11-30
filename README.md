# TryHackMe - Lookback (Active Directory)

Beginner Active Directory security lab (TryHackMe) — finding 
misconfigurations in a rushed AD deployment.

## Scenario
A company called "Lookback" rushed its Active Directory deployment 
ahead of a deadline. The goal is to find and document the 
misconfigurations left behind, as a pentester or SOC analyst would.

## Tools used
- nmap
- gobuster
- curl
- Metasploit
- Active Directory Users and Computers / PowerShell

## Findings

### 1. Initial Nmap Scan
Initial nmap scan of the target shows three open ports: 80 (HTTP, 
IIS 10.0), 443 (HTTPS) and 3389 (RDP). Confirms the target is a 
Windows machine.

![nmap scan](screenshots/01-nmap-scan.png)

### 2. Website - 403 Forbidden
The web server (Microsoft IIS 10.0) on port 80/443 returns a 403 
Forbidden on the root page, confirmed via both browser and curl. 
Suggests the main page is restricted or missing, prompting a 
directory search for hidden content.

![403 forbidden](screenshots/02-website-403-forbidden.png)

### 3. OWA Login Page Discovered
Gobuster scan on port 443 revealed `/owa`, an Outlook Web Access 
login page. This confirms Exchange is running and tied to Active 
Directory — a strong target for credential-based attacks.

![owa login](screenshots/03-owa-login-page.png)

### 4. SSL Certificate Reveals Domain Name
SSL certificate on the OWA site reveals the internal domain name 
thm.local and server hostname WIN-12OUO7A66M7, confirming the 
Active Directory domain to target.

![ssl certificate domain](screenshots/04-ssl-cert-domain-thm-local.png)

### 5. ProxyShell Exploit Successful - Meterpreter Session Opened
Supplied administrator@thm.local as the target email for the 
ProxyShell exploit (CVE-2021-34473). The module successfully 
assigned the 'Mailbox Import Export' role, planted a webshell via 
a crafted draft email attachment, and triggered the payload — 
resulting in a Meterpreter session on the target.

![proxyshell exploit success](screenshots/05-proxyshell-exploit-success-meterpreter-session.png)

### 6. SYSTEM-Level Access Confirmed
Confirmed access level using getuid — returned NT AUTHORITY\SYSTEM, 
the highest privilege level on Windows. The ProxyShell exploit 
granted full system access in a single step, without needing to 
separately escalate privileges afterward.

![system access confirmed](screenshots/06-system-level-access-confirmed.png)

### 7. Flag Discovered in Administrator's Documents
Searched the entire C: drive for flag files using PowerShell's 
Get-ChildItem. Found flag.txt in C:\Users\Administrator\Documents, 
containing THM{Looking_Back_Is_Not_Always_Bad} — a reference to the 
room's hint about reconsidering earlier steps.

![root flag found](screenshots/07-root-flag-found.png)

### 8. User Flag Found in dev's Desktop Folder
Found user.txt on the dev service account's Desktop, containing 
THM{Stop_Reading_Start_Doing}.

![user flag found](screenshots/08-user-flag-found.png)

### 9. TODO File Reveals Misconfigurations and Valid Usernames
Found TODO.txt on the dev service account's Desktop, written by an 
admin. It confirms several pending security tasks: the MS Exchange 
security update was never installed (explaining the ProxyShell 
vulnerability), a log analyzer was left installed, and LAPS (Local 
Administrator Password Solution) was never set up. It also reveals 
three real usernames: joe@thm.local, carol@thm.local, and 
dev-infrastracture-team@thm.local.

![todo file findings](screenshots/09-todo-file-misconfigurations-and-users.png)

### 10. Weak Default Credentials on /test Endpoint
Gobuster had flagged `/test` earlier as a page protected by basic 
authentication. Returning to it and trying the weak default 
credentials admin:admin granted access. The page contained the 
service user flag, the user flag, and an admin note about missing 
Exchange security updates — matching the issue already confirmed 
through the TODO.txt file and the ProxyShell exploit.

![test page weak credentials](screenshots/10-test-page-weak-credentials.png)

### 11. Weak Credentials Granted Access - Service User Flag and Log Analyzer Found
Logging in with admin:admin succeeded, revealing the service user 
flag (THM{Security_Through_Obscurity_Is_Not_A_Defense}) and a "Log 
Analyzer" tool with a Path input and Run button — the same leftover 
tool mentioned in TODO.txt as "to be removed." A free-text Path 
field that gets executed is a strong candidate for OS command 
injection.

![test page weak credentials](screenshots/11-test-page-after-login.png)

### 12. Command Injection in Log Analyzer Path Field
The Log Analyzer tool on /test passes user input directly into a 
PowerShell Get-Content() call without sanitization. By submitting 
`test'); whoami; ('` in the Path field, the single quote was closed 
early, allowing an injected `whoami` command to execute. The output 
confirmed the web process runs as thm\admin, demonstrating a full 
OS command injection vulnerability.

![command injection confirmed](screenshots/12-command-injection-confirmed.png)

### 13. Command Injection Confirmed - Reads Arbitrary Files
To demonstrate real impact, the same injection technique was used 
to read C:\Users\dev\Desktop\user.txt directly through the Log 
Analyzer tool, successfully returning THM{Stop_Reading_Start_Doing}. 
This confirms the command injection vulnerability allows arbitrary 
file read as the thm\admin account.

![command injection reads user flag](screenshots/13-command-injection-reads-user-flag.png)
## Screenshots
See `/screenshots` folder.
