# Critical Vulnerability Watch

Generated: 2026-12-05 13:36 UTC
Records included: 19

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-138256 — HIGH (CVSS: 8.3)

- Published: 2026-11-28T14:17:51.017
- Description: Apprise before 1.12.0 contains an improper certificate validation vulnerability in NotifyEmail.send that ignores verify_certificate for SMTPS and STARTTLS connections. Network-positioned attackers can present self-signed or mismatched certificates to intercept SMTP AUTH credentials and notification contents, or modify and suppress notifications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138256

### CVE-2026-138293 — HIGH (CVSS: 8.3)

- Published: 2026-11-28T17:16:44.050
- Description: emailjs 3.2.0 before 5.0.4 contains an address parsing vulnerability in addressparser that allows attackers to inject hidden recipients by abusing nested comments, semicolons, or backslash escapes. Attackers can craft recipient strings that pass conformant-parser allow lists but make emailjs send RCPT TO commands to attacker-chosen addresses, disclosing message content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138293

### CVE-2026-138294 — HIGH (CVSS: 8.7)

- Published: 2026-11-28T17:16:44.200
- Description: GPAC before 26.07.0 contains a path traversal vulnerability in the httpout filter that allows unauthenticated remote attackers to read files outside the rdirs root by sending unnormalized request paths. Attackers can send GET or HEAD requests containing ../ or %2e%2e%2f sequences to read configuration files, TLS private keys, or credentials readable by the gpac process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138294

### CVE-2026-138082 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-28T21:17:06.570
- Description: A vulnerability has been found in Tenda AC10U 15.03.06.48_multi_TDE01. This vulnerability affects the function ate_ifconfig_set of the file /bin/httpd of the component ATE Service. Such manipulation leads to os command injection. The attack can be executed remotely. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138082

### CVE-2026-138090 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-28T23:16:57.713
- Description: A vulnerability was determined in Tenda AC10U 15.03.06.48. Affected by this issue is the function ate_ifconfig_set of the file /bin/httpd of the component ATE Service. Executing a manipulation can lead to os command injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138090

### CVE-2026-138091 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-28T23:16:57.900
- Description: A vulnerability was identified in Tenda AC10U 15.03.06.48. This affects the function TendaTelnet of the file /goform/telnet of the component Web UI. The manipulation leads to missing authentication. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138091

### CVE-2026-138099 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T01:16:58.043
- Description: A vulnerability was identified in Tenda AC10U 1.18.6. Affected by this vulnerability is the function readUsb of the component ATE Service. Such manipulation leads to out-of-bounds write. The attack can be executed remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138099

### CVE-2026-138102 — HIGH (CVSS: 8.6)

- Published: 2026-11-29T02:18:08.273
- Description: A security vulnerability has been detected in D-Link DIR-620S 4.0.2. This vulnerability affects unknown code of the file /usr/sbin/anweb of the component Diagnostic Handler. The manipulation of the argument I leads to os command injection. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138102

### CVE-2026-138165 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T05:18:07.430
- Description: A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the component Upload Handler. Executing a manipulation of the argument filename can lead to os command injection. The attack may be performed from remote. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138165

### CVE-2026-138341 — HIGH (CVSS: 7.0)

- Published: 2026-11-29T05:18:12.593
- Description: In KDE Smb4K before 4.0.7, the mount helper allows mounting shares with an SMB protocol version before 2.1 (e.g., version 1). NOTE: this issue exists because of an incomplete fix for CVE-2025-66003.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138341

### CVE-2026-138199 — HIGH (CVSS: 8.6)

- Published: 2026-11-29T06:17:52.367
- Description: A vulnerability was found in D-Link DIR-629 1.03.B01 CN. This affects the function dhcps4start of the file /etc/services/DHCPS/dhcpserver.php of the component DHCP Server. The manipulation of the argument domain results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138199

### CVE-2026-138345 — HIGH (CVSS: 7.1)

- Published: 2026-11-29T06:17:52.567
- Description: Y Soft SAFEQ Cloud PC Client for Windows before 2026.09.03.4, when installed or reinstalled with the /USESERVICEACCOUNT or /RESETCONFIG option, assigns overly permissive permissions to its local data folder under C:\ProgramData, granting all local users read and write access. On multi-user systems such as Remote Desktop Session Host servers or shared workstations, a local low-privileged user can read or modify data stored by the PC Client for other users, including print jobs, client configuration, and downloaded update files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138345

### CVE-2026-138201 — HIGH (CVSS: 8.6)

- Published: 2026-11-29T07:17:59.133
- Description: A vulnerability was identified in D-Link DIR-629 1.03.B01_CN. Affected is an unknown function of the file /etc/services/DEVICE.TIME.php of the component NTP Time Service. Such manipulation of the argument server leads to os command injection. It is possible to launch the attack remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138201

### CVE-2026-138346 — HIGH (CVSS: 8.7)

- Published: 2026-11-29T07:18:00.653
- Description: In Y Soft SAFEQ Cloud PC Client for Windows and macOS before 2026.09.03.4, under specific conditions, an attacker who already has access to a workstation running the PC Client, and who has specific knowledge of the customer's environment and the targeted workstation, could access files on another workstation running the PC Client within the same organization, including locally stored print jobs (local storage or hybrid mode). Access from outside the customer's organization is not possible.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138346

### CVE-2026-138223 — CRITICAL (CVSS: 10.0)

- Published: 2026-11-29T13:17:04.543
- Description: A security vulnerability has been detected in David-Crty Databasement up to 1.7.12. This impacts the function toast of the file app/Traits/Toast.php of the component Toast Notification Helper. The manipulation of the argument icon leads to improper neutralization of special elements used in a template engine. The attack can be initiated remotely. Upgrading to version 1.7.13 will fix this issue. The identifier of the patch is 713f71f5336663493e8c4dc07e7f3e96a291775b. The affected component should be upgraded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138223

### CVE-2026-138225 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T13:17:05.857
- Description: A flaw has been found in D-Link R95 1.04B04Beta. Affected by this vulnerability is the function SetQoSHostInfo of the file /bin/ssi of the component DHMAPI SOAP Interface. This manipulation of the argument Hostname causes os command injection. The attack may be initiated remotely. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138225

### CVE-2026-138226 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T13:17:06.057
- Description: A vulnerability has been found in D-Link R95 1.04B04Beta. Affected by this issue is the function SetSecureDNSSettings of the file /bin/ssi of the component DHMAPI SOAP interface. Such manipulation of the argument URI leads to os command injection. The attack may be launched remotely. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138226

### CVE-2026-138227 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T14:17:01.897
- Description: A vulnerability was found in D-Link R95 1.04B04Beta. This affects the function SetTimeSettings of the file /bin/ssi of the component DHMAPI. Performing a manipulation of the argument TZLocation results in os command injection. Remote exploitation of the attack is possible. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138227

### CVE-2026-138274 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T14:17:02.080
- Description: A weakness has been identified in Tenda W12 3.0.0.7. The affected element is the function loginCheck of the file /bin/httpd of the component Web Management Interface. This manipulation causes improper authentication. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138274
