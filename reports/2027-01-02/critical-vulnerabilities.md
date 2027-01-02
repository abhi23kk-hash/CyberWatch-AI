# Critical Vulnerability Watch

Generated: 2027-01-02 11:40 UTC
Records included: 54

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-160189 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-26T12:18:30.337
- Description: Improper verification of cryptographic signature vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160189

### CVE-2026-160190 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-26T12:18:31.133
- Description: Missing authentication for critical function vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160190

### CVE-2026-160191 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-26T12:18:31.300
- Description: Use of hard-coded cryptographic key vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160191

### CVE-2026-159325 — HIGH (CVSS: 8.8)

- Published: 2026-12-26T13:18:00.900
- Description: Cross-Site Request Forgery (CSRF) vulnerability in BdThemes Smart Admin Assistant smart-admin-assistant allows Cross Site Request Forgery.This issue affects Smart Admin Assistant: from n/a before 2.4.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159325

### CVE-2026-160203 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T13:18:01.853
- Description: The Indie Stone Project Zomboid before Build 42.23 contains a path traversal vulnerability in ServerSettings.saveSpawnPointsFile that allows malicious Lua mods to write files outside the server settings folder. Attackers can supply a ../ relative path and newline-injected profession names to write attacker-controlled lines into the Windows Startup folder, achieving code execution outside the Lua sandbox.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160203

### CVE-2026-160204 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T13:18:02.060
- Description: Muse Group MuseHub for Windows before 3.4.0 (2335) contains a local privilege escalation vulnerability in MuseHubUpdaterService via an unauthenticated named pipe. Low-privileged attackers can send UpdateMuseHub requests specifying a signed Muse Group executable beside a malicious DLL, achieving DLL hijacking that runs code as NT AUTHORITY\SYSTEM.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160204

### CVE-2026-160205 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T13:18:02.250
- Description: dots.ocr through commit 36d7248 contains a code injection vulnerability in demo/demo_gradio_batch.py that allows unauthenticated attackers to run Python via the advanced script panel passed to exec(). Attackers reaching the 0.0.0.0-bound Gradio demo can abuse the exposed Path class and object introspection to escape _safe_builtins() and execute code as the demo user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160205

### CVE-2023-54430 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-26T14:19:05.240
- Description: eventsource 1.0.0 before 2.0.3 contains an improper certificate validation vulnerability in the EventSource constructor that disables TLS verification when eventSourceInitDict omits rejectUnauthorized. Network-positioned attackers can impersonate the event stream server with any certificate to read credentials in request headers and inject forged events.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2023-54430

### CVE-2026-160206 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T14:19:06.880
- Description: Kener 4.0.23 before 4.3.2 contains an incorrect authorization vulnerability that allows users with users.write permission to change any user's password or roles via the manualUpdate dashboard API action. Attackers holding the built-in editor role can set the owner's password or assign themselves the admin role to take full control of the instance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160206

### CVE-2026-160207 — HIGH (CVSS: 8.4)

- Published: 2026-12-26T14:19:07.087
- Description: Jarvis Registry asc0.3.0 before asc0.6.0 contains a path traversal vulnerability in http_json_proxy() that appends unnormalised http_json_path values to agent base URLs. Authenticated users with a2a-proxy-ops scope can send percent-encoded ../ segments to reach other Foundry projects or AgentCore runtimes using federation credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160207

### CVE-2026-160211 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T14:19:07.883
- Description: Engine.IO before 3.6.3 and 4.0.0 through 6.6.13 contains an uncaught exception vulnerability in Server.handleUpgrade() because no error listener is attached during asynchronous upgrade verification. Remote unauthenticated attackers can send a WebSocket upgrade request and reset the connection during asynchronous middlewares or allowRequest to crash the Node.js process for all clients.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160211

### CVE-2026-160212 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-26T14:19:08.103
- Description: MySqlConnector 2.4.0 before 3.1.0 contains an improper certificate validation vulnerability in ServerSession that accepts any TLS certificate before authentication with SslMode=VerifyCA or VerifyFull. Network-positioned attackers can present any certificate, relay the server scramble and replay the client response to obtain authenticated database sessions as the application's account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160212

### CVE-2026-160214 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T14:19:08.603
- Description: @inverz/shield 0.3.0 before 0.4.2 contains an inefficient algorithmic complexity vulnerability in setNested() in src/body.js that allows remote unauthenticated attackers to cause denial of service via repeated array keys. Attackers can send an application/x-www-form-urlencoded body of about 200 KB with repeated a[]= pairs to block the Node.js event loop for seconds per request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160214

### CVE-2026-160219 — HIGH (CVSS: 8.3)

- Published: 2026-12-26T14:19:09.620
- Description: ScadaBR through 1.2.0 contains a server-side request forgery vulnerability that allows any authenticated user to make the server issue HTTP GET requests by supplying a url to testHttpRetrieverValueParams() or testHttpRetrieverTimeParams() in DataSourceEditDwr. Non-admin users without data source permissions can target loopback, internal network, or cloud metadata addresses and read response content through the regex capture group returned by testHttpRetrieverValueParams().
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160219

### CVE-2026-160220 — HIGH (CVSS: 7.7)

- Published: 2026-12-26T14:19:09.830
- Description: Jaal before 0.2.0 contains a code injection vulnerability that allows remote attackers to execute code by passing dashboard filter text from _callback_filter_nodes() and _callback_filter_edges() to pandas DataFrame.query(). Attackers can lure a user to a malicious page, use DNS rebinding against the unauthenticated Dash server, and post filter expressions to /_dash-update-component to run commands as the user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160220

### CVE-2026-160221 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T14:19:10.040
- Description: mdfreader through 4.8.1 contains a code injection vulnerability that allows attackers to execute Python by embedding malicious conversion formulas in MDF files. Formula text in crafted MDF3 or MDF4 files reaches sympy parse_expr() and lambdify() via _formula_conversion(), executing code as the user when opened with mdfreader.Mdf().
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160221

### CVE-2026-160222 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T14:19:10.240
- Description: Kotori through 0.29.1 contains an eval injection vulnerability in get_timedelta() that allows unauthenticated attackers to execute Python by supplying non-date from or to query parameters. Attackers can send crafted values to the HTTP export data endpoint, or the PNG plot theme parameter, to run arbitrary Python as the Kotori service user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160222

### CVE-2026-160224 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T14:19:10.623
- Description: AeroSandbox before 4.3.0 contains a deserialization of untrusted data vulnerability in load() in aerosandbox/common.py that passes .asb files to dill.load() without checks. Attackers can supply a crafted .asb design file for airplanes, wings or airfoils to execute code as the user when loaded with aerosandbox.load().
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160224

### CVE-2026-160225 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T14:19:10.813
- Description: NDlib 6.0.0 through 6.0.1 contains a code injection vulnerability in _safe_eval() that allows attackers to escape an emptied __builtins__ sandbox via attribute traversal. Attackers can supply crafted NDQL experiment files whose WHEN or UPDATE expressions bypass sanitization in ExperimentParser to execute commands as the user running them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160225

### CVE-2026-160226 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T14:19:11.020
- Description: pyOpenRiverCam through 0.9.10 contains an eval injection vulnerability in the ORCBase xarray accessor in pyorc/api/orcbase.py that passes the camera_shape dataset attribute to eval() with full builtins. Attackers can supply a crafted velocimetry or transect NetCDF result file to execute arbitrary Python when the file is reopened and its camera configuration is accessed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160226

### CVE-2026-160227 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T14:19:11.210
- Description: PGYER CodeFever before commit 21078db contains an improper restriction of excessive authentication attempts vulnerability in the resetPassword() action of application/controllers/user.php. Unauthenticated attackers knowing an account email can brute-force weak TOTP reset codes, which are multiples of 4 across 21 time steps, to reset passwords and take over accounts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160227

### CVE-2026-160230 — HIGH (CVSS: 8.6)

- Published: 2026-12-26T14:19:11.807
- Description: Schmitech ORBIT 2.3.1 before 2.3.7 contains an SQL injection vulnerability in QASSQLRetriever that allows authenticated operator users to inject SQL through an unvalidated adapter config.table value. Attackers can import a SQLite retriever adapter targeting ORBIT's own database and read subquery results from errors in /admin/logs/tail to steal admin session tokens and escalate privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160230

### CVE-2026-160231 — HIGH (CVSS: 8.8)

- Published: 2026-12-26T14:19:12.130
- Description: Ryot 7.4.0 before 10.7.1 contains an incorrect authorization vulnerability that treats public profile and shared access link sessions as the account owner's session. Attackers can query userIntegrations, userNotificationPlatforms and userAccessLinks via GraphQL to read credentials, notification destinations and access links, and generate API tokens.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160231

### CVE-2026-160235 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T14:19:12.953
- Description: Ycode 1.8.0 before 1.43.0 contains an authentication bypass vulnerability in verifyApiAuth() in proxy.ts that fails open when getSupabaseEnvConfig() returns null. Unauthenticated attackers can call protected /ycode/api/* routes on direct-connection configured instances to mint API keys, publish content, upload files, and take over the site builder.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160235

### CVE-2026-160237 — HIGH (CVSS: 8.8)

- Published: 2026-12-26T14:19:13.347
- Description: PwnDrop through 1.0.1 contains a missing authorization vulnerability in Server.ServeHTTP() that routes requests with a Translate: f header or WebDAV User-Agent to the WebDAV handler without the secret cookie check. Unauthenticated attackers who know a hosted file's download URL can send a WebDAV PUT request that opens the payload with O_TRUNC, truncating it to zero bytes for later downloads.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160237

### CVE-2026-160238 — HIGH (CVSS: 7.7)

- Published: 2026-12-26T14:19:13.623
- Description: fused-render before 0.9.62 contains an origin validation error in its local server that allows remote attackers to execute commands because it never validates the Host header. Attackers can lure users to a web page that uses DNS rebinding and the X-Fused header to create pty sessions via POST /api/terminal and execute commands as the user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160238

### CVE-2026-160239 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T14:19:13.840
- Description: rustguac 0.2.0 before 1.15.5 contains a privilege escalation vulnerability in the create_my_token handler that lets capped API token holders bypass max_role limits. Attackers can omit max_role and expires_at to mint a non-expiring token with the owner's full permissions, gaining full gateway control when the owner is an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160239

### CVE-2026-160240 — HIGH (CVSS: 8.6)

- Published: 2026-12-26T14:19:14.430
- Description: rustguac 1.14.0 before 1.15.5 contains an incorrect authorization vulnerability in the admin_create_user_token handler that allows users with admin.users permission to mint administrator tokens. Attackers can create an uncapped API token for an administrator account and assign themselves the admin role, with audit logs attributing the change to the administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160240

### CVE-2026-118506 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-26T16:19:26.013
- Description: MIME::Lite versions before 3.039 for Perl allow text in a message part to add MIME parts via a predictable multipart boundary.

MIME::Lite is a low-calorie MIME generator.

gen_boundary builds the boundary from the time in seconds, the process id and a counter, so each message from a process that sends several reveals the boundaries of the next ones. A text/plain part with no Encoding is written unencoded, and nothing checks its content for the boundary.

An attacker who supplies the text of a part, such as through a contact form, and has seen an earlier message from the application can end that part and add parts of their own, such as an HTML body or an attachment.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118506

### CVE-2026-160301 — HIGH (CVSS: 8.1)

- Published: 2026-12-26T16:19:27.297
- Description: Catalyst::Plugin::CSRFToken versions from 1.001 before 1.100 for Perl expose a stable CSRF token to a BREACH compression oracle.

Catalyst::Plugin::CSRFToken provides CSRF protection for Catalyst applications.

csrf_token generates one token per session and form ID and returns the same value on every call for that token's lifetime. When a response carrying the token also echoes attacker-controlled input and is compressed, the chosen values and the resulting compressed lengths form a BREACH oracle.

An attacker able to query it can recover the token and pass the CSRF check.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160301

### CVE-2026-155584 — HIGH (CVSS: 8.8)

- Published: 2026-12-26T17:17:21.540
- Description: Joomla Extension - stackideas.com - Unauthenticated access to administrator controllers through the AJAX endpoint in EasyDiscuss extension 1.0.0-5.0.20 - The AJAX endpoint of the site accepted calls to administrator controllers without authentication, token or permission check. Unauthenticated users can change component settings, including code that is output on public pages, and overwrite the custom CSS file of the template. The issue is fixed in version 5.0.21.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155584

### CVE-2026-155702 — HIGH (CVSS: 7.2)

- Published: 2026-12-26T17:17:22.670
- Description: Joomla Extension - stackideas.com - Arbitrary file deletion through the profile avatar in EasyDiscuss extension 1.0.0-5.0.20 - The profile form stored a submitted avatar path, and removing the profile picture deleted the referenced file without restricting the path. Registered users can delete arbitrary files of the site. The issue is fixed in version 5.0.21.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155702

### CVE-2026-156686 — HIGH (CVSS: 8.6)

- Published: 2026-12-26T17:17:23.553
- Description: Joomla Extension - joomsky.com - Resume takeover through the submitted user id in JS Jobs extension 1.0.0-1.5.9 - The resume save task accepted a submitted user id for an existing resume. Registered users can make themselves the owner of the resume of another user and read its personal data. The issue is fixed in version 1.6.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156686

### CVE-2026-156692 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T17:17:24.077
- Description: Joomla Extension - stackideas.com - Unauthenticated SQL injection in comment loading in EasyDiscuss extension 1.0.0-5.0.20 - The list of excluded comment ids of the comment loading request was inserted into the database query without sanitization. Unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 5.0.21.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156692

### CVE-2026-156694 — HIGH (CVSS: 8.6)

- Published: 2026-12-26T17:17:24.197
- Description: Joomla Extension - vcmb.fr - PHP code injection through element values in the QuickMode form editor in BreezingForms NG extension 1.0.0-6.1.4 - The save task of the QuickMode form editor stored PHP code in element values, choice lists and their translations without checking the Manage Code permission, and the code is executed when the form is displayed. Backend users who can edit forms but do not have the Manage Code permission can execute PHP code on the server. The issue is fixed in version 6.1.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156694

### CVE-2026-156695 — HIGH (CVSS: 8.2)

- Published: 2026-12-26T17:17:24.323
- Description: Joomla Extension - vcmb.fr - Unprotected storage of files uploaded through the HTML5 uploader in BreezingForms NG extension 1.0.0-6.1.4 - Files submitted through a file element with the HTML5 uploader were stored in the upload folder without the access protection that the classic upload writes. Unauthenticated users who know or guess the file name can download files submitted by other visitors. The issue is fixed in version 6.1.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156695

### CVE-2026-156699 — HIGH (CVSS: 8.8)

- Published: 2026-12-26T17:17:24.570
- Description: Joomla Extension - boldt-webservice.de - Unauthenticated modification and deletion of subscriber records in BwPostman extension 2.0.0-4.3.5 - The save and unsubscribe tasks of the frontend edit controller took the subscriber id from the request without checking that the record belongs to the requesting user. Unauthenticated users can change or delete arbitrary subscriber records. The issue is fixed in version 4.4.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156699

### CVE-2026-156685 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T18:18:58.910
- Description: Joomla Extension - joomsky.com - Missing ownership check when saving resume sections in JS Jobs extension 1.0.0-1.5.9 - The resume save task stored and removed sections of the resume id submitted with the request without an ownership check for unauthenticated users. Unauthenticated users can change and delete resume data of other users. The issue is fixed in version 1.6.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156685

### CVE-2026-156687 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T18:18:59.027
- Description: Joomla Extension - joomsky.com - SQL injection in saved job searches in JS Jobs extension 1.0.0-1.5.9 - The duration, latitude, longitude and radius values of a saved job search were inserted into the job list query without sanitization. Registered users can execute arbitrary SQL statements. The issue is fixed in version 1.6.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156687

### CVE-2026-156691 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-26T18:18:59.147
- Description: Joomla Extension - joomsky.com - Unauthenticated SQL injection in custom job field filters on PHP below 8.1 in JS Jobs extension 1.0.0-1.5.9 - Values of checkbox and multi-select custom job fields were inserted into the job list query with HTML escaping only, which does not escape single quotes on PHP versions below 8.1. On such sites with a published field of that type, unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 1.6.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156691

### CVE-2026-156700 — HIGH (CVSS: 8.3)

- Published: 2026-12-26T18:18:59.383
- Description: Joomla Extension - hikashop.com - Customer account takeover through the PayPal Checkout express flow in HikaShop extension 1.0.0-6.8.5 - After an express payment, the PayPal Checkout payment plugin looked up the shop customer by the e-mail address of the PayPal account and preferred a registered customer over a guest record, storing that customer in the session of the visitor. With an express button enabled, unauthenticated users who pay with a PayPal account carrying the e-mail address of a registered customer are treated as that customer for the rest of the session and can access the orders and saved addresses of that customer. The issue is fixed in version 6.8.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156700

### CVE-2026-157922 — HIGH (CVSS: 8.6)

- Published: 2026-12-26T18:18:59.620
- Description: Joomla Extension - hikashop.com - Privilege escalation to Super User through mass actions in HikaShop extension 1.0.0-6.8.5 - Mass actions did not check the permissions of the user running them or the selected user group, and the group value was used in a database query without being cast to a number. Backend users who can run mass actions can add arbitrary users, including themselves, to a Super User group or replace the groups of a Super User. The issue is fixed in version 6.8.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157922

### CVE-2026-160329 — HIGH (CVSS: 7.1)

- Published: 2026-12-26T18:19:00.053
- Description: Django-CRM through 3.1.1 contains a server-side template injection vulnerability in signature_preview() that renders user-written signature text as a Django template with request context. Authenticated managers can save signatures with template tags traversing request.user relations to read group members' password hashes and plaintext SMTP/IMAP passwords, including superusers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160329

### CVE-2026-160330 — HIGH (CVSS: 7.1)

- Published: 2026-12-26T18:19:00.237
- Description: Halo before 2.27.2 contains a path traversal vulnerability in spec.template handling that allows post authors to render uploaded attachments as Thymeleaf templates. Attackers can set spec.template to a relative path pointing at an uploaded HTML attachment, evaluating server-side expressions that expose environment and system properties to visitors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160330

### CVE-2026-160332 — HIGH (CVSS: 7.7)

- Published: 2026-12-26T18:19:00.657
- Description: Dozzle before 11.6.0 fails to validate the Host header, allowing remote attackers to reach the container exec websocket through DNS rebinding in no-authentication mode. A victim visiting a malicious page lets attackers read /api/events/stream and, with --enable-shell, run commands in containers via /api/hosts/{host}/containers/{id}/exec.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160332

### CVE-2026-160333 — HIGH (CVSS: 7.2)

- Published: 2026-12-26T18:19:00.853
- Description: Dozzle before 11.6.0 contains a cross-site request forgery vulnerability that allows remote attackers to create webhook dispatchers and notification rules by sending text/plain no-cors POSTs. Attackers can plant persistent rules exfiltrating all container logs and metadata to their server, and stop or remove containers when actions are enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160333

### CVE-2026-160349 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-26T22:18:35.183
- Description: MooX::Cmd versions before 1.002 for Perl drop empty command line arguments, so an option given an empty value takes the next argument as its value.

MooX::Cmd is an easy Moo way to build command organized CLI apps.

new_with_cmd joins @ARGV with spaces and splits the result on white space before the command classes parse their options. An empty string leaves only an extra space, so it disappears and the arguments after it move up one place. With `report --owner '' --dry_run`, the owner option is set to "--dry_run" and the dry_run flag is not set.

An attacker who can supply an empty value to an application that passes it to such a command can change the value of that option and suppress the argument that follows it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160349

### CVE-2026-160350 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-26T22:18:35.320
- Description: MooX::Cmd versions before 0.009 for Perl allow argument injection via white space in a command line argument.

MooX::Cmd is an easy Moo way to build command organized CLI apps.

new_with_cmd joins @ARGV with spaces, without quoting, and splits the result on white space before it looks for a subcommand and the command classes parse their options. A single argument that contains white space becomes several. With `report --owner 'bob --admin'`, the owner option is set to "bob" and the admin flag is set.

An attacker who can supply an argument value to an application that runs such a command can add options or select a different subcommand, even when the application passes the arguments as a list without a shell.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160350

### CVE-2026-160390 — HIGH (CVSS: 8.3)

- Published: 2026-12-26T22:18:35.457
- Description: APITable before 1.14.0-beta.1 contains a server-side request forgery vulnerability in the automation 'Send web request' action that passes user-supplied URLs to fetch() without host validation. Authenticated users, including self-registered ones, can configure robots targeting internal hosts or cloud metadata endpoints and read full responses from robot run history.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160390

### CVE-2026-160392 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T22:18:35.857
- Description: Sdcb Chats before 1.17.1.811 contains a default cryptographic key vulnerability that allows unauthenticated attackers to forge signed file links because appsettings.json ships a public placeholder ENCRYPTION_PASSWORD. Attackers can forge valid encrypted file ids for sequential files and request them via the anonymous DownloadPublic endpoint to download every uploaded or generated file.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160392

### CVE-2026-160393 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T22:18:36.070
- Description: Sdcb Chats before 1.17.1.811 contains a stored cross-site scripting vulnerability in FileController.cs that allows authenticated basic-role users to serve malicious HTML via client-supplied Content-Type. Attackers can upload an HTML file served inline without nosniff or CSP, stealing localStorage session tokens to call the API as victims including administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160393

### CVE-2026-160395 — HIGH (CVSS: 8.6)

- Published: 2026-12-26T22:18:36.457
- Description: Cronicle through 0.9.150 contains an improper link resolution vulnerability in job log handling in lib/engine.js and lib/job.js that allows users running Run as User plugins to escalate privileges via symlinks. Attackers can replace the world-writable JOB_LOG file with a symlink so the root daemon chmods any file to 777 or returns its contents through get_job_log.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160395

### CVE-2026-160396 — HIGH (CVSS: 7.3)

- Published: 2026-12-26T22:18:36.677
- Description: Charmbracelet Crush before 1.2.0 contains an argument injection vulnerability in the bash tool auto-approval logic in internal/agent/tools/safe.go that checks git grep flags before shell glob expansion. Attackers controlling a repository can commit a file whose name expands to a -O<command> option, executing commands when the agent runs auto-approved git grep without a permission prompt.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160396

### CVE-2026-160397 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T22:18:36.880
- Description: Expr before 1.18.2 contains an allocation of resources without limits vulnerability in the toJSON, string and flatten builtins that allows attackers to bypass the VM memory budget. Attackers can submit sub-kilobyte expressions that repeatedly nest the same array, forcing exponentially large serialization or flattening that exhausts memory and crashes the embedding Go process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160397
