# Critical Vulnerability Watch

Generated: 2026-12-18 10:42 UTC
Records included: 60

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-113701 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T12:19:55.793
- Description: A path traversal vulnerability in the administrative payload upload could allow an attacker with administrator credentials to write or delete files outside the intended directory. The upload paths were resolved before the command was authorized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113701

### CVE-2026-118236 — HIGH (CVSS: 8.1)

- Published: 2026-12-11T12:19:56.070
- Description: The Rencontre – Dating Site plugin for WordPress is vulnerable to Authentication Bypass via CBC Bitflipping in all versions up to, and including, 3.14 The plugin's auto-login tokens encode `ID|user_login|timestamp` using AES-256-CBC and expose both the ciphertext (`rencoo`) and the IV (`rencii`) as unprotected GET parameters, with the unauthenticated `rencwidget()` handler applying no MAC or authenticated-encryption verification and never confirming that the decrypted ID matches the resolved login's actual `user_id` before calling `wp_set_auth_cookie()`. This makes it possible for authenticated attackers, with Subscriber-level access and above, to flip the IV bytes in `rencii` that correspond to the encoded user ID field — redirecting decryption to any target user ID while the ciphertext and its embedded login name remain valid — and thereby obtain a WordPress authentication cookie for an arbitrary user, including administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118236

### CVE-2026-126983 — HIGH (CVSS: 7.4)

- Published: 2026-12-11T12:19:56.450
- Description: A **nonce reuse** flaw has been found in the smb2_signing_calc_signature() function in libcli/smb/smb2_signing.c of SMB3 signing in the **Samba** package. AES-128-GMAC builds its signature nonce from the SMB message id. Those ids are unique on one connection and start again when the session is bound to another connection, while the binding exchange stays on the existing session's signing key. The server also signs the error reply to a session-setup request that carries an invalid signature, using the signing key of the session named in the request and the message id from that request. A network attacker or user who can intercept the traffic can collect two signatures under the same key and nonce, then forge signed requests and responses for that session. The attacker can read the files available to that user, which discloses those files, and can change them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126983

### CVE-2026-127338 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T12:19:56.650
- Description: The Tutor LMS Pro plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.2.0 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The deserialization sink is only reached when an administrator runs the Tools → Export action with the "Keep user data" option enabled on a course that contains the attacker's submission, meaning the attacker cannot trigger the vulnerable code path unilaterally. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127338

### CVE-2026-129325 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T12:19:56.823
- Description: The Essential Real Estate plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'property_title' parameter in all versions up to, and including, 5.3.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Although the submission form checks for the ere_customer role, unauthenticated attackers can self-register as an ere_customer via the plugin's nopriv ere_register_ajax endpoint, making this vulnerability effectively exploitable without any prior account. Exploitation by unauthenticated attackers requires that the plugin's own registration page ([ere_register] / [ere_account]) is available — the Setup Wizard places it by default on activation. The register_ajax handler creates accounts with ere_customer role directly. On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129325

### CVE-2026-12603 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T12:19:57.000
- Description: In Eclipse Implementation of JAXB versions before 4.0.8 and using Java 8-23, it is possible to supply a XML with many nested elements which cause that the recursive traversal exhausts the JVM thread stack, throwing StackOverflowError and crashing the processing thread.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12603

### CVE-2026-132225 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T12:19:57.133
- Description: CAPEv2 contains a path traversal vulnerability in the yara_uploader API endpoint. When the YARA uploader feature is enabled, the endpoint uses unsanitized family metadata from an uploaded YARA rule to construct the destination file path. A remote attacker can exploit this vulnerability to write or overwrite .yar files outside the intended upload directory, including directories used by the YARA detection engine. This can allow persistent injection or overwriting of YARA rules, bypass malware detection, create false positives, or cause denial of service.




The yara_uploader feature is disabled by default (enabled = no). When enabled, its default authentication configuration (auth_only = no) allows exploitation without authentication. When authentication is enforced, exploitation may require a low-privileged authenticated user, provided that user can access the affected endpoint.




Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only commit 5eead011d was tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132225

### CVE-2026-132226 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-11T12:19:57.297
- Description: CAPEv2 contains a path traversal vulnerability in the third-party download services submission path. The service does not sanitize the user-supplied filename option before building the destination file path. An unauthenticated remote attacker can upload a sample and submit a download request with a malicious filename to write the sample to an arbitrary writable path, including directories that are automatically imported by the module loader at service startup. Once the service restarts, the planted module is imported and its code is executed on the host as the "cape" user, resulting in remote code execution.


When authentication is enabled, exploitation may require a low-privileged authenticated user with access to the affected functionality.



Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only commits 5eead011d and 899e96c7 were tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132226

### CVE-2026-141081 — HIGH (CVSS: 8.8)

- Published: 2026-12-11T12:19:57.437
- Description: Deserialization of Untrusted Data vulnerability in PluginEver Serial Numbers for WooCommerce – License Manager wc-serial-numbers allows Object Injection.This issue affects Serial Numbers for WooCommerce – License Manager: from n/a before 2.4.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141081

### CVE-2026-141170 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-11T12:19:57.607
- Description: Server-side template injection in the FreeMarker-based
e-mail rendering of Magnolia DX Core and Magnolia CMS Community Edition allows
an unauthenticated remote attacker to execute arbitrary code on the server by
submitting crafted input through public forms or the public user registration
function. This issue affects Magnolia 6.2 before 6.2.78-sp1, 6.3 before
6.3.28-sp1 and 6.4 before 6.4.11-sp1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141170

### CVE-2026-143984 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-11T12:19:57.757
- Description: Deserialization of Untrusted Data vulnerability in add-ons.org PDF for WPForms pdf-for-wpforms allows Object Injection.This issue affects PDF for WPForms: from n/a before 7.2.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143984

### CVE-2026-144041 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-11T12:19:57.927
- Description: Deserialization of Untrusted Data vulnerability in QuantumCloud Conversational Forms for ChatBot conversational-forms allows Object Injection.This issue affects Conversational Forms for ChatBot: from n/a before 1.5.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144041

### CVE-2026-148133 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T12:19:58.377
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in FluxPress Easy Optimizer – PageSpeed, Cache &amp; Core Web Vitals (Unused CSS, Delay JS, Lazy Load) easy-optimizer allows Stored XSS.This issue affects Easy Optimizer – PageSpeed, Cache &amp; Core Web Vitals (Unused CSS, Delay JS, Lazy Load): from n/a before 2.9.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148133

### CVE-2026-116547 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T13:17:45.863
- Description: The NEX-Forms – Ultimate Forms Plugin for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'page' parameter in all versions up to, and including, 9.3.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload must satisfy the file-extension branch check in print_record_table (e.g., by including a comma and a recognized extension such as '.pdf') to activate the vulnerable file-link rendering path where the raw stored value is interpolated into the href attribute without escaping.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116547

### CVE-2026-133326 — HIGH (CVSS: 7.5)

- Published: 2026-12-11T13:17:47.540
- Description: fastify is a fast and low overhead web framework for Node.js. In versions 5.0.0 through 5.12.8, when an async hook rejects a request by sending a response, such as an authentication hook returning a 401, and a later async hook that performs I/O still holds the response, fastify treats the reply as sent as soon as the client disconnects, even though nothing was written, and continues the request lifecycle so the protected route handler runs. An unauthenticated attacker can make a protected handler perform its side effects, such as deleting or writing data, by sending a request and closing the connection immediately, without receiving any response. The end-of-life 4.x line is also affected and does not receive a fix. The issue is fixed in fastify 5.12.9, and users should upgrade to 5.12.9 or later. As a workaround, avoid async onSend or preSerialization hooks and other I/O that hold the response on routes guarded by an async authentication hook, or re-check the authorization decision inside the route handler.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133326

### CVE-2026-135218 — HIGH (CVSS: 7.5)

- Published: 2026-12-11T13:17:47.883
- Description: fastify is a fast and low overhead web framework for Node.js. In versions 5.0.0 through 5.12.8, fastify keeps every received request body chunk in memory until the body is complete, while bodyLimit only counts bytes and not chunks, so a client that sends a body in very small pieces, for example one byte per chunk with chunked transfer encoding, makes the server retain about 200 times the body size for bodies under the default 1 MiB limit, and about 30 times in versions before 5.12.6. Because requestTimeout and connectionTimeout default to 0, the client can keep these bodies pending indefinitely, so a few unauthenticated connections to any route that accepts a body can exhaust the heap and crash the process. The issue is fixed in fastify 5.12.9, and users should upgrade to 5.12.9 or later. As a workaround, set requestTimeout or connectionTimeout to a nonzero value and lower bodyLimit where large bodies are not needed, or run behind a reverse proxy that buffers the request body before forwarding it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135218

### CVE-2026-141082 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-11T13:17:49.793
- Description: Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This issue affects AutomatorWP: from n/a before 6.1.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141082

### CVE-2026-144046 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T13:17:51.350
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dylan Kuhn  Geo Mashup geo-mashup allows Reflected XSS.This issue affects  Geo Mashup: from n/a before 1.13.28.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144046

### CVE-2026-147299 — HIGH (CVSS: 8.8)

- Published: 2026-12-11T13:17:52.493
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Stéphane Bouey Falang multilanguage falang allows Cross Site Request Forgery.This issue affects Falang multilanguage: from n/a before 1.4.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147299

### CVE-2026-148132 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T13:17:59.763
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in JS Morisset WPSSO Core wpsso allows Reflected XSS.This issue affects WPSSO Core: from n/a before 22.8.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148132

### CVE-2026-120972 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T15:19:07.577
- Description: A **missing check** of the session user during SMB reauthentication has been found in the smbd_smb2_reauth_generic_return() function in smb2_sesssetup.c of the SMB file server in the **Samba** package. This occurs because reauthentication keeps the session the first client opened and assigns that session to the user from the new login. A network attacker can open an anonymous session on the file server without an account. The victim has to connect to an SMB or HTTP server that the attacker controls. While that connection is still in progress, the attacker forwards the victim's NTLM login to the file server and submits it as a reauthentication of the session the attacker already opened, without learning the victim's password. The attacker can also do this with Kerberos login that the victim client produces for this file server, and the attacker can submit that login in the same reauthentication. The server then treats the attacker's session as the victim, including when the victim is an administrator. The attacker can read, change, create, and delete that victim's files. When the attacker has victim's domain administrator login, the attacker can also disconnect the other clients of the file server. Those clients can connect again. The attacker cannot stop the file server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120972

### CVE-2026-137331 — HIGH (CVSS: 8.8)

- Published: 2026-12-11T15:19:08.103
- Description: vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a type juggling vulnerability in validateDelete() that allows unauthenticated guests to bypass delete permission checks. Attackers can send a nodeid with an appended letter to content delete AJAX API methods using the guest security token, permanently deleting any post, private message, or channel.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137331

### CVE-2026-143989 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-11T15:19:08.730
- Description: Incorrect Privilege Assignment vulnerability in Jonathan Daggerhart OpenID Connect Generic Client daggerhart-openid-connect-generic allows Privilege Escalation.This issue affects OpenID Connect Generic Client: from n/a before 3.11.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143989

### CVE-2026-147820 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T15:19:09.570
- Description: chibisafe from 6.3.0 prior to 7.0.0 contains a missing authorization vulnerability in the bulk file delete endpoint that allows authenticated users to delete files belonging to other users. The POST /api/files/delete handler in packages/backend/src/routes/files/BulkDeleteFiles.ts removes file records matching the UUIDs supplied in the request body without restricting the deletion to files owned by the requesting user, so attackers who know a victim's file UUIDs, for example from shared file links or albums, can remove those files from the victim's account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147820

### CVE-2026-149999 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T15:19:48.093
- Description: vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a server-side request forgery vulnerability in the content_attach/uploadUrl AJAX method that allows registered users to read local files. Attackers can redirect the fetch to a file:// URL, which bypasses checks because isSiteUrl() trusts empty hosts, then download config.php through /filedata/fetch to obtain database credentials and the cookie salt.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149999

### CVE-2026-150000 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T15:19:48.293
- Description: vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a cross-site request forgery vulnerability in the Admin CP because core/admincp/global.php checks the adminhash token only for POST requests. Attackers can lure a logged-in administrator to a page that issues GET requests to cms.php do=kill or attachment.php do=confirmattachmentremove, hard-deleting channels, threads, posts, attachments and avatars.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150000

### CVE-2026-150001 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T15:19:48.480
- Description: vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a stored cross-site scripting vulnerability in video posts because getVideoFromUrl() lacks an end anchor and video_edit prints URLs unescaped. Registered users can post a YouTube link followed by HTML via /ajax/api/content_video/add, then hijack an administrator's session to import a PHP product that executes OS commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150001

### CVE-2026-22667 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T15:19:48.860
- Description: Iocharger firmware before 20261027 contains an unauthenticated OS command injection vulnerability in the Bluetooth LE user registration handler on factory-default chargers. Attackers within Bluetooth range can register with crafted account details to execute commands as root and steal OCPP backend credentials to impersonate the charger.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-22667

### CVE-2026-22668 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T15:19:49.037
- Description: Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run commands as root via an exposed remote management function. Attackers within range can register the first administrator account on factory-default chargers, then send shell commands to the configuration characteristic for root execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-22668

### CVE-2026-22669 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T15:19:49.220
- Description: Iocharger firmware before 20261027 contains an OS command injection vulnerability in a Bluetooth LE transaction record management command that incorporates a user-supplied filename into a shell command. Attackers within Bluetooth range can register as the first administrator on factory-default chargers and inject crafted filenames to execute commands as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-22669

### CVE-2026-22670 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T15:19:49.380
- Description: Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run code as root by uploading unsigned update archives. Attackers within Bluetooth range can register as the first administrator on factory-default chargers, then upload archives whose bundled update script executes without signature or integrity checks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-22670

### CVE-2026-22671 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T15:19:49.550
- Description: Iocharger firmware before 20261027 contains a path traversal vulnerability that allows authenticated Bluetooth users to write arbitrary files by supplying crafted upload filenames. Attackers within Bluetooth range can register as administrator on factory-default chargers, then overwrite scripts or binaries to execute commands or render the device inoperable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-22671

### CVE-2026-35017 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T15:19:49.720
- Description: Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows authenticated users to execute commands as root by submitting crafted input to the embedded web management interface. Attackers near the charger can connect through the default-enabled Wi-Fi hotspot and inject shell commands to fully compromise the charger.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-35017

### CVE-2026-56105 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-11T15:19:50.033
- Description: Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows a malicious OCPP backend to execute root commands via vendor-specific DataTransfer requests. Attackers who redirect the charger, intercept non-TLS connections, or compromise the Central System can run shell commands as root on every connected charger.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-56105

### CVE-2026-56106 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T15:19:50.220
- Description: Iocharger firmware before 20261027 contains a missing authentication vulnerability in the ctrl202 driver board control service, which accepts checksum-only UDP messages on all interfaces. Attackers on the charger network or default Wi-Fi hotspot can broadcast packets to start or stop charging, unlock cables, clear critical faults, and reboot chargers, creating safety risks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-56106

### CVE-2026-56107 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T15:19:50.417
- Description: Iocharger firmware before 20261027 contains a missing authentication vulnerability that allows unauthenticated network attackers to enable the ctrl202 manufacturing test mode via a crafted UDP message. Attackers on the charger network or default Wi-Fi hotspot can control power relays, protective earth, cable lock, Control Pilot, and energy meter values, endangering vehicles and users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-56107

### CVE-2026-105819 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T17:20:28.117
- Description: Sunhillo Sureline devices ship with a hard-coded secret used to compute the expected response to a challenge in the text-based technical support menu. Because the secret is a single static value identical across all firmware builds and devices, any user who can reach the menu, regardless of permission level, can compute the required response string and break out to an interactive shell running as root. This menu can be accessed through SSH, telnet, or serial console.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105819

### CVE-2026-119676 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T17:20:32.540
- Description: An attacker can execute arbitrary commands as root by placing a malicious configuration file on the target device. The file can be placed either by uploading a malicious XML file through the web management application, or by tricking an operator into importing a malicious configuration file. The attacker achieves arbitrary command execution as root the next time the primary process daemon starts after the configuration file is loaded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119676

### CVE-2026-121840 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-11T17:20:33.157
- Description: A flaw was found in the Quarkus HTTP security component, which is used to manage access controls for web applications. The issue occurs when the system incorrectly merges different security policies for the same web path, causing it to ignore required authentication rules in favor of public access rules. An unauthenticated attacker could exploit this to bypass security protections and access restricted parts of the application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121840

### CVE-2026-121844 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-11T17:20:33.433
- Description: A flaw was found in the Quarkus HTTP security component, which is used to protect web applications and services. The issue occurs because the security layer and the web router handle special characters in web addresses differently. An attacker can use specially crafted addresses with encoded slashes and matrix parameters to trick the security system into allowing access to protected parts of the application without authentication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121844

### CVE-2026-125935 — HIGH (CVSS: 8.4)

- Published: 2026-12-11T17:20:34.130
- Description: In Sungrow Logger1000A, an attacker with access to affected management interfaces may be able to authenticate using publicly known credentials and gain unauthorized access to the device.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125935

### CVE-2026-146866 — HIGH (CVSS: 7.5)

- Published: 2026-12-11T17:20:40.120
- Description: In the Apache Airflow FAB auth manager, logout did not end the server-side session. Anyone holding a copy of a user's session cookie could keep using it after logout to obtain new API tokens for that user. Users are advised to upgrade apache-airflow-providers-fab to 3.12.0 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146866

### CVE-2026-149052 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-11T17:20:42.317
- Description: The Google provider's BigQueryToMySqlOperator rendered its dataset_id and table_id template fields twice. When a Dag passes a value a user controls (a Dag param, the Dag run conf, or an upstream task's output) into one of these fields, a user who can trigger that Dag can run code on the worker and read the credentials of any connection. Users are advised to upgrade apache-airflow-providers-google to 23.1.0 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149052

### CVE-2026-150002 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T17:20:45.340
- Description: Tinyhttp @tinyhttp/send before 2.2.13 contains an uncaught exception vulnerability in sendFile() that allows unauthenticated remote attackers to crash the Node.js server process. Attackers can request a directory name such as '.' through res.sendFile(), triggering an unhandled EISDIR stream error that terminates the process and denies service to all clients.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150002

### CVE-2026-150005 — HIGH (CVSS: 8.5)

- Published: 2026-12-11T17:20:46.007
- Description: ITK itk-ioscanco 1.0.1 before 1.0.3 contains a heap-based buffer overflow in AIMHeaderIO::ReadHeader() that copies an unchecked m_ImgStructSize length from the AIM pre-header into fixed-size structures. Attackers can supply a crafted Scanco .aim file opened via itk::ImageFileReader or itk.imread to write controlled bytes past the allocation, corrupting the heap and crashing the application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150005

### CVE-2026-150006 — HIGH (CVSS: 8.6)

- Published: 2026-12-11T17:20:46.200
- Description: Webmin 2.003 before 2.660 contains an incorrect permission assignment vulnerability in syslog/save_log.cgi that allows System Logs module users to change any file's owner and mode as root. Attackers can save a log with a file destination pointing to files like /etc/shadow, applying mode 01204 before ACL checks run, exposing or altering system files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150006

### CVE-2026-150007 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T17:20:46.400
- Description: Open5GS through 2.8.0 contains a use-after-free vulnerability in the AMF that allows an SBI network function peer to corrupt memory by answering a request after session removal. A malicious or delayed SMF reply to an nsmf-pdusession request triggers ogs_sbi_xact_remove() on a stale sbi_object pointer, writing into freed session memory and terminating the AMF.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150007

### CVE-2026-150008 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T17:20:46.637
- Description: Open5GS through 2.8.0 contains a use-after-free vulnerability in the PCF that allows SBI network function peers to corrupt PCF memory by answering requests after session removal. A UDR peer delaying nudr-dr sm-data replies past pcf_sess_remove() triggers an 8-byte write into freed session memory, corrupting transaction lists and terminating the PCF.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150008

### CVE-2026-150128 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T17:20:47.057
- Description: Open5GS through 2.8.0 contains a use-after-free vulnerability in the UDM that allows a network function peer on the SBI to corrupt memory by answering a request after session removal. A UDR peer delaying its nudr-dr smf-registrations reply triggers an 8-byte write into freed session memory via ogs_sbi_xact_remove(), corrupting reused transaction lists and terminating the UDM.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150128

### CVE-2026-150129 — HIGH (CVSS: 8.2)

- Published: 2026-12-11T17:20:47.250
- Description: faye-websocket 0.11.0 before 0.13.1 contains an improper certificate validation vulnerability in Faye::WebSocket::Client that sends the WebSocket handshake before verifying the server's TLS certificate. Attackers who route a client's wss: connection to a server they control can capture credentials or secrets in custom request headers before the certificate is rejected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150129

### CVE-2026-150135 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T17:20:48.707
- Description: Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticated remote attackers to crash the log server. Attackers can send an AlertMessage followed by two AcceptMessages, or an AcceptMessage and RejectMessage, on one connection to trigger strdup on a NULL iolog_path, stopping central sudo log collection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150135

### CVE-2026-150136 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T17:20:48.927
- Description: libnetconf2 3.5.1 through 4.6.4 contains an access of uninitialized pointer vulnerability in build_module_info_yl() that leaves features and submodules pointers of an added nc-notifications entry holding stale heap contents. Malicious NETCONF servers can advertise the notification capability while omitting notifications modules from yang-library data, causing free_module_info() to free stale pointers and crash connecting clients during session setup.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150136

### CVE-2026-150137 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T17:20:49.107
- Description: CESNET libnetconf2 2.0.1 through 4.6.4 contains a type confusion vulnerability in nc_server_recv_hello_io() and nc_client_recv_hello_io() that allows heap out-of-bounds reads by never validating the hello root element. Authenticated SSH clients can send a known data tree such as yang-library on the netconf subsystem to crash the server, and malicious servers can crash connecting clients.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150137

### CVE-2026-150203 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T17:20:49.470
- Description: Avo before 3.35.7 and 4.0.0.beta.1 before 4.5.11 contains an uncontrolled resource consumption vulnerability that allows authenticated users to exhaust server resources via an unbounded per_page parameter. Attackers can request resource index or association tables with huge per_page values, persisted in cookie or session, forcing full-table rendering that exhausts memory or request time.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150203

### CVE-2026-150204 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T17:20:49.663
- Description: Cyberduck through 9.6.0 contains an XML external entity injection vulnerability in SaxPropFindResponseHandler getMultistatus() that allows malicious servers to read local files by returning crafted PROPFIND responses. Attackers operating a malicious WebDAV, Nextcloud, or ownCloud server can embed external entities that, when a victim lists a folder, exfiltrate client files and trigger requests to internal addresses.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150204

### CVE-2026-150205 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T17:20:49.860
- Description: Tinyhttp @tinyhttp/res before 2.3.3 and @tinyhttp/app before 3.0.19 contain a path traversal vulnerability in res.download() because path.resolve() runs before the sendFile() '..' check. Unauthenticated remote attackers can supply '../' or '%2e%2e%2f' sequences in request values concatenated into download() paths to read arbitrary server-readable files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150205

### CVE-2026-150206 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T17:20:50.100
- Description: Seafile Seafevents through 13.0.32 and 14.0.0 through 14.0.12 contains an SQL injection vulnerability in create_fileuuidmap_by_uuid() that allows authenticated users to read arbitrary database values via crafted Markdown filenames. Attackers owning a legacy wiki can upload a file named with a quote and subquery, trigger /api/v2.1/convert-wiki/, then read administrator API tokens through /api/v2.1/smart-links/ for account takeover.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150206

### CVE-2026-150207 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T17:20:50.293
- Description: Strawberry GraphQL 0.78.0 before 0.343.3 contains an inefficient algorithmic complexity vulnerability in the QueryDepthLimiter and MaxAliasesLimiter extensions that re-walk fragment bodies on every spread without caching. Unauthenticated attackers can send a small query of chained fragments each spreading the next twice, doubling validation work per level and blocking the event loop.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150207

### CVE-2026-150208 — HIGH (CVSS: 8.8)

- Published: 2026-12-11T17:20:50.487
- Description: NASA-AMMOS BSL main-branch commits 40d6ee6 before 8fab038 contain a heap out-of-bounds write vulnerability in BSLX_CoseSc_ExtractIV() that allows unauthenticated remote attackers to corrupt heap memory. Attackers can send a BPv7 bundle with a crafted Bundle Confidentiality Block whose COSE Partial IV exceeds 12 bytes, causing an underflow that writes attacker-chosen bytes before the IV buffer and crashes the bundle protocol agent.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150208

### CVE-2026-150264 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T17:20:52.050
- Description: OpenSpout 3.4.0 before 5.15.5 contains a memory allocation with excessive size value vulnerability in the ODS reader's RowIterator that allows attackers to exhaust memory by supplying unbounded table:number-columns-repeated values. Attackers can submit a small crafted .ods file with a cell repeated billions of times, forcing billions of array allocations that crash the PHP process and deny service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150264
