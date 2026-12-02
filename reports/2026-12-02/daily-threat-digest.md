# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-02 12:33 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2024-7430 — HIGH (CVSS: 8.4)

- Published: 2026-11-25T13:17:23.510
- Description: Application Performance Management 9.60 patch versions before IP4 are affected. This issue seems to be present throughout the application, as several endpoints or functionalities that are restricted to Admin users can be directly accessed by Regular users. The authorization method of the application can be bypassed allowing users to perform unauthorized actions to their role. The application supports different levels of access. The application performs authorization checks to keep users from accessing functionality outside of their role such as create, verify, and/or repair. 




This authorization method can be bypassed. During VA testing, it was found that under the User Reports inside the Applications menu, it is possible to  create links and different reports. However, the creation of custom links, Excel reports, and service reports are restricted to admin users. Hence, it is possible for regular users with the least privileges to directly access these 

pages and the application allows them to further use these restricted functionalities.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-7430

### CVE-2024-7431 — HIGH (CVSS: 8.4)

- Published: 2026-11-25T13:17:23.737
- Description: In Application Performance Management versions before 9.60 IP4, The application is vulnerable to cross-site scripting wherein the application does not properly validate the input parameters, allowing scripts to be injected and then executed in the context of a user’s browser. This can lead to the attacker stealing sensitive information, impersonating users, or performing actions on their behalf.  Also, the application may also be vulnerable to the below attacks:

• Link Injection – This occurs when an attacker inserts a malicious link into a webpage, often in a way that makes it appear legitimate. When user clicks on the link, they may be directed to a harmful website or prompted to download malicious files.



• Frame Injection – This attack involved embedding a webpage within an invisible frame on another site, User interacts with what appears to be a legitimate site, but their actions are performed on the malicious page, potentially leading to unintended actions or data theft.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-7431

### CVE-2026-125634 — MEDIUM (CVSS: 6.5)

- Published: 2026-11-25T13:17:25.897
- Description: A **NULL pointer dereference** flaw has been found in the acl_check_dns_host_name() and acl_validate_spn_value() functions in source4/dsdb/samdb/ldb_modules/acl.c of the Active Directory domain controller ACL module in the **Samba** package. The checks read the account name after a request that removes it, and they do not test that the value is present. A low-privileged network attacker or user who can update the DNS host name or service principal name of their own computer account can include a removal of sAMAccountName in that same LDAP modify. The directory process crashes. Repeating the modify keeps the directory service unavailable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125634

### CVE-2026-125812 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-25T13:17:26.063
- Description: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in WP Media WP Rocket wp-rocket allows Path Traversal.This issue affects WP Rocket: from n/a before 3.24.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125812

### CVE-2026-129968 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-25T13:17:26.377
- Description: LiteSpeed Cache Plugin for Prestashop does not verify authenticity of "pd" parameter and uses it to render a template without checking that it is a real .tpl file. An unauthenticated attacker can send specially crafted requests to a store that cause the server to process attacker-suplied content, potentially giving the attacker full control of the store and access to customer and payment data.


This issue was fixed in version 1.6.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129968

### CVE-2026-135888 — CRITICAL (CVSS: 9.2)

- Published: 2026-11-25T13:17:28.230
- Description: Directory traversal vulnerability in the custom-homepage asset endpoint (/__api__/custom/home/) 
allows remote attackers to read arbitrary files readable by the Package Manager service account via a filesystem path appended to the request URI in Posit Software, PBC Posit Package Manager: 





  *  before 2025.09.6,
  *  2025.12.x before 2025.12.4
  *  2026.04.x before 2026.04.4
  *  2026.05.x before 2026.05.2
  *  2026.06.x before 2026.06.2
  *  2026.08.x before 2026.08.2
  *  2026.09.x before 2026.09.2
  *  2026.10.x before 2026.10.2
  *  2026.11.x before 2026.11.2








NOTE: In the default configuration, where Server.LandingPage is unset, request paths are resolved from the filesystem root, so no directory-traversal sequences are required and exploitation is not detected by scanners that test only for ../ sequences.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135888

### CVE-2026-136692 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-25T13:17:28.970
- Description: A vulnerability was identified in dayrui XunRuiCMS up to 4.7.4. The impacted element is the function down of the file dayrui/Fcms/Library/Api.php of the component Attachment Download API. Such manipulation of the argument ID leads to unrestricted upload. The attack may be performed from remote. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136692

### CVE-2026-136693 — MEDIUM (CVSS: 5.7)

- Published: 2026-11-25T13:17:29.160
- Description: A security flaw has been discovered in NASA Core Flight System Limit Checker up to 7.0.1. This affects the function LC_WPOffsetValid of the file fsw/src/lc_watch.c of the component Watchpoint Processing. Performing a manipulation results in integer overflow. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The pull request to fix this issue awaits acceptance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136693

### CVE-2026-136703 — MEDIUM (CVSS: 4.3)

- Published: 2026-11-25T13:17:29.377
- Description: A flaw was found in the Admin REST API v2 of Keycloak. This component is used by administrators to manage realm configurations, including clients. The issue occurs because the API processes a client update (PUT) request and performs payload validation before verifying if the caller has the required permissions to view or manage that specific client. By sending a request with a mismatched client ID in the body, an authenticated user without any administrative privileges can distinguish between existing and non-existing clients based on whether the server returns a 400 Bad Request or a 403 Forbidden error.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136703

### CVE-2026-80286 — HIGH (CVSS: 7.3)

- Published: 2026-11-25T13:17:31.723
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an External Control of File Name or Path vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to unauthorized file access, modification, potentially compromising confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80286

### CVE-2026-80287 — HIGH (CVSS: 8.4)

- Published: 2026-11-25T13:17:31.850
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Critical Function vulnerability. An attacker with local access could potentially exploit this vulnerability, leading to unauthorized access to system resources, disclosure of sensitive information, modification of protected configurations, and execution of privileged operations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80287

### CVE-2026-80288 — MEDIUM (CVSS: 6.7)

- Published: 2026-11-25T13:17:31.987
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Improper Input Validation vulnerability. An attacker with local access could potentially exploit this vulnerability, leading to unauthorized access to sensitive information and privileged functionality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80288

### CVE-2026-80290 — MEDIUM (CVSS: 6.5)

- Published: 2026-11-25T13:17:32.113
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Race Condition vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to unauthorized modification of data or service disruption.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80290

### CVE-2026-80291 — HIGH (CVSS: 8.4)

- Published: 2026-11-25T13:17:32.240
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Critical Function vulnerability. A local attacker could potentially exploit this vulnerability, leading to unauthorized access to sensitive data, modification of critical resources, and disruption of appliance functionality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80291

### CVE-2026-80292 — LOW (CVSS: 2.5)

- Published: 2026-11-25T13:17:32.370
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability. A low privileged attacker with local access could potentially exploit this vulnerability, leading to session theft.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80292

### CVE-2026-80293 — MEDIUM (CVSS: 6.1)

- Published: 2026-11-25T13:17:32.503
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Argument Injection vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to disclosure of sensitive information and limited integrity impact.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80293

### CVE-2026-80294 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-25T13:17:32.643
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Improper Restriction of XML External Entity Reference vulnerability. A low privileged attacker with local access could potentially exploit this vulnerability, leading to command execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80294

### CVE-2026-80295 — LOW (CVSS: 3.6)

- Published: 2026-11-25T13:17:32.770
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a TOCTOU Race Condition vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to limited integrity impact and service instability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80295

### CVE-2026-80296 — HIGH (CVSS: 7.3)

- Published: 2026-11-25T13:17:32.900
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Path Traversal vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to unauthorized file access, modification, or disruption of system operations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80296

### CVE-2026-80297 — HIGH (CVSS: 7.3)

- Published: 2026-11-25T13:17:33.047
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Path Traversal vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to unauthorized file access, modification, or disruption of system operations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80297

### CVE-2026-97180 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-25T13:17:33.187
- Description: ASSA ABLOY Seawing SC-1000 WebConfig is vulnerable to remote command injection via HTTP request. Due to the lack of input sanitization, a privileged attacker can inject shell metacharacters in the server parameter, resulting in arbitrary command execution as the root user on the operating system.


This issue was fixed in version 1.5.14.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-97180

### CVE-2026-123789 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-25T14:17:06.717
- Description: Missing authorization in the page behind the "Changes" slideout of the main menu in Checkmk versions 2.5.0 before 2.5.0p20 allows any authenticated user, including users with the built-in "Guest user" role, to read the text, author and time of all pending changes and the version, online status, login status and last activation result of all sites.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123789

### CVE-2026-135807 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-25T14:17:07.277
- Description: Missing Authorization vulnerability in Brainstorm Force CartFlows cartflows allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects CartFlows: from n/a through 3.3.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135807

### CVE-2026-135982 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-25T14:17:07.420
- Description: Missing Authorization vulnerability in PublishPress PublishPress Permissions press-permit-core allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects PublishPress Permissions: from n/a through 5.0.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135982

### CVE-2026-136863 — HIGH (CVSS: 7.0)

- Published: 2026-11-25T14:17:08.143
- Description: In Eclipse Apoapsis ORT Server versions 0.1.0 to 0.83.0, the file-based configuration providers do not restrict resolved file paths to the configured directory. An authenticated user who is allowed to trigger an ORT run for a single repository can use `../` sequences or absolute paths in `reporter-template://` references of the reporter job configuration to make the reporter worker read arbitrary files and include them in the generated reports. This discloses files such as environment variables, mounted secrets, and configuration files that contain credentials shared across all tenants of the server.



The issue is fixed in Eclipse Apoapsis ORT Server 0.84.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136863

### CVE-2026-136881 — HIGH (CVSS: 7.2)

- Published: 2026-11-25T14:17:08.283
- Description: In the `setup-osc` GitHub Action of Eclipse Apoapsis, from commit 4e9eaff up to, but not including, commit 03efc4c, the ORT Server version returned by the `/api/v1/versions` endpoint is inserted into a shell script via a GitHub Actions expression without validation. An attacker who controls the responses of the configured ORT Server, for example by compromising the server, can execute arbitrary commands on the GitHub Actions runner and access the secrets available to the calling workflow.



The issue is fixed in commit 03efc4c, which only accepts version strings consisting of alphanumeric characters, `.`, `+`, and `-`.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136881

### CVE-2026-80360 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-25T14:17:09.483
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Incorrect Authorization vulnerability. An attacker with local access could potentially exploit this vulnerability, leading to actions beyond intended permissions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80360

### CVE-2026-80361 — HIGH (CVSS: 8.4)

- Published: 2026-11-25T14:17:09.610
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Critical Function vulnerability. An attacker with local access to the appliance could potentially exploit this vulnerability, leading to unauthorized access to sensitive information, unauthorized modification of application data, and execution of actions with elevated privileges within the appliance environment.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80361

### CVE-2026-80362 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-25T14:17:09.740
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Uninitialized Variable vulnerability. A local attacker could potentially exploit this vulnerability, leading to information exposure or denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80362

### CVE-2026-80363 — HIGH (CVSS: 7.8)

- Published: 2026-11-25T14:17:09.870
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Use of Hard-coded Credentials vulnerability. A low privileged attacker with local access could potentially exploit this vulnerability, leading to unauthorized access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80363

### CVE-2026-80364 — HIGH (CVSS: 7.8)

- Published: 2026-11-25T14:17:10.007
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Download of Code Without Integrity Check vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to full compromise of confidentiality, integrity, and availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80364

### CVE-2026-80365 — HIGH (CVSS: 7.8)

- Published: 2026-11-25T14:17:10.150
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains a Use of Externally-Controlled Format String vulnerability. A low privileged attacker with local access could potentially exploit this vulnerability, leading to remote execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80365

### CVE-2026-80366 — MEDIUM (CVSS: 6.8)

- Published: 2026-11-25T14:17:10.280
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Out-of-bounds Read vulnerability. An attacker with local access could potentially exploit this vulnerability, leading to sensitive information exposure and application instability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80366

### CVE-2026-80367 — HIGH (CVSS: 8.4)

- Published: 2026-11-25T14:17:10.410
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Out-of-bounds Write vulnerability. A local attacker could potentially exploit this vulnerability, leading to application instability, denial of service, disclosure of sensitive information, arbitrary memory modification, and potentially execution of attacker-controlled code within the affected process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80367

### CVE-2026-80368 — LOW (CVSS: 3.3)

- Published: 2026-11-25T14:17:10.540
- Description: Dell Secure Connect Gateway (SCG) Virtual Edition, versions prior to 5.36.00.16, contains an Improper Output Neutralization for Logs vulnerability. A low privileged attacker with remote access could potentially exploit this vulnerability, leading to server-side request forgery.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80368
