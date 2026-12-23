# Critical Vulnerability Watch

Generated: 2026-12-23 11:43 UTC
Records included: 39

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-124849 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-16T12:18:19.550
- Description: Trusted Firmware-M (TF-M) contains an incorrect Image Signal Processor (ISP) security configuration in the Arm Corstone-320 platform implementation.



TF-M grants Non-secure software access to the Mali-C55 ISP control registers but does not configure the ISP memory master to issue Non-secure transactions.



Consequently, a Non-secure application can use the ISP to write to Secure memory, bypassing the intended TrustZone isolation boundary. 



Successful exploitation can result in privileged Secure code execution, compromising the confidentiality, integrity and availability of Secure services.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124849

### CVE-2026-132599 — HIGH (CVSS: 7.2)

- Published: 2026-12-16T12:18:19.723
- Description: The Avada theme for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting in versions up to, and including, 7.17 via the legacy Flickr widget (class-fusion-widget-flickr.php). The widget emits an inline JSONP callback (jsonFlickrApi) that concatenates `photo.title` returned by the Flickr `flickr.photos.search` API directly into an `<img alt="...">` attribute without HTML-attribute encoding, and subsequently assigns the resulting markup to `container.innerHTML`. Because the title is attacker-chosen (any Flickr user who uploads a photo that ends up in the configured user/group feed), a crafted title such as `" onload="..." x="` breaks out of the `alt` attribute and injects an executable event handler, which fires when the `<img>` loads. The payload is delivered through Flickr, an external service the site has been configured to consume.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132599

### CVE-2026-153402 — HIGH (CVSS: 7.7)

- Published: 2026-12-16T12:18:31.943
- Description: A flaw has been found in TOTOLINK EX200 5.2.3c.7200_B20190524. The impacted element is the function Form_Login of the file /bin/lighttpd of the component Management Service. This manipulation of the argument flag causes stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-153402

### CVE-2026-93397 — HIGH (CVSS: 7.2)

- Published: 2026-12-16T12:18:32.860
- Description: The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'gender' parameter in all versions up to, and including, 5.1.17 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce check is explicitly skipped when the form template is set to 'register', allowing unauthenticated attackers to submit arbitrary profile field values without a valid CSRF token.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-93397

### CVE-2026-120576 — HIGH (CVSS: 7.0)

- Published: 2026-12-16T14:19:59.387
- Description: A vulnerability has been identified in Siemens Software Center (All versions < V4.0.9.9). The affected application loads dynamic-link libraries (DLLs) from an uncontrolled search path. 
This could allow an authenticated local attacker to place a specially crafted DLL in a directory that the application searches, leading to arbitrary code execution with the privileges of the affected application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120576

### CVE-2026-121878 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-16T14:19:59.600
- Description: A vulnerability has been identified in SICAM FSI Manager (All versions < V1.5.0). Hard-Coded Credentials Authentication Bypass which could allow an unauthenticated remote attacker to execute arbitrary code
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121878

### CVE-2026-136824 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-16T14:20:00.453
- Description: (Incomplete Internal State Distinction) vulnerability in Apache Tomcat when processing WebSocket messages using permessage-deflate and a message is received for which the application has not configured a handler.



This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.



The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.56 through 7.0.109. Older unsupported versions may also be affected.



Users are recommended to upgrade to version 11.0.30, 10.1.63, 9.0.125, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136824

### CVE-2026-140914 — HIGH (CVSS: 8.8)

- Published: 2026-12-16T14:20:00.860
- Description: The open source AppScan Automation Framework utility contains an optional AppScan Enterprise Proxy component. If that component is installed as a Windows service, it defaults to using a hardcoded encryption key for storing ASE credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140914

### CVE-2026-144165 — HIGH (CVSS: 7.1)

- Published: 2026-12-16T14:20:01.050
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in VillaTheme EPOW – Custom Product Options for WooCommerce epow-custom-product-options-for-woocommerce allows Stored XSS.This issue affects EPOW – Custom Product Options for WooCommerce: from n/a before 1.0.14.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144165

### CVE-2026-148648 — HIGH (CVSS: 7.1)

- Published: 2026-12-16T14:20:01.787
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in urvanov Urvanov Syntax Highlighter urvanov-syntax-highlighter allows Stored XSS.This issue affects Urvanov Syntax Highlighter: from n/a before 2.9.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148648

### CVE-2026-149590 — HIGH (CVSS: 7.8)

- Published: 2026-12-16T14:20:02.200
- Description: A flaw was found in emacs. The VHDL mode automatically loads and executes script code from project setup files in the working directory without requesting user confirmation. An attacker could trick a user into opening a VHDL file in a directory containing a specially crafted project file, resulting in arbitrary code execution with the permissions of the victim user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149590

### CVE-2026-150817 — HIGH (CVSS: 8.8)

- Published: 2026-12-16T14:20:02.603
- Description: Cross-Site Request Forgery (CSRF) vulnerability in acowebs Product Addons for Woocommerce woo-custom-product-addons allows Cross Site Request Forgery.This issue affects Product Addons for Woocommerce: from n/a before 3.1.15.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150817

### CVE-2026-150960 — HIGH (CVSS: 8.5)

- Published: 2026-12-16T14:20:03.013
- Description: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Wp Directory Kit WP Directory Kit wpdirectorykit allows Blind SQL Injection.This issue affects WP Directory Kit: from n/a before 1.6.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150960

### CVE-2026-152186 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-16T14:20:06.433
- Description: Use of Hard-coded Cryptographic Key vulnerability in oban-bg oban_web (the standalone ghcr.io/oban-bg/oban-dash image) allows an unauthenticated attacker to take full control of the dashboard via a forged LiveView session.

The standalone app under standalone/ sets a constant secret_key_base in standalone/config/runtime.exs and a constant LiveView signing salt, so every copy of the image signs and accepts the same session tokens. The /live socket is mounted on ObanDash.Endpoint, outside the router pipeline that runs ObanDash.BasicAuth, and the dashboard's access level travels in the signed session. An attacker who runs the public image, copies the session token from their own dashboard and joins the victim's /live socket with it gets full access, whatever BASIC_AUTH_USER, BASIC_AUTH_PASS and OBAN_READ_ONLY say. They can read all job args and cancel, retry or delete the connected application's jobs. Applications that mount the oban_web dashboard in their own endpoint, with their own secret, are not exposed.

This issue affects oban_web: from 2.11.8 before 2.13.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152186

### CVE-2026-152677 — HIGH (CVSS: 8.6)

- Published: 2026-12-16T14:20:08.420
- Description: A vulnerability has been identified in Mendix Forgot Password (All versions >= V6.4.0 < V6.6.0). The Forgot Password Module lets users reset their password and then signs them in automatically. For this it creates a short-lived sign-in token and stores it in the app's database. In affected versions, the module's access rules allow anyone who is not logged in to read that stored token. A token is valid for about 5 seconds. An attacker who keeps requesting these tokens can obtain one while a user is finishing a password reset, and use it to sign in as that user. 

This could allow an unauthenticated remote attacker to hijack an account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152677

### CVE-2026-152983 — HIGH (CVSS: 8.6)

- Published: 2026-12-16T14:20:08.810
- Description: ARTEX-Ultra through commit e71b3b3 contains an information disclosure vulnerability that allows authenticated viewer or auditor users to read signing and credential-encryption keys stored in the workspace data directory. Attackers can download release-signing.key and secrets files via /api/workspace/download to sign trusted policy release packages and decrypt stored API keys and feed tokens.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152983

### CVE-2026-152984 — HIGH (CVSS: 8.7)

- Published: 2026-12-16T14:20:09.013
- Description: ARTEX-Ultra through commit e71b3b3 contains an indirect prompt injection vulnerability that allows remote attackers to execute shell commands by bypassing the untrusted-content check in Guard.postToolUse. Attackers controlling a fetched website can embed instructions that evade ScanContent's six fixed regexes, steering Bash, Monitor or custom command tool calls without human approval.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152984

### CVE-2026-153403 — HIGH (CVSS: 7.7)

- Published: 2026-12-16T14:20:09.567
- Description: A vulnerability has been found in TOTOLINK EX200 V5.2.3c.7200_B20190524. This affects the function strcpy of the file cstecgi.cgi. Such manipulation of the argument postapIpAddr leads to buffer overflow. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-153403

### CVE-2026-153404 — HIGH (CVSS: 7.7)

- Published: 2026-12-16T14:20:09.870
- Description: A vulnerability was found in TOTOLINK EX200 5.2.3c.7200_B20190524. This impacts the function get_action of the file /bin/cste_sub. Performing a manipulation results in stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-153404

### CVE-2026-153405 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-16T14:20:10.170
- Description: A vulnerability was determined in Tenda AC18 15.03.05.19. Affected is the function tpi_set_user_policy of the component netctrl. Executing a manipulation can lead to os command injection. The attack can be launched remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-153405

### CVE-2026-154124 — HIGH (CVSS: 7.7)

- Published: 2026-12-16T14:20:10.750
- Description: A flaw was found in the Tempo Operator for Red Hat OpenShift distributed tracing. When the operator's Subscription is configured with the ROLEARN environment variable, a user with namespace-level edit or admin permissions can indirectly trigger the creation of a CredentialsRequest custom resource for the operand ServiceAccount, causing AWS cloud credentials to be delivered into the tenant namespace. Depending on the Cloud Credential Operator's credentialsMode, this can expose the cluster's existing AWS credentials (Passthrough mode) or issue new credentials granting list, read, write, and delete permissions across all S3 buckets (Mint mode).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154124

### CVE-2026-154161 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-16T14:20:11.073
- Description: Valve Source SDK 2013 before commit f7095e3 contains an incorrect authorization vulnerability in the CC_Ent_Create handler that lets unprivileged players apply arbitrary keyvalues to spawned entities. On servers with sv_cheats 1, attackers can create a logic_auto entity whose OnMapSpawn output runs VScript to spawn point_servercommand, set rcon_password, and take over the server console.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154161

### CVE-2026-154162 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-16T14:20:11.263
- Description: aprsc 2.0.20 before 3.0.2 contains a heap-based out-of-bounds write in filter_parse_one_callsignset() that allows unauthenticated attackers to corrupt memory via extended callsign-set filters. Attackers can send one login line to port 14580 with a long callsign-set filter followed by short same-type filters, crashing the server and corrupting filter list pointers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154162

### CVE-2026-154164 — HIGH (CVSS: 8.7)

- Published: 2026-12-16T14:20:11.650
- Description: freeDiameter before 2.0.0 contains an uncontrolled recursion vulnerability in the grouped AVP dictionary parser in libfdproto/messages.c that allows unauthenticated attackers to crash the daemon. Attackers can send a Capabilities-Exchange-Request with deeply nested Grouped AVPs before peer validation to exhaust the thread stack and crash freeDiameterd.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154164

### CVE-2026-154165 — HIGH (CVSS: 8.8)

- Published: 2026-12-16T14:20:11.843
- Description: libexpat through 2.11.0 contains an out-of-bounds write vulnerability in doProlog() in lib/xmlparse.c because external entity subparsers share the parent parser's element declaration scaffold state. Attackers can supply documents with external DTDs and parameter entities that cause XML_ROLE_GROUP_CLOSE to underflow scaffLevel, corrupting heap memory and crashing the application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154165

### CVE-2026-154172 — HIGH (CVSS: 7.2)

- Published: 2026-12-16T14:20:13.410
- Description: xyOps before 1.1.21 contains a mass assignment vulnerability in the api_user_settings handler in lib/api/user.js that fails to strip the username parameter. Authenticated attackers can submit another account's username, including an administrator's, to overwrite that record with their own password hash and log in as the victim.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154172

### CVE-2026-154202 — HIGH (CVSS: 8.7)

- Published: 2026-12-16T14:20:16.530
- Description: venomous-maker Grav before 1.19.3 contains an uncontrolled recursion vulnerability in XmlParser.element(), YamlParser.flow() and TomlParser.value() that recurse without depth limits. Attackers can submit deeply nested XML, YAML or TOML documents to exhaust the stack and terminate the entire HttpServer process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154202

### CVE-2026-109589 — HIGH (CVSS: 8.7)

- Published: 2026-12-16T15:17:54.723
- Description: Insufficient session expiration vulnerability in upKeeper Solutions upKeeper Instant Privilege Access allows Reusing Session IDs (aka Session Replay).

This issue affects upKeeper Instant Privilege Access: through 1.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109589

### CVE-2026-135892 — HIGH (CVSS: 7.1)

- Published: 2026-12-16T15:17:55.477
- Description: Missing authorization in M-Files Server before versions 26.12.18044.8, 26.8 LTS SR2, 26.2 LTS SR3, 25.8 LTS SR6 allows an authenticated vault user to obtain sensitive vault configuration data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135892

### CVE-2026-142108 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-16T15:17:56.530
- Description: Improper certificate validation in the LDAP authentication of M-Files Server before versions 26.12.18044.8, 26.8 LTS SR2, 26.2 LTS SR3, 25.8 LTS SR6 allows an attacker in a privileged network position to capture user credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142108

### CVE-2026-145678 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-16T15:17:57.127
- Description: In PgBouncer 1.6.0 through 1.26.1, when auth_query returns a NULL password for a user, the string "md5" is stored as that user's password and accepted as valid. With the default auth_query, this applies to roles whose password has expired; with any auth_query, to roles without a password. An unauthenticated remote attacker who knows the name of such a role can log in as that role. This defeats the fix for CVE-2025-2291.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145678

### CVE-2026-145679 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-16T15:17:57.317
- Description: In PgBouncer 1.25.0 through 1.26.1, with auth_type = hba and an HBA file containing ldap rules for non-replication connections, the wrong HBA rule is checked for replication connections. An unauthenticated remote attacker can use this to log in as any user that has no entry in auth_file.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145679

### CVE-2026-145680 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-16T15:17:57.477
- Description: PgBouncer before 1.26.2 accepts a SCRAM login with an empty password for users whose stored password is empty. This includes users listed in auth_file without a password, users removed from auth_file followed by a reload, and, when auth_user is set, password-less entries such as the built-in pgbouncer user for which auth_query returns no row. An unauthenticated remote attacker can log in as such a user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145680

### CVE-2026-145681 — HIGH (CVSS: 8.5)

- Published: 2026-12-16T15:17:57.640
- Description: In PgBouncer 1.21.0 through 1.26.1, with prepared statement support enabled, an out-of-memory error while handling a Parse message can cause prepared statement data to be freed twice, and a server connection whose prepared statement state no longer matches to be returned to the pool.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145681

### CVE-2026-145682 — HIGH (CVSS: 8.8)

- Published: 2026-12-16T15:17:57.797
- Description: When auth_query is used, PgBouncer before 1.26.2 resumes a client's login before unlinking it from the auth_user server connection that ran the query. A client that has already sent the rest of its login can finish logging in while still holding that connection, and its queries then run with the privileges of auth_user. This affects plain, trust, cert, and peer authentication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145682

### CVE-2026-145683 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-16T15:17:57.960
- Description: In transaction and statement pooling mode, PgBouncer before 1.26.2 can release a server connection back to the pool while its client is still forwarding a packet to it. The rest of that packet is then sent to whichever server connection next reuses the same slot, including one in another pool authenticated as a different user. An authenticated client can use this to execute SQL as another user, in another database.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145683

### CVE-2026-145684 — HIGH (CVSS: 8.4)

- Published: 2026-12-16T15:17:58.120
- Description: When a database is killed, using KILL or by removing it from the configuration and reloading, PgBouncer before 1.26.2 can leave a waiting client pointing to the freed pool. This leads to a use-after-free and a possible crash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145684

### CVE-2026-145686 — HIGH (CVSS: 7.5)

- Published: 2026-12-16T15:17:58.487
- Description: An unauthenticated remote attacker can make PgBouncer before 1.26.2 unresponsive for all clients, or crash it, by sending an over-long clear-text password. This affects clear-text password authentication for users whose stored password is a SCRAM secret. The crash also requires max_packet_size to be raised above its default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145686

### CVE-2026-153406 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-16T15:18:04.607
- Description: A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. Affected by this vulnerability is the function setPasswordCfg of the file /tmp/loginAuth of the component Page Authentication. The manipulation of the argument admpass/oldadmpass leads to improper access controls. The attack may be initiated remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-153406
