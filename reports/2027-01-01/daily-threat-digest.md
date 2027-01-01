# Cybersecurity Daily Intelligence Digest

Generated: 2027-01-01 21:25 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-108172 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-25T23:18:12.170
- Description: Docusnap Server 15 before 15.0.528.26302 used an insecure JSON deserialization setting for processing snapshots supplied by discovery clients, and derives the passwords of the discovery clients using a static salt. Consequently, unauthenticated attackers with network access to the Docusnap HTTPS API could send malicious snapshots to run arbitrary system commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-108172

### CVE-2026-111426 — LOW (CVSS: 3.1)

- Published: 2026-12-25T23:18:13.343
- Description: In KDE Connect before 26.0.3, malformed packets can flood the D-Bus and freeze the desktop. KDE Connect would emit a D-Bus signal every time a malformed packet was received, e.g., by an attacker on the local network sending bad packets repeatedly, causing a flood of D-Bus events and making KDE Connect slow and unresponsive. When using the Plasma desktop and the KDE Connect plasmoid, this would affect the desktop as well.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111426

### CVE-2026-111431 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-25T23:18:13.510
- Description: In KDE Connect before 1.37.0 on Android, malformed packets can crash the app, causing a denial of service. It is possible to crash KDE Connect Android by sending a packet that contains a deeply nested JSON document via the local network. After Android restarts KDE Connect, the attack can be repeated, causing a denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111431

### CVE-2026-131961 — LOW (CVSS: 2.5)

- Published: 2026-12-25T23:18:13.683
- Description: In KDE Ark before 26.08.3, a crafted archive can write files outside the extraction directory. Ark passes archive entry names as arguments to command-line archive utilities. With several plugins, a crafted entry name can be interpreted as an output-directory option by the utility, overriding the destination selected by Ark during extraction. Extracting a malicious archive with the affected plugins can write arbitrary files to directories writable by the user running Ark, outside the selected extraction directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131961

### CVE-2026-144715 — HIGH (CVSS: 8.0)

- Published: 2026-12-25T23:18:13.850
- Description: In KDB in MIT krb5 (aka Kerberos 5) before 1.22.4, an attacker can possibly cause KDC or kadmind memory corruption when a database entry contains an oversized long-term key (which might exist if the set-key privilege were used to created it).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144715

### CVE-2026-110355 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-26T00:18:26.963
- Description: In imperia CMS before 11.8.0, the unauthenticated cgi-bin/site_active.pl endpoint passes request parameters directly into Imperia::SiteActive->process, where the TEMPLATE parameter can be used as an Imperia view template name. A crafted {SITE_ACTIVE} template value escapes the generated include wrapper, injects attacker-controlled template output, and then reaches the post-conversion pipeline. This allows unauthenticated server-side template injection and can trigger the PHPExec converter for command execution when a PHP binary is available.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110355

### CVE-2026-112890 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T00:18:27.103
- Description: InfoScale License Management Service (LMS) 9 before 9.2.0 allows OS command injection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112890

### CVE-2026-124454 — HIGH (CVSS: 8.1)

- Published: 2026-12-26T00:18:27.240
- Description: KDE Okular before 26.08.2 allows JavaScript code execution via a crafted PDF document because of a use-after-free.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124454

### CVE-2026-150061 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-26T00:18:27.417
- Description: Haivision (Aviwest) Streamhub before 4.4.9 allows remote command execution. Poor neutralization/sanitization of an input value allows an authenticated user to remotely execute a Linux command under specific circumstances when updating the Samba/FTP password. This allows for the remote execution of any command on the system with administrator privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150061

### CVE-2026-150062 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-26T00:18:27.600
- Description: Aviwest (Haivision) Streamhub before 4.0.0 allows authentication bypass . A hardcoded value can be used to forge a JWT, allowing for administrative access to Websocket resources on the Streamhub, exposing configuration data and the ability to affect the system.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150062

### CVE-2026-90649 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-26T00:18:28.013
- Description: YoSmart Raedius 2.0.6 through 2.2.x before 2.2.5.4 mishandles authorization for the "GET /api/project/{projectId}/plan" endpoint. An unauthenticated remote attacker can combine reusable OAuth client credentials exposed in the public Raedius SPA with predictable or enumerable project identifiers to obtain a service bearer token and retrieve subscription metadata belonging to another tenant. The endpoint does not verify that the requesting principal is a member of, or otherwise authorized to access, the requested project. The exposed data may include project identifiers and codes, subscription plan type, licensed device allowance, annual fee, issue date, expiration date, and service end date. The demonstrated vulnerability is read-only and affects confidentiality; no integrity or availability impact was established.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-90649

### CVE-2026-103052 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-26T01:18:00.263
- Description: In RSA Authentication Manager before 8.9 P4, there is an unauthenticated remote code execution chain in the CT-KIP web service, a related issue to CVE-2026-90436. (CT-KIP is RSA's protocol for provisioning SecurID token material to end-user clients, and thus the ctkip-ws service is designed to face untrusted networks and requires no authentication by design.) The fixed versions are 8.9 P4, 8.8 P5, and 8.7 SP2 P8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103052

### CVE-2026-109079 — HIGH (CVSS: 7.1)

- Published: 2026-12-26T01:18:00.457
- Description: Samsung Magician 8.1 through 9.0.1 improperly exposes privileged IPC functionality to untrusted web content, which may allow remote code execution with the privileges of the application following user interaction.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109079

### CVE-2026-111437 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-26T01:18:00.650
- Description: IntegerWidget.clean() in import_export/widgets.py in django-import-export 2.7.0 through 4.x before 4.4.3 processes numeric cell values via int(Decimal(sanitize_separators(value))) without validating length or exponent limits. An authenticated staff user with import permissions can supply a crafted numeric string with a large exponent (e.g., 1e1000000), forcing an unbounded decimal-to-integer conversion that causes CPU resource exhaustion and leads to a Denial of Service (DoS) on server worker processes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111437

### CVE-2026-111796 — HIGH (CVSS: 8.9)

- Published: 2026-12-26T01:18:00.840
- Description: SPIP 4.4.25 contains an unauthenticated stored (persistent) cross-site scripting (XSS) vulnerability in its forum component. The forum message "site reference URL" field (url_site) is not validated against a URL-scheme allowlist, so an anonymous visitor can submit a public forum post whose reference link uses the javascript: scheme. The stored value is rendered inside an HTML anchor href both on the public forum thread and in the private administration/moderation interface; when a visitor or an administrator clicks the link, attacker-controlled JavaScript executes in their browser session, enabling theft of the administrator session and actions performed with administrator privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111796

### CVE-2026-159082 — MEDIUM (CVSS: 6.7)

- Published: 2026-12-26T01:18:01.053
- Description: CVE Lite CLI is a command-line tool that scans JavaScript, TypeScript, and Python projects for vulnerable dependencies. In versions 1.41.0 through 1.41.3, generated fix commands are vulnerable to argument injection because npm interprets dependency alias names beginning with a hyphen as command-line options rather than package names. An attacker who controls the scanned project's lockfile or package.json can redirect dependency downloads to an attacker-controlled registry or re-enable install scripts if the user enables automatic fixes with --fix or manually runs a generated fix command. This issue is fixed in version 1.41.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159082

### CVE-2026-133473 — MEDIUM (CVSS: 4.2)

- Published: 2026-12-26T02:18:52.417
- Description: osTicket before 1.17.9 and 1.18.x before 1.18.5 checks ownerships of drafts by using an integer value that might correspond to either a staff_id value or a user_id value. Thus, a customer can bypass access control on a draft if the customer's user_id happens to match an applicable staff member's id value.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133473

### CVE-2026-137739 — HIGH (CVSS: 8.5)

- Published: 2026-12-26T02:18:52.603
- Description: A local privilege-escalation vulnerability was discovered in the DHCP client component of VMS Software TCP/IP Services 5.1 through 6.x before 6.0-32C on Alpha, IA64 and x86. (VAX is also affected, but did not have a patch concurrent with patches for other platforms.) This affects any system with one of these versions of TCP/IP Services, regardless of whether the DHCP client is enabled or not. TCPIP$DHCP_CLIENT.EXE is installed with elevated image privileges. A lower-privileged local user who can invoke the image can cause operations to occur with those privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137739

### CVE-2026-145748 — HIGH (CVSS: 7.4)

- Published: 2026-12-26T02:18:52.740
- Description: In Bravura Security Fabric 12.9 before 12.9.1 build 42857 and 12.10 before 12.10.1 build 43125, signing out of the previous interface does not invalidate the background identity session. An attacker who has obtained a valid session cookie can continue to use it, including as a REST API bearer token, after the user signs out.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145748

### CVE-2026-145749 — HIGH (CVSS: 7.2)

- Published: 2026-12-26T02:18:52.903
- Description: In Bravura Security Fabric 12.9 before 12.9.1 build 42857 and 12.10 before 12.10.1 build 43125, the identity service's cookie sign-out endpoint builds the token-revocation URL from the request's Host header. An unauthenticated remote attacker can cause the server to send requests, including an access token, to an arbitrary host and port, and sign-out may not revoke the token.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145749

### CVE-2026-151949 — HIGH (CVSS: 7.5)

- Published: 2026-12-26T02:18:53.070
- Description: Veraison Services is a set of attestation verification services based on Veraison components. Prior to 0.0.261000, potentially malicious input to the tpm-enacttrust scheme causes a denial of service for this scheme. Other schemes are not affected. This issue is fixed in version 0.0.261000.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151949

### CVE-2026-160081 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-26T02:18:53.247
- Description: Gin 1.9.0 through 1.12.0 contains an open redirect vulnerability in redirectTrailingSlash() that allows unauthenticated attackers to redirect users by sending a crafted X-Forwarded-Prefix header. Attackers can send a header like "!" that sanitizePathChars() reduces to empty, producing a protocol-relative Location redirect to attacker hosts that shared caches may serve to other users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160081

### CVE-2026-160082 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-26T02:18:53.427
- Description: jackc pgx 5.0.0 before 5.14.0 contains an improper certificate host validation vulnerability in configTLS() in pgconn/config.go when sslmode=verify-ca is used without a root certificate. Network attackers holding any publicly trusted certificate can impersonate the PostgreSQL server to capture client passwords and read or alter query traffic.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160082

### CVE-2026-160083 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T02:18:53.610
- Description: Moyasar Payments before 8.4.4 contains a payment verification bypass in handle_callback() that marks WooCommerce orders as paid without checking payment amount, currency, or reuse. Unauthenticated shoppers holding an unpaid order key can call the moyasar_callback endpoint with a cheaper paid order's payment id to mark expensive orders paid repeatedly.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160083

### CVE-2026-160084 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-26T02:18:53.793
- Description: OpnForm before 2.8.9 contains an incorrect authorization vulnerability in FormController::updateWorkspace() that allows authenticated users to move forms into workspaces where they hold only readonly membership. Attackers who can update a form can send a POST request to the form workspace endpoint to move it into another workspace and set themselves as creator, bypassing readonly role restrictions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160084

### CVE-2026-160085 — HIGH (CVSS: 7.2)

- Published: 2026-12-26T02:18:53.980
- Description: Portainer 2.18.4 before 2.45.5 and 3.0.0 before 3.2.0 contains a missing authorization vulnerability in the container recreate handler that skips container resource control checks. Authenticated non-administrator users with Docker environment access can recreate restricted containers by ID or name, exposing environment variable secrets and dropping owner resource controls.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160085

### CVE-2026-160086 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T02:18:54.173
- Description: authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in the proxy outpost's nginx forward-auth handler that lets requests skip session checks. Unauthenticated attackers can send crafted paths beginning with /outpost.goauthentik.io containing encoded traversal sequences, which nginx resolves to protected upstream resources, gaining anonymous read and write access to protected applications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160086

### CVE-2026-160087 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-26T02:18:54.393
- Description: authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in OAuth2 federated JWT handling that matches users only by username. Attackers who get a federated OIDC source to issue a JWT with a chosen username can obtain tokens as that existing user and convert the account into a service account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160087

### CVE-2026-160088 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-26T02:18:54.650
- Description: Teable before 2026-11-26T23-38-15Z.4093 contains an improper authentication vulnerability in AppleStrategy.readProfile() that trusts the unsigned user email field in the Apple callback. Unauthenticated attackers can omit the email scope and submit a victim's email to POST /api/auth/apple/callback, taking over any account including the admin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160088

### CVE-2026-160089 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T02:18:54.903
- Description: CharLS 1.0 before 2.4.6 contains a heap buffer over-read in jls_codec_factory::create_codec() that selects a single-component codec for sample-interleaved scans with non-default RESET values. Remote attackers can supply crafted JPEG-LS files to read past heap line buffers on every row, leaking heap memory as pixel data while decoding reports success.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160089

### CVE-2026-160090 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-26T02:18:55.083
- Description: OCO-Server before 1.3.0 contains an incorrect authorization vulnerability in CoreLogic::createDeploymentRule() and editDeploymentRule() that checks only group write permission, not per-computer deploy permission. Authenticated users with group write rights can create deployment rules installing packages on unauthorized computers, running commands as root or SYSTEM on managed systems.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160090

### CVE-2026-160091 — HIGH (CVSS: 7.1)

- Published: 2026-12-26T02:18:55.273
- Description: DailyTxT before 2.7.3 contains an uncontrolled memory allocation vulnerability in the ImportData() handler that allows authenticated users to crash the backend via unbounded Argon2 parameters. Attackers can upload a backup ZIP whose user.json hash specifies a huge memory value, causing an out-of-memory abort that denies service to all users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160091

### CVE-2026-160092 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-26T02:18:55.457
- Description: Novu through 3.21.0 contains an incorrect authorization vulnerability in the GET /v2/environments/:environmentId/tags endpoint that allows API key holders to read other environments' tags. Attackers holding an environment-scoped API key, such as a Development key, can request any environment identifier in their organization to read its workflow tags, including Production.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160092

### CVE-2026-160093 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-26T02:18:55.650
- Description: OpenSign before 3.3.1 contains a missing authorization vulnerability in the Parse class defaultdata_Otp that allows unauthenticated attackers to forge email login codes for any account. Attackers holding the public Parse application ID can write a chosen code via the Parse REST API, then call AuthLoginAsMail to obtain the victim's session token.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160093

### CVE-2026-160094 — HIGH (CVSS: 8.7)

- Published: 2026-12-26T02:18:55.840
- Description: Node-Media-Server before 4.4.8 contains a null pointer dereference vulnerability in WebSocket-FLV handling that allows unauthenticated remote attackers to crash the server by requesting an invalid stream path. Attackers can open a single WebSocket connection to a path like / so handleFlv() runs an FlvSession lacking a broadcast, throwing an uncaught TypeError that terminates the process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-160094
