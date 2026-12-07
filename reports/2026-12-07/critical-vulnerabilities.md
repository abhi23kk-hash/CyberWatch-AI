# Critical Vulnerability Watch

Generated: 2026-12-07 15:56 UTC
Records included: 47

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-105966 — HIGH (CVSS: 8.2)

- Published: 2026-11-30T16:17:09.517
- Description: Missing Authorization vulnerability in Apache Camel Undertow component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2.



Camel-undertow did not enforce the configured securityProvider and allowedRoles on WebSocket endpoints, so a client could open a WebSocket consumer without passing the authentication and role checks that apply to the HTTP endpoints, reaching a route intended to be protected. The fixed releases run the security-constraint checks for WebSocket consumers as well.



Users are recommended to upgrade to 4.18.6 for the 4.18.x LTS releases stream, to 4.22.2 for the 4.22.x LTS releases stream, or to 4.23.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105966

### CVE-2026-105968 — HIGH (CVSS: 7.1)

- Published: 2026-11-30T16:17:10.300
- Description: Improper Authorization vulnerability in Apache Camel Netty HTTP component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2.



Camel-netty-http compared security-constraint roles using substring matching rather than exact comparison, so an authenticated user whose role name was a substring of a required role (for example a user holding "admin" against a constraint requiring "superadmin") could satisfy a constraint it should not, bypassing the intended authorization. The fixed releases match constraint roles by exact value.



Users are recommended to upgrade to 4.18.6 for the 4.18.x LTS releases stream, to 4.22.2 for the 4.22.x LTS releases stream, or to 4.23.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105968

### CVE-2026-138436 — HIGH (CVSS: 8.5)

- Published: 2026-11-30T16:17:22.017
- Description: A vulnerability was identified in TRENDnet TEW-824DRU 1.00b18. Affected by this issue is some unknown functionality of the file /cgi/ssi. The manipulation of the argument syslog_server leads to os command injection. It is possible to initiate the attack remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138436

### CVE-2026-107690 — HIGH (CVSS: 7.1)

- Published: 2026-11-30T17:17:37.943
- Description: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in Black Duck Cloud Native Coverity (CNC) allows an authenticated user to read arbitrary data from the application database via the user and group listing sort parameter (the SOAP sortField element on the configuration web service, and the REST sortColumn parameter on /api/v2/users and /api/v2/groups), which is evaluated as a JPQL expression.



CNC uses a managed PostgreSQL database in which the application role is not a superuser and cannot access the host filesystem, so the impact is limited to disclosure of database contents (including credential hashes); remote code execution is not reachable.



The read capability is complete (any database content is reachable), but data is returned through a rate-limited, chunked error-oracle (an integer-cast error that reflects roughly one value per request), so bulk extraction is slow and generates a high volume of database errors that make it readily detectable; targeted reads of a specific value are inexpensive.



In the default configuration the affected operations require an administrative role (Manage users and groups); enabling the legacy SOAP web services (the unsupported.ws.oldversions.enable setting) exposes the same injection to any authenticated user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107690

### CVE-2026-107691 — HIGH (CVSS: 8.7)

- Published: 2026-11-30T17:17:40.387
- Description: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in Black Duck Coverity Connect allows an authenticated user to execute arbitrary SQL, and on a default installation to achieve remote code execution, via the user and group listing sort parameter (the SOAP sortField element on the configuration web service, and the REST sortColumn parameter on /api/v2/users and /api/v2/groups), which is evaluated as a JPQL expression.



On a default installation the embedded PostgreSQL database role is a superuser, so the injection can read and write files on the host and run code as the service account.



In the default configuration the affected operations require an administrative role (Manage users and groups); enabling the legacy SOAP web services (the unsupported.ws.oldversions.enable setting) exposes the same injection to any authenticated user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107691

### CVE-2026-137018 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-30T17:18:44.737
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to base version 0.25.0 and vault version 0.33.0, Enclave OS Mini's verify_oidc_token function in builds without the wasm feature decoded a JWT payload without verifying its signature. Issuer, audience, and expiration checks therefore evaluated attacker-controlled claims, allowing a remote unauthenticated caller to forge OIDC sub and roles claims and authorize vault operations, including listing or exporting another subject's keys when policy conditions were met. RA-TLS authenticated the channel but did not authenticate the bearer token, and OIDC step-up fields were read from the same unverified payload. This issue is fixed in base version 0.25.0 and vault version 0.33.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137018

### CVE-2026-137019 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T17:18:44.900
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.53.0 and enclave-cluster version 0.8.0, Enclave OS Mini accepted a caller-chosen user_handle during FIDO2 registration and interpolated it through user_key into the application role-store namespace without validation. A handle naming the reserved manifest control key could overwrite the manifest with a valid JSON default-roles array, empty the user manifest, and cause get_user_roles_with_bootstrap to treat a later registration as the first user and grant the admin role. The issue affects applications that combine FIDO2 self-registration with app-auth roles and accept client-chosen handles, and its scope is limited to the affected application's role assignments. This issue is fixed in enclave-os-mini-wasm version 0.53.0 and enclave-cluster version 0.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137019

### CVE-2026-137021 — HIGH (CVSS: 8.2)

- Published: 2026-11-30T17:18:45.210
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-vaults version 0.33.0, Enclave OS Mini's handle_wrap operation accepted the caller-supplied iv_b64 value and passed it to aes_gcm_seal as the AES-256-GCM nonce. A principal authorized for Wrap could reuse a nonce under the same key across multiple plaintexts when using a client path that forwarded the nonce, allowing an observer of the resulting ciphertexts to derive plaintext relationships and recover authentication material needed to forge ciphertexts accepted by Unwrap. The Privasys vault serve PKCS#11 key-value shim forwarded the nonce, while the KMIP gateway did not. The issue primarily violates the expectations of consumers of wrapped ciphertexts and is most significant for directly authored Wrap-only policies. This issue is fixed in enclave-vaults version 0.33.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137021

### CVE-2026-139872 — CRITICAL (CVSS: 9.2)

- Published: 2026-11-30T17:18:51.417
- Description: Armatiek XSLWeb through 4.2.0 contains a path traversal vulnerability in the unzip XPath extension function that allows attackers to write files outside the extraction directory via crafted archive entries. Attackers can supply archives with ../ sequences or absolute paths processed by ZipUtils.unzipStream() to overwrite XSLT stylesheets in webapp directories, leading to remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139872

### CVE-2026-139876 — HIGH (CVSS: 8.2)

- Published: 2026-11-30T17:18:52.047
- Description: Axios 1.7.6 before 1.21.0 contains a prototype pollution gadget in the fetch adapter signal cleanup in lib/helpers/composeSignals.js that allows attackers to crash Node.js processes. Attackers who pollute Object.prototype.unsubscribe with a non-callable value trigger an uncaught TypeError during AbortSignal cleanup, terminating the process when no uncaughtException handler exists.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139876

### CVE-2026-139877 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T17:18:52.200
- Description: mysql2 before 3.25.0 contains an sql injection vulnerability in Connection.format() and Connection.escape() because quotes are always backslash-escaped regardless of session SQL mode. When NO_BACKSLASH_ESCAPES is enabled, attackers can pass crafted values through ? placeholders in connection.query() to close string literals and append SQL, disclosing or modifying data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139877

### CVE-2026-139878 — HIGH (CVSS: 8.3)

- Published: 2026-11-30T17:18:52.360
- Description: Cykooz fast_image_resize before 6.2.0 contains an integer overflow vulnerability in check_crop_box() that allows attackers to bypass crop box validation via unchecked u32 additions that wrap in release builds. Attackers supplying crop coordinates with very large width or height can cause iter_rows and iter_rows_mut to read or write outside the image buffer, causing memory corruption or crashes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139878

### CVE-2026-139882 — HIGH (CVSS: 7.1)

- Published: 2026-11-30T17:18:52.887
- Description: OS4ED openSIS Classic through 9.3 contains an sql injection vulnerability in api/StudentEnrollmentInfo.php and api/StaffInfo.php via the unquoted sch_year parameter. Attackers holding any valid API key and secret can inject SQL in a numeric context to read student data, staff password hashes, and other API credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139882

### CVE-2026-139903 — HIGH (CVSS: 7.0)

- Published: 2026-11-30T17:18:53.743
- Description: Kudu before 1.48.0 contains a missing authorization vulnerability in the cloud agent malware-delete and malware-quarantine commands that allows device API key holders to delete arbitrary files. Attackers can supply any path within scan roots like Documents, Desktop, or AppData to deleteMalware(), destroying user documents, browser profiles and credential stores never flagged by a scan.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139903

### CVE-2026-139905 — HIGH (CVSS: 7.3)

- Published: 2026-11-30T17:18:54.050
- Description: Intego NetUpdate through X9 contains a time-of-check time-of-use race condition that allows local unprivileged users to escalate privileges by replacing a verified update package before root installation. Attackers can swap the user-writable .pkg in /private/tmp after validateBase64Signature:key: succeeds with an unsigned package whose preinstall script runs as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139905

### CVE-2026-100281 — HIGH (CVSS: 8.8)

- Published: 2026-11-30T18:18:27.203
- Description: Improper validation of a file path in the WD Drive Manager service (WDDriveService.exe), installed by Western Digital WD Drive Utilities and WD Security for Windows before version 2.1.6.511, allows a local unprivileged user to make the service, which runs as LocalSystem, authenticate to an attacker-controlled SMB server by passing a UNC path to the WriteVirtualCDImage method of its IApolloDrive2 COM interface. The attacker can capture the computer's machine account NTLM authentication and relay it to other network services, which may lead to privilege escalation on the affected computer or compromise of other systems in an Active Directory domain. A supported Western Digital external drive must be connected for the vulnerable method to be reachable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-100281

### CVE-2026-102735 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T18:18:29.373
- Description: mcp-server-kubernetes is a Model Context Protocol server for Kubernetes cluster management. Prior to version 4.0.8, the SSE transport of mcp-server-kubernetes does not validate the Host header of incoming requests, which makes it vulnerable to DNS rebinding. This issue has been patched in version 4.0.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102735

### CVE-2026-120705 — HIGH (CVSS: 8.6)

- Published: 2026-11-30T18:18:29.670
- Description: GeoServer is an open source server that allows users to share and edit geospatial data. Prior to "org.geoserver:gs-wfs-core" versions 2.27.7, 2.28.6, and 3.0.2 and prior to "org.geotools:gt-metadata" versions 33.7, 34.6, and 35.2, GeoServer exposes the built-in WFS 2.0 stored query urn:ogc:def:query:OGC-WFS::GetFeatureById through the public GetFeature operation. The stored query substituted the caller's ID parameter into an XML template without escaping, then parsed the result without GeoServer's entity resolver. An unauthenticated caller could inject XML, including an xi:include, into the query. This issue has been patched in "org.geoserver:gs-wfs-core" versions 2.27.7, 2.28.6, and 3.0.2 and "org.geotools:gt-metadata" versions 33.7, 34.6, and 35.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120705

### CVE-2026-129243 — HIGH (CVSS: 8.8)

- Published: 2026-11-30T18:18:30.483
- Description: GeoServer is an open source server that allows users to share and edit geospatial data. Prior to "org.geoserver:gs-ows" versions 2.27.7, 2.28.6, and 3.0.2, a service parameter with a prefix, such as service=x/WFS, was resolved to the WFS service by the dispatcher, but service security checked the unresolved name x/WFS. No rule matched, so operations restricted in service security ran without a role check. The default configuration restricts CreateStoredQuery and DropStoredQuery to administrators, so anonymous users could create and delete WFS stored queries. This issue has been patched in versions 2.27.7, 2.28.6, and 3.0.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129243

### CVE-2026-137022 — HIGH (CVSS: 7.4)

- Published: 2026-11-30T18:18:35.930
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.55.0 and enclave-cluster version 0.8.0, Enclave OS Mini's get_user_roles_with_bootstrap logic assigned the admin role to the first FIDO2 user seen while an application's role-store manifest was empty. Because FIDO2 registration required no prior identity and applications using OIDC could leave this separate manifest empty, an unauthenticated registrant could invoke role-gated functions, access app_roles, and grant additional application roles. The issue affects WASM applications with FIDO2 enabled and role-gated functions, but does not grant owner or configuration API privileges. This issue is fixed in enclave-os-mini-wasm version 0.55.0 and enclave-cluster version 0.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137022

### CVE-2026-137024 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T18:18:36.253
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.54.0 and enclave-cluster version 0.8.0, Enclave OS Mini's check_configure_authz function returned success before the app_auth bearer check when a non-vault-backed WASM application was loaded without both a WasmLoad app_id and an owners team. Any caller able to reach the application's declared configuration API function could therefore invoke an owner-only configuration surface without credentials. Platform-deployed and vault-backed applications that supplied an app identity envelope were not affected. This issue is fixed in enclave-os-mini-wasm version 0.54.0 and enclave-cluster version 0.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137024

### CVE-2026-137025 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T18:18:36.430
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini version 0.26.0, enclave-os-mini-wasm version 0.55.0, enclave-vaults version 0.34.0, and enclave-cluster version 0.8.0, Enclave OS Mini's RA-TLS ingress buffered decrypted plaintext until parse_http_request found a complete HTTP header section. MAX_HEADERS limited only the number of fields, so an unauthenticated remote peer could withhold the terminating blank line while growing one header or the request line until the shared 64 MiB HeapMaxSize was exhausted and the enclave stopped. This issue is fixed in enclave-os-mini version 0.26.0, enclave-os-mini-wasm version 0.55.0, enclave-vaults version 0.34.0, and enclave-cluster version 0.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137025

### CVE-2026-137026 — HIGH (CVSS: 7.7)

- Published: 2026-11-30T18:18:36.577
- Description: Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.57.0 and enclave-cluster version 0.8.0, Enclave OS Mini executed a WASM application's synchronous https.fetch call to completion on the enclave's single event loop while the host serviced enclave RPC on one thread. A malicious co-tenant application, or an application fetching an attacker-selected URL, could connect to a server that returned data slowly enough to keep the fetch active and block every other application on the enclave. This issue is fixed in enclave-os-mini-wasm version 0.57.0 and enclave-cluster version 0.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137026

### CVE-2026-137031 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T18:18:37.380
- Description: arduino-esp32 is an Arduino core for the ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6 and ESP32-H2 microcontrollers. Prior to 3.3.12 and in 4.0.0-alpha1, the WebServer library's serveStatic() implementation does not reject literal or percent-encoded . and .. path segments. An unauthenticated network attacker can submit a crafted HTTP request that resolves outside the configured static document root and reads files elsewhere on the LittleFS or SPIFFS filesystem. Applications that do not call serveStatic(), or that mount only a dedicated public filesystem without sensitive files, are not materially affected. This issue is fixed in versions 3.3.12 and 4.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137031

### CVE-2026-137179 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T18:18:37.680
- Description: arduino-esp32 is an Arduino core for the ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6 and ESP32-H2 microcontrollers. Prior to 3.3.12 and in 4.0.0-alpha1, WebServer::authenticate(const char *username, const char *password) parses an arbitrary non-empty Authorization value matching the configured username as OTHER_AUTH, and the built-in plaintext authenticator returns the configured password instead of rejecting the unsupported scheme. A remote unauthenticated attacker can therefore access HTTP endpoints protected by WebServer::authenticate(username, password) or AuthenticationMiddleware with a plaintext password, potentially exposing or modifying configuration, credentials, administrative functions, or device controls. Custom authentication callbacks and authenticateBasicSHA1() are not affected. This issue is fixed in versions 3.3.12 and 4.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137179

### CVE-2026-137180 — CRITICAL (CVSS: 9.9)

- Published: 2026-11-30T18:18:37.827
- Description: Breeze is an open source IT platform combining remote monitoring and management, professional services automation, and a governed AI operator. Prior to 0.115.0, the Breeze agent replaced {{param}} placeholders with raw parameter strings before executing saved scripts through bash, pwsh -File, python3, or cmd /C. A principal with scripts:execute but without scripts:write could provide a value interpreted as code, bypassing the agent denylist through POST /scripts/:id/execute, the AI run_script tool, or the automation run_script action. This issue is fixed in version 0.115.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137180

### CVE-2026-137181 — HIGH (CVSS: 7.1)

- Published: 2026-11-30T18:18:37.987
- Description: OpenFGA is an authorization and permission engine built for developers. From 1.10.3 until 1.23.0, Check and BatchCheck requests, and ListObjects and StreamedListObjects requests when --listObjects-pipeline-enabled=false, can return incorrect authorization results when the model uses relations that directly or indirectly include and, or, or but not and a server-side deadline expires before evaluation finishes. When the authorization model contains such a relation and --check-query-cache-enabled is set, cancellation of an unfinished Check by the client, a deadline, or another settled branch can also cache an incorrect result that later requests reuse. This issue is fixed in version 1.23.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137181

### CVE-2026-137182 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T18:18:38.170
- Description: Tinyauth is an authentication and authorization server. From 5.0.5 until 5.2.0, the /api/auth/nginx endpoint trusts a client-supplied X-Original-URL header when selecting application access controls in Nginx or Nginx Proxy Manager configurations that do not overwrite or remove that header. An unauthenticated attacker can reference another application's public path to bypass authentication, and a restricted authenticated user can reference an authorized application to bypass application-specific restrictions. This issue is fixed in version 5.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137182

### CVE-2026-138670 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-30T18:18:56.440
- Description: A weakness has been identified in TOTOLINK X6000R up to 9.4.0cu.1458_B20250708. The impacted element is the function setStaticDhcpRules/arp_bind of the file /usr/sbin/shttpd. Executing a manipulation of the argument ip can lead to authentication bypass using alternate channel. The attack can be launched remotely.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138670

### CVE-2023-54424 — HIGH (CVSS: 8.7)

- Published: 2026-11-30T19:17:41.513
- Description: JIESHUN JieLink+ Intelligent Terminal Operation Platform contains a SQL injection vulnerability that allows unauthenticated attackers to execute arbitrary SQL queries through the deviceId parameter of the /mobile/Remote/GetParkController endpoint. Attackers can send POST requests with crafted deviceId values using error-based techniques such as extractvalue() to extract database contents, including sensitive parking and user records. Exploitation evidence was first observed by the Shadowserver Foundation on 2024-12-05.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2023-54424

### CVE-2023-54425 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-30T19:17:42.600
- Description: Kedacom Phoenix surveillance platform streaming media server through 1R2SP8Fix5L contains an unrestricted file upload vulnerability in the /pmc-bin/upload_fcgi endpoint that allows unauthenticated attackers to write arbitrary files outside the intended upload directory. Attackers can send a multipart POST request with path traversal sequences in the uploadDir parameter and an arbitrary uploadName, such as a .php file with an image Content-Type, to place a web shell in the web root and execute arbitrary code on the server. Exploitation evidence was first observed by the Shadowserver Foundation on 2025-01-20.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2023-54425

### CVE-2026-137183 — HIGH (CVSS: 8.5)

- Published: 2026-11-30T19:17:55.470
- Description: Databasement is a self-hosted database backup management application. From 1.2.0 until 1.7.2, authenticated users with volume creation permission can supply arbitrary custom_endpoint, public_endpoint, or sts_endpoint values in an S3 volume configuration. StoreS3VolumeRequest checks only that these values are strings within the length limit, and Awss3Filesystem::createClient() passes an endpoint to the AWS SDK without validating the URL or host. The server can consequently contact internal services when the volume is used. For a backup using IAM role assumption, an attacker-controlled sts_endpoint can target cloud instance metadata to expose credentials and potentially compromise an AWS account, depending on the role's permissions. Version 1.7.2 blocks link-local metadata targets, but permits private and loopback endpoints.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137183

### CVE-2026-137184 — HIGH (CVSS: 7.8)

- Published: 2026-11-30T19:17:55.640
- Description: PowerShell MCP is a Model Context Protocol server for headless Windows operations. Prior to 0.5.3, the winrm_exec tool places a script containing the caller-supplied WinRM username and plaintext password in the PowerShell child process's -Command argument when explicit credentials are used. Local users or monitoring systems with access to process command lines or retained telemetry can recover the credentials. ssh_exec is not affected because it uses SSH in process. This issue is fixed in 0.5.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137184

### CVE-2026-137185 — HIGH (CVSS: 7.3)

- Published: 2026-11-30T19:17:55.780
- Description: Code Graph RAG is an AI-powered knowledge graph and retrieval system for querying, understanding, and editing multi-language codebases. In 0.0.844 and earlier, execute_shell_command in codebase_rag/tools/shell_command.py validates only the base command, not the program launched by allowlisted xargs. Its dangerous-pattern filter misses Python interpreter code using modules such as subprocess instead of importing os, allowing an unlisted interpreter to execute arbitrary code. An attacker influencing a model-issued command can execute code outside the project root as the process user after human approval in default mode, or without approval in --yolo mode. The noninteractive shell wrapper does not allow xargs. This issue is fixed in 0.0.845.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137185

### CVE-2026-137186 — HIGH (CVSS: 8.7)

- Published: 2026-11-30T19:17:55.957
- Description: pluggedin-app is a self-hostable web interface for managing Model Context Protocol servers. Prior to 4.0.0, an authenticated user adding a STDIO MCP server can supply crafted args that PackageManager.transformCommand() extracts as a package name. validateCommandArgs does not reject shell metacharacters in those arguments, and PnpmHandler.install() and UvHandler.install() interpolate the resulting package name into shell-parsed installation commands. The installation runs before the bubblewrap or firejail sandbox is applied to the launched server, allowing arbitrary operating system commands to execute on the application host and potentially expose secrets or other tenants' data. The earlier path validation did not protect these install-time shell calls. This issue is fixed in version 4.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137186

### CVE-2026-137189 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-30T19:17:56.423
- Description: Jupyter MCP Server is a Model Context Protocol server for Jupyter. Prior to 2.1.3, ManagementRouteSecurityMiddleware in jupyter_mcp_server/server.py checks request.url.hostname rather than the actual TCP peer before permitting access to /api/connect, /api/stop, and /api/healthz. Starlette derives that hostname from the client-supplied Host header, so a remote caller can supply a localhost Host value to pass the check. The server binds to all network interfaces by default. In --insecure-mcp-noauth mode, the caller can replace the active Jupyter backend configuration; in --mcp-token mode the state-changing routes still require a valid bearer token, while the health route remains reachable. This issue is fixed in 2.1.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137189

### CVE-2026-139986 — HIGH (CVSS: 7.1)

- Published: 2026-11-30T19:17:58.483
- Description: freeDiameter through 1.6.0 contains a heap-based buffer overflow vulnerability in the app_diameap extension that allows accepted Diameter peers to write past a heap allocation in identity_process(). Attackers can send a Diameter-EAP-Request carrying an EAP-Response/Identity with trailing octets beyond its EAP Length field to corrupt heap memory and crash freeDiameterd.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139986

### CVE-2026-139989 — HIGH (CVSS: 8.5)

- Published: 2026-11-30T19:17:58.953
- Description: Languagemodels 1.0.0 contains a template injection vulnerability in Config.use_hf_model that allows remote attackers to execute code by supplying a malicious Hugging Face model chat_template. Attackers who control a model repository can craft a chat_template in tokenizer_config.json that reaches the os module through the unsandboxed jinja2 environment, running commands with the victim process privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139989

### CVE-2026-139990 — HIGH (CVSS: 8.7)

- Published: 2026-11-30T19:17:59.113
- Description: GLPI 11.0.0 before 11.0.9 contains an unauthenticated sql injection vulnerability in the planning availability check via the begin and end parameters. Attackers can send genical and checkavailability parameters to front/planning.php, bypassing authentication, and inject time-based blind SQL to extract database contents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139990

### CVE-2026-66024 — HIGH (CVSS: 8.3)

- Published: 2026-11-30T19:17:59.317
- Description: Chatwoot before 4.17.0 contains a server-side request forgery vulnerability that allows unauthenticated attackers to make the server issue HTTP requests to arbitrary hosts by exploiting missing Twilio request signature validation on the /twilio/callback endpoint. Attackers who know a channel's AccountSid and phone number can post a forged inbound message with an attacker-controlled MediaUrl0 value, causing the server to download the resource with the channel's Twilio credentials attached as HTTP Basic auth, enabling access to internal services, cloud metadata endpoints, and theft of Twilio credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-66024

### CVE-2026-116770 — CRITICAL (CVSS: 9.0)

- Published: 2026-11-30T20:17:45.170
- Description: The Host Group Updater, a standalone tool available with Secure Access prior to 14.10, has a security vulnerability that discloses protected information. An adversary in a privileged position can use this to impact the Secure Access system. This tool is EOL, Absolute has not released a new version to address this vulnerability. Customers with the Host Group Updater tool installed should update to server 14.10 or later where the tool’s functionality is integrated into the server console and then uninstall the tool.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116770

### CVE-2026-125628 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T20:17:45.840
- Description: A **type confusion** has been found in the ldapsrv_do_call() function in ldap_backend.c of the LDAP server in the **Samba** package. The function reads an extended response as an extended request while checking a connection that has not authenticated. A network attacker or user sends an extended response as the first LDAP message. The process that accepted the connection also serves other LDAP clients. That process exits, which disconnects those clients, and the directory starts a replacement process. Sending the message again crashes the replacement, and each further crash waits longer before the next replacement starts, so repeating the message keeps the LDAP service from staying available.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125628

### CVE-2026-140033 — HIGH (CVSS: 8.6)

- Published: 2026-11-30T20:17:56.900
- Description: Shift Crypto BitBox02 firmware before 9.26.2 and bootloader before 1.2.0 contain an out-of-bounds write in hid_req() that ignores buffer size for HID SET_REPORT requests. Malicious host software can send a SET_REPORT request with wLength above 64 bytes to overwrite memory adjacent to the control buffer and corrupt device state.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140033

### CVE-2026-140037 — HIGH (CVSS: 7.1)

- Published: 2026-11-30T20:17:57.573
- Description: GPAC through 26.07.0 contains a stack-based buffer overflow in SDP_IsDynamicPayload() in src/ietf/sdp.c that allows attackers to overflow a 10-byte stack buffer via out-of-range rtpmap payload types. Attackers can supply a crafted SDP file or malicious RTSP DESCRIBE response with an oversized a=rtpmap payload type to crash GPAC, causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140037

### CVE-2026-125019 — HIGH (CVSS: 8.6)

- Published: 2026-11-30T21:17:16.797
- Description: Improper privilege management in the Admins API of Kong Gateway Enterprise and Kong AI Gateway allows a delegated, non-super-admin administrator with write access to the /admins endpoints to obtain full Admin API access when RBAC is enforced.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125019

### CVE-2026-125083 — HIGH (CVSS: 7.6)

- Published: 2026-11-30T21:17:16.973
- Description: The vault-auth plugin in Kong Gateway Enterprise and Kong AI Gateway does not escape the access token in the HashiCorp Vault KV request URL, allowing a Consumer to read older secret versions and authenticate with rotated, revoked or reassigned credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125083

### CVE-2026-125088 — HIGH (CVSS: 8.6)

- Published: 2026-11-30T21:17:17.133
- Description: Incorrect authorization in the Admins API of Kong Gateway Enterprise and Kong AI Gateway allows a workspace-scoped administrator to modify administrator accounts outside its workspace via wildcard scoping, obtaining access to configuration in every workspace.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125088
