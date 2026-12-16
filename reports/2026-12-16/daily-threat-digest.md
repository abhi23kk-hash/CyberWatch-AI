# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-16 22:15 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-109113 — HIGH (CVSS: 8.5)

- Published: 2026-12-09T22:17:42.453
- Description: GitLab has remediated an issue in GitLab CE/EE affecting all versions from 18.1 before 19.4.12, 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user to run code in merge request pipelines with access to secrets and runners reserved for protected branches due to incorrect authorization checks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109113

### CVE-2026-126959 — MEDIUM (CVSS: 4.9)

- Published: 2026-12-09T22:17:44.070
- Description: Allegra importFile External XML Entity Processing Information Disclosure Vulnerability. This vulnerability allows remote attackers to disclose sensitive information on affected installations of Allegra. Authentication is required to exploit this vulnerability.

The specific flaw exists within the implementation of the importFile method. Due to the improper restriction of XML External Entity (XXE) references, a crafted document specifying a URI causes the XML parser to access the URI and embed the contents back into the XML document for further processing. An attacker can leverage this vulnerability to disclose information in the context of the service account. Was ZDI-CAN-30640.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126959

### CVE-2026-133989 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-09T22:17:44.397
- Description: LM Studio JSON Schema Server-Side Request Forgery Information Disclosure Vulnerability. This vulnerability allows remote attackers to disclose sensitive information on affected installations of LM Studio. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of JSON schema references in chat completion requests. The issue results from the lack of proper validation of a URI prior to accessing resources. An attacker can leverage this in conjunction with other vulnerabilities to disclose information in the context of the service account. Was ZDI-CAN-31295.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133989

### CVE-2026-133991 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-09T22:17:44.553
- Description: LM Studio JSON Schema Validation Error Message Information Disclosure Vulnerability. This vulnerability allows remote attackers to disclose sensitive information on affected installations of LM Studio. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of errors in JSON schema validation. The issue results from the exposure of sensitive information in error messages returned to the client. An attacker can leverage this in conjunction with other vulnerabilities to disclose information in the context of the service account. Was ZDI-CAN-31434.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133991

### CVE-2026-133992 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T22:17:44.713
- Description: LM Studio Weak Credentials Authentication Bypass Vulnerability. This vulnerability allows remote attackers to bypass authentication on affected installations of LM Studio. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the authentication mechanism for the CLI identity. The issue results from the use of weak credentials. An attacker can leverage this in conjunction with other vulnerabilities to bypass authentication on the system. Was ZDI-CAN-31435.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133992

### CVE-2026-133994 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-09T22:17:44.867
- Description: LM Studio Plugin Sandbox Directory Traversal Arbitrary File Creation Vulnerability. This vulnerability allows remote attackers to create arbitrary files on affected installations of LM Studio. Authentication is required to exploit this vulnerability.

The specific flaw exists within the plugin sandbox. The issue results from the lack of proper validation of a user-supplied path prior to using it in file operations. An attacker can leverage this vulnerability to execute arbitrary code in the context of the service account. Was ZDI-CAN-31436.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133994

### CVE-2026-133995 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-09T22:17:45.030
- Description: LM Studio MCP Tool Schema Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of LM Studio. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the processing of MCP tool schemas. The issue results from the lack of proper validation of a user-supplied schema before using it to generate code. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-31292.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133995

### CVE-2026-135063 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-09T22:17:45.213
- Description: GitLab has remediated an issue in GitLab EE affecting all versions from 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user to use AI models in GitLab Duo Agent Platform sessions that were not made available to them due to improper input validation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135063

### CVE-2026-137112 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-09T22:17:45.573
- Description: GitLab has remediated an issue in GitLab CE/EE affecting all versions from 2.1 before 19.4.12, 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user to cause a denial of service through excessive memory consumption due to improper handling of responses from external servers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137112

### CVE-2026-137811 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-09T22:17:45.737
- Description: GitLab has remediated an issue in GitLab CE/EE affecting all versions from 11.0 before 19.4.12, 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user to prevent merge request discussions from being displayed due to improper input validation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137811

### CVE-2026-142383 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-09T22:17:45.913
- Description: An improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Fortinet FortiWeb 8.0.2 through 8.0.5, FortiWeb 7.6.5 through 7.6.9, FortiWeb 7.4.10 through 7.4.13, FortiWeb 7.2.12 may allow a remote unauthenticated attacker to bypass the authentication and execute any requests as an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142383

### CVE-2026-142385 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T22:17:46.080
- Description: An Excessive Platform Resource Consumption within a Loop vulnerability [CWE-1050] vulnerability in Fortinet FortiMail 8.0.0, FortiMail 7.6.0 through 7.6.5, FortiMail 7.4.0 through 7.4.7, FortiNDR 7.6.0 through 7.6.4, FortiNDR 7.4 all versions, FortiNDR 7.2 all versions, FortiNDR 7.1 all versions, FortiRecorder 7.6.0, FortiRecorder 7.2.0 through 7.2.11, FortiVoice 8.0.0 through 8.0.1, FortiVoice 7.4.0 through 7.4.1, FortiVoice 7.2.0 through 7.2.4, FortiVoice 7.0 all versions may allow an unauthenticated attacker to perform a DoS attack via crafted HTTP requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142385

### CVE-2026-142386 — HIGH (CVSS: 8.3)

- Published: 2026-12-09T22:17:46.340
- Description: A improper access control vulnerability in Fortinet FortiSIEM 7.5.0 may allow an authenticated user to disclose information via crafted requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142386

### CVE-2026-142387 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T22:17:46.563
- Description: An improper access control vulnerability in Fortinet FortiSIEM 7.5.0 may allow an unauthenticated attacker to disclose a limited set of information via crafted requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142387

### CVE-2026-142388 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T22:17:46.733
- Description: An Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability [CWE-78] vulnerability in Fortinet FortiSIEM 7.5.0 may allow an authenticated attacker to execute unauthorized code on the underlying system via crafted HTTP requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142388

### CVE-2026-142389 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-09T22:17:46.887
- Description: An improper neutralization of script-related html tags in a web page vulnerability in Fortinet FortiSIEM 7.5.0 may allow a privileged attacker to perform an XSS attack
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142389

### CVE-2026-142390 — LOW (CVSS: 2.3)

- Published: 2026-12-09T22:17:47.047
- Description: A improper input validation vulnerability in Fortinet FortiSIEM 7.6.0, FortiSIEM 7.5.0 may allow an authenticated attacker to submit invalid parameters via proxied requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142390

### CVE-2026-142391 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-09T22:17:47.207
- Description: An improperly implemented security check for standard vulnerability in Fortinet FortiOS 8.0.0, FortiOS 7.6.0 through 7.6.7, FortiOS 7.4 all versions, FortiOS 7.2 all versions may allow a remote unauthenticated attacker to gain improper access control via a Global Scope Override in the SSL VPN Portal JavaScript. This requires the victim to visit an attacker owned malicious server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142391

### CVE-2026-142392 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-09T22:17:47.387
- Description: An excessive iteration vulnerability in Fortinet FortiOS 8.0.0, FortiOS 7.6.0 through 7.6.7, FortiOS 7.4.0 through 7.4.12, FortiOS 7.2 all versions may allow a remote unauthenticated attacker to cause a denial of service via a malicious FTP response. This requires the victim to visit a malicious attacker owned FTP server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142392

### CVE-2026-144390 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T22:17:47.550
- Description: A out-of-bounds write vulnerability in Fortinet FortiOS 8.0.0, FortiOS 7.6.0 through 7.6.8, FortiOS 7.4 all versions, FortiOS 7.2 all versions may allow an unauthenticated attacker to crash the capwap daemon via crafted UDP packets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144390

### CVE-2026-147577 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-09T22:17:53.057
- Description: An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.1 through 8.0.2, FortiAnalyzer 7.6.8, FortiAnalyzer Cloud 8.0.1 through 8.0.2, FortiAnalyzer Cloud 7.6.8, FortiManager 8.0.1 through 8.0.2, FortiManager 7.6.8, FortiManager Cloud 8.0.1 through 8.0.2, FortiManager Cloud 7.6.8 may allow an unauthenticated attacker to execute unauthorized code or commands via crafted HTTP or HTTPS requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147577

### CVE-2026-149018 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T22:17:56.590
- Description: In several places the driver writes values from the application or its users into SQL text or a connection string wrongly. Whoever supplies such a value can run SQL with the privileges of the application's database role, or change how the driver connects.

Connection string injection with Big5 locales (systems other than Windows). In the zh_TW and zh_HK locales, whose names do not name their encoding, whoever supplies a braced value in a connection string, such as a password, can add connection keywords. Those can send the login to another server or run SQL through ConnSettings. The fix for CVE-2026-136507 missed this case.

Connection keywords dropped after a NUL byte. When an application passes a NUL byte through inside a braced connection-string value, the driver drops every keyword after it, such as UID, Servername or SSLmode, without an error. An end user who supplies only the password can make the connection use a fallback account or connect without TLS. The fix for CVE-2026-136507 missed this case.

SQL injection after a change of client encoding. The driver escapes values by the client encoding the session had at connect time. After the application changes it, with SET client_encoding, RESET ALL or DISCARD ALL, on a server with standard_conforming_strings off, a bound value or a catalog function argument can run SQL. This affects sessions that change between GBK, BIG5, UHC or GB18030 and UTF8.

SQL injection with the SHIFT_JIS_2004 client encoding. With client encoding SHIFT_JIS_2004 and a UTF8 database, the server converts one character of SHIFT_JIS_2004 into an ASCII backslash, which the driver did not escape. On a server with standard_conforming_strings off and backslash_quote on, a bound value or a catalog function argument that holds this character can run SQL. With the default backslash_quote, the server refuses such a value or stores different text.

SQL injection in escape string constants. In an application that writes E'...' string constants with backslash escapes into its SQL text, user text inside such a constant can be rewritten by the driver and run as SQL. The fix for CVE-2026-136502 missed this case.

SQL injection through {fn convert()}. When a bound parameter is the first argument of an ODBC {fn convert(?, type)} escape, an end user who supplies only the bound value can run SQL. This affects statements whose parameters the driver writes into the SQL text: parameter arrays, UseDeclareFetch=1 or UseServerSidePrepare=0.

SQL injection through SELECT @@IDENTITY. After an INSERT whose table name is written in some qualified forms, SELECT @@IDENTITY can pick up the column default of another table of the same name. Another role that can create a table on the search path can then make its own function run as the application's role. The fix for CVE-2026-136501 missed this case. Through the driver's cache of table information, SELECT @@IDENTITY can also run the column default of a table another user dropped, after the application creates one of the same name.

SQL injection through a discarded output parameter. When the driver writes parameter values into a procedure call itself and leaves out an output parameter, a -- comment that ends in a comma on the line before it lets the next bound value run as SQL. The driver does this with UseServerSidePrepare=0, or with a parameter array on a forward-only, read-only statement.

Long function names in {fn ...} escapes. The driver cut a function name in an ODBC {fn ...} escape to 64 bytes. Another database user who can create functions in that schema can plant a function under the shortened name, and it runs with the application's privileges.

Long refcursor names. With FetchRefcursors=1 and UseDeclareFetch=1, a refcursor name of about 4 KB or more that a function returns changes the next query on the same statement handle, so a string parameter of that query can run as SQL.

This is fixed in psqlODBC 18.00.0009.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149018

### CVE-2026-149132 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-09T22:17:56.793
- Description: OmniRoute before v3.8.52 contains an OS command injection vulnerability in the ACP registry's tokenizeVersionCommand function, which allows attackers to bypass the version-probe argument restriction by using backslash-escaped sequences that fold multiple arguments into a single token. Attackers can submit a crafted versionCommand such as node\ -e\ require(...) to defeat the SAFE_VERSION_PROBE_ARG check and achieve remote command execution via execFileSync with shell:true on the server node.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149132

### CVE-2026-149133 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T22:17:56.987
- Description: A missing release of memory after effective lifetime vulnerability in Fortinet FortiOS 8.0.0 through 8.0.3 may allow an unauthenticated attacker to cause a denial-of-service (DoS) via tcp requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149133

### CVE-2026-149134 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T22:17:57.157
- Description: A concurrent execution using shared resource with improper synchronization ('race condition') vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.2, FortiAnalyzer 7.6.0 through 7.6.9, FortiAnalyzer Cloud 8.0.0 through 8.0.2, FortiAnalyzer Cloud 7.6.0 through 7.6.9, FortiManager 8.0.0 through 8.0.2, FortiManager 7.6.0 through 7.6.9, FortiManager Cloud 8.0.0 through 8.0.2, FortiManager Cloud 7.6.0 through 7.6.9 may allow  an unauthenticated remote attacker to corrupt Apache worker memory, causing denial of service via concurrent crafted HTTP requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149134

### CVE-2026-149135 — HIGH (CVSS: 8.2)

- Published: 2026-12-09T22:17:57.353
- Description: A incorrect comparison vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.3, FortiAnalyzer 7.6.4 through 7.6.9, FortiAnalyzer 7.4.7 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiAnalyzer Cloud 8.0.0 through 8.0.3, FortiAnalyzer Cloud 7.6.4 through 7.6.9, FortiAnalyzer Cloud 7.4.7 through 7.4.11, FortiAnalyzer Cloud 7.2.1 through 7.2.12, FortiManager 8.0.0 through 8.0.3, FortiManager 7.6.4 through 7.6.9, FortiManager 7.4.7 through 7.4.11, FortiManager 7.2.0 through 7.2.12, FortiManager Cloud 8.0.0 through 8.0.3, FortiManager Cloud 7.6.4 through 7.6.9, FortiManager Cloud 7.4.7 through 7.4.11, FortiManager Cloud 7.2.1 through 7.2.12 may allow an unauthenticated remote attacker to perform a denial of service attack via http requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149135

### CVE-2026-149136 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-09T22:17:57.573
- Description: An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.0, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiManager 8.0.0, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11, FortiManager 7.2.0 may allow an unauthenticated attacker to authenticate to the oftp port via crafted oftp requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149136

### CVE-2026-149137 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-09T22:17:57.750
- Description: An improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.1, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiAnalyzer Cloud 8.0.1, FortiAnalyzer Cloud 7.6.0 through 7.6.7, FortiAnalyzer Cloud 7.4.1 through 7.4.11, FortiAnalyzer Cloud 7.2.1 through 7.2.12, FortiManager 8.0.0 through 8.0.1, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11, FortiManager 7.2.0 through 7.2.12, FortiManager Cloud 8.0.1, FortiManager Cloud 7.6.0 through 7.6.7, FortiManager Cloud 7.4.1 through 7.4.11, FortiManager Cloud 7.2.1 through 7.2.12 may allow an unauthenticated attacker to execute unauthorized code or commands via specially crafted packets
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149137

### CVE-2026-149138 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-09T22:17:57.980
- Description: A weak password recovery mechanism for forgotten password vulnerability in Fortinet FortiAuthenticator 8.0.0 through 8.0.4, FortiAuthenticator 6.6.0 through 6.6.11 may allow an unauthenticated attacker to gain unauthorized access to user accounts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149138

### CVE-2026-1006 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-09T22:17:58.143
- Description: GitLab has remediated an issue in GitLab CE/EE affecting all versions from 12.8 before 19.4.12, 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user to cause a denial of service through excessive resource consumption when rendering snippets due to missing resource limits.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-1006

### CVE-2026-95854 — MEDIUM (CVSS: 4.4)

- Published: 2026-12-09T22:17:59.817
- Description: CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.18.0, the run_pipeline, rerun_workflow, and run_rollback_pipeline tools omit the destructiveHint annotation, so MCP hosts that rely on tool annotations may invoke pipeline reruns or rollbacks without destructive-action confirmation or elevated-risk handling. This issue is fixed in version 0.18.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95854

### CVE-2026-95855 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-09T22:18:00.020
- Description: CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.17.0, the local HTTP transport does not validate Host and Origin headers, allowing a malicious webpage to use DNS rebinding to reach a victim local MCP endpoint and invoke tools with the server-held CircleCI Personal Access Token after the victim visits the page. The attacker can run pipelines, rerun workflows, or initiate rollbacks with the victim token permissions. This issue is fixed in version 0.17.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95855

### CVE-2026-95856 — CRITICAL (CVSS: 9.5)

- Published: 2026-12-09T22:18:00.140
- Description: CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.16.1, the run_evaluation_tests tool accepts promptFiles[].fileName as an unconstrained string and interpolates it without quoting into shell commands in a generated CircleCI pipeline configuration. In documented shared-token remote deployments, affected versions require no authentication when REQUIRE_REQUEST_TOKEN is unset, so an unauthenticated network caller can inject commands that execute in the CircleCI job under CIRCLE_TOKEN and can access context or environment secrets; authenticated callers can reach the same sink through other transports. This issue is fixed in version 0.16.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95856

### CVE-2026-0332 — MEDIUM (CVSS: 5.2)

- Published: 2026-12-09T23:17:04.797
- Description: When configured using SAML, a session fixation vulnerability in Idira PAM Self-Hosted Password Vault Web Access (PVWA) enables an unauthenticated attacker to impersonate a legitimate authorized user and perform actions as that user. This requires the legitimate user to first click on a malicious link provided by the attacker.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-0332

### CVE-2026-0333 — MEDIUM (CVSS: 5.2)

- Published: 2026-12-09T23:17:05.017
- Description: An integrity check bypass vulnerability in the Idira Secrets Manager Credential Provider and Central Credential Provider installer on Windows may enable an attacker with a man-in-the-middle (MitM) position during installation to execute arbitrary code with elevated privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-0333
