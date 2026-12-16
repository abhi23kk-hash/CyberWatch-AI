# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-16 07:05 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2024-58345 — HIGH (CVSS: 7.3)

- Published: 2026-12-09T07:19:05.293
- Description: OS Command Injection Vulnerability in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G1000, G1500, F1500: before DKCMAIN 80-06-95-00/00, SVP 80-06-90/00; Hitachi Virtual Storage Platform 5100, 5500, 5100H, 5500H, 5200, 5600, 5200H, 5600H: before DKCMAIN 90-09-23-00/00, SVP 90-09-23/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-58345

### CVE-2024-58346 — HIGH (CVSS: 7.3)

- Published: 2026-12-09T07:19:05.580
- Description: OS Command Injection Vulnerability in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G1000, G1500, F1500: before DKCMAIN 80-06-96-00/00, SVP 80-06-91/00; Hitachi Virtual Storage Platform 5100, 5500, 5100H, 5500H, 5200, 5600, 5200H, 5600H: before DKCMAIN 90-09-24-00/00, SVP 90-09-24/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-58346

### CVE-2024-58347 — HIGH (CVSS: 7.3)

- Published: 2026-12-09T07:19:05.793
- Description: OS Command Injection Vulnerability in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G100, G200, G400, G600, G800, F400, F600, F800: before DKCMAIN 83-06-23-X0/00, SVP 83-06-24-X0/00; Hitachi Virtual Storage Platform G130, G150, G350, G370, G700, G900, F350, F370, F700, F900: before DKCMAIN 88-08-13-XX/00, SVP 88-08-15-X0/00; Hitachi Virtual Storage Platform E590, E790, E990, E1090, E590H, E790H, E1090H: before DKCMAIN 93-07-23-X0/00, SVP 93-07-23-X0/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-58347

### CVE-2025-15717 — LOW (CVSS: 3.5)

- Published: 2026-12-09T07:19:06.020
- Description: The UsersWP  WordPress plugin before 1.2.37 does not sanitise and escape the icon setting of its form builder fields before it is used in an admin page, which could allow high privilege users such as admin to perform Stored Cross-Site Scripting attacks even when the unfiltered_html capability is disallowed (for example in multisite setup).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-15717

### CVE-2025-71480 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:19:06.223
- Description: Shinobi before commit 92d34a63 contains a path traversal vulnerability in the HLS stream API route in libs/webServerStreamPaths.js that allows authenticated attackers to read arbitrary files via the :file parameter. Low-privileged accounts permitted to watch a monitor's stream can send encoded ..%2f sequences to read files like super.json containing the superuser password hash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71480

### CVE-2025-71481 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-09T07:19:06.533
- Description: Shinobi before commit faf94ed6 contains an authentication bypass vulnerability in s.superAuth and superUserAuth that accepts the stored superuser password hash from super.json as a valid password. Attackers who obtain the hash, such as by reading super.json through a file disclosure flaw, can log in as superuser and control all accounts and system settings.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71481

### CVE-2025-9480 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T07:19:06.770
- Description: Insecure Inherited Permissions in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G130, G150, G350, G370, G700, G900, F350, F370, F700, F900: before DKCMAIN 88-08-18-xx/00, SVP 88-08-20-xx/00; Hitachi Virtual Storage Platform E390, E590, E790, E990, E1090, E390H, E590H, E790H, E1090H: before DKCMAIN 93-07-28-xx/00, SVP 93-07-28-xx/00; Hitachi Virtual Storage Platform One Block 23, One Block 24, One Block 26, One Block 28: before DKCMAIN A3-04-22-xx/00, MPC A3-04-22-xx/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-9480

### CVE-2026-101332 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T07:19:07.350
- Description: The BackWPup  WordPress plugin before 5.7.9 does not avoid storing a reusable administrator authentication cookie in the database included in its backups, allowing unauthenticated attackers who can download a backup on servers that ignore .htaccess to forge an administrator session when a non-default cron authentication setting is enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101332

### CVE-2026-102921 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T07:19:07.500
- Description: The Mailchimp for WooCommerce WordPress plugin before 6.4 does not verify that a request comes from the owner of an email address before recording a subscribed marketing-consent status for it, allowing unauthenticated attackers to opt arbitrary email addresses into the store's Mailchimp audience.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102921

### CVE-2026-103698 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T07:19:08.183
- Description: The Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91 does not require authentication on its quarantine-restore functionality and can be made to disclose an administrator's internal access token to unauthenticated users, allowing an unauthenticated attacker to restore previously-quarantined malicious code to an executable location on the server, leading to remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103698

### CVE-2026-103699 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:08.333
- Description: The Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91 does not use WordPress nonces and builds its own anti-CSRF token from a client-supplied header without a trusted-proxy check, allowing an unauthenticated attacker to forge a token that is accepted in an administrator's session and, through a single cross-site request, store firewall configuration that is then executed on every page load to replace the entire site's output or take the site offline.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103699

### CVE-2026-103700 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:19:08.483
- Description: The Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91 does not escape stored firewall-definition data before rendering it on its own administration screen and does not use WordPress nonces, so an unauthenticated attacker who forges the Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91's custom token can, through a cross-site request to a logged-in administrator, store a script that then executes in the session of any administrator who views that screen.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103700

### CVE-2026-111187 — Unknown (CVSS: N/A)

- Published: 2026-12-09T07:19:10.593
- Description: Rejected reason: This CVE ID is a duplicate of CVE-2026-120505. Please use CVE-2026-120505 instead.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111187

### CVE-2026-111188 — Unknown (CVSS: N/A)

- Published: 2026-12-09T07:19:10.720
- Description: Rejected reason: This CVE ID is a duplicate of CVE-2026-120506. Please use CVE-2026-120506 instead.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111188

### CVE-2026-111963 — MEDIUM (CVSS: 6.6)

- Published: 2026-12-09T07:19:11.040
- Description: The Total Upkeep  WordPress plugin before 1.17.5 does not validate or contain file paths supplied by the remote source of a Direct Transfer migration before writing the received files to disk, allowing a malicious or compromised migration source to write arbitrary files anywhere the web server can write and achieve remote code execution on the receiving site, once an administrator of that site initiates the migration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111963

### CVE-2026-111964 — MEDIUM (CVSS: 6.6)

- Published: 2026-12-09T07:19:11.197
- Description: The Total Upkeep  WordPress plugin before 1.17.5 does not validate a value it receives from a remote migration source before writing it into the site's main configuration file, allowing a malicious or compromised source to inject arbitrary PHP code that then executes persistently on the destination site, including on unauthenticated requests, when an administrator runs a migration from that source.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111964

### CVE-2026-113471 — LOW (CVSS: 3.5)

- Published: 2026-12-09T07:19:11.753
- Description: The Depicter — Popup & Slider Builder WordPress plugin before 4.8.6 does not correctly prevent script elements from being stored in slider and popup documents when the site forbids unfiltered HTML: its input filtering can be bypassed with encoded markup or by choosing script as an element's tag, and its own output filter allows the script element through. This allows users with the Editor role, who would not normally be permitted to store scripts on a hardened or multisite install, to store JavaScript that executes in the browser of any visitor who views the affected slider.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113471

### CVE-2026-117589 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T07:19:12.650
- Description: The Flying Scripts: Delay JavaScript to Improve Site Speed & Performance WordPress plugin before 1.2.6 does not properly sanitize and escape comment content, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks that execute in the browser of any visitor who views an affected page.

This is an incomplete fix of CVE-2026-109990, which version 1.2.5 does not fully resolve.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-117589

### CVE-2026-117590 — LOW (CVSS: 3.5)

- Published: 2026-12-09T07:19:12.800
- Description: The Flying Scripts: Delay JavaScript to Improve Site Speed & Performance WordPress plugin before 1.2.7 does not properly escape one of its stored settings before printing it inside an inline script block on every front-end page, allowing high-privilege users such as administrators to inject arbitrary JavaScript that executes in the browser of every visitor. This is only exploitable on multisite installs, or where unfiltered_html is otherwise disabled, since administrators are normally permitted to use JavaScript.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-117590

### CVE-2026-118044 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-09T07:19:12.947
- Description: The Black-Desk WordPress plugin before 1.10.14 does not perform capability or nonce checks on a request handler and does not validate the database identifiers it receives before using them in schema-altering SQL statements, allowing unauthenticated attackers to delete columns from and rename arbitrary database tables, including WordPress core tables, resulting in data loss and site unavailability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118044

### CVE-2026-118424 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T07:19:14.273
- Description: The LazyTasks  WordPress plugin before 1.8.67 does not remove the OAuth client secrets from its social login configuration before returning it through a public REST endpoint, allowing unauthenticated users to retrieve the Google, Facebook and LinkedIn application secrets configured on the site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118424

### CVE-2026-118429 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:19:14.420
- Description: The Duplicator  WordPress plugin before 5.1.1, duplicator-pro WordPress plugin before 5.1.1 does not honour the declared length of serialized strings when its installer repairs them during a migration, so a value a low-privileged user stores in a WordPress user-meta field is promoted to a live PHP object when an administrator migrates the site to a new URL, leading to PHP Object Injection and, through a bundled gadget class, remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118429

### CVE-2026-118441 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:14.570
- Description: The W3 Total Cache WordPress plugin before 2.11.1 does not sanitize and escape some user-supplied input before reusing it in page output, which allows unauthenticated attackers to inject arbitrary web scripts that execute whenever a user, including a logged-in administrator, accesses an affected front-end page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118441

### CVE-2026-118442 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:14.713
- Description: The W3 Total Cache WordPress plugin before 2.11.1 does not sanitize and escape some user-supplied input before reusing it in page output, which allows unauthenticated attackers to inject arbitrary web scripts that execute whenever a user, including a logged-in administrator, accesses an affected front-end page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118442

### CVE-2026-118443 — LOW (CVSS: 3.7)

- Published: 2026-12-09T07:19:14.860
- Description: The W3 Total Cache WordPress plugin before 2.11.1 does not prevent authenticated REST API responses from being stored in its cache and served to unauthenticated visitors, which allows unauthenticated attackers to obtain private information belonging to privileged users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118443

### CVE-2026-118512 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:15.000
- Description: The Complianz GDPR/CCPA Cookie Consent Banner WordPress plugin before 7.5.8 does not escape the placeholder value it injects while rewriting embedded video players for its cookie blocker, and that rewrite can span unauthenticated comment content, so an unauthenticated attacker can post a comment that breaks out of an HTML attribute and runs arbitrary JavaScript in the browser of any logged-in user, including an administrator, who views the post after it has been approved.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118512

### CVE-2026-118524 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:15.150
- Description: The Complianz GDPR/CCPA Cookie Consent Banner WordPress plugin before 7.5.8 does not escape a value it injects while rewriting embedded video players for its cookie blocker, which allows unauthenticated users to perform Stored Cross-Site Scripting attacks against users, including administrators, who view a post carrying a malicious approved comment.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118524

### CVE-2026-118894 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-09T07:19:15.640
- Description: Incorrect Authorization vulnerability in ash-project ash allows an actor to read related records that the read policies hide from them, via calculations marked authorize? true.

A calculation with authorize? true loads its relationships as the actor. When another load goes through the same embedded attribute, or through the same calculation of an embedded or :struct type, Ash.Actions.Read.Calculations (lib/ash/actions/read/calculations.ex) merges the two loads with Ash.Query.merge_query_load/3, which does not pass on that the relationships must be authorized. The relationship in the merged load is then read for the calculation with authorize?: false. For an embedded attribute, the calculation is computed from records the actor cannot read. In every case those records stay in the calculations map of the value they were loaded through. The other load can be a second such calculation or the caller's own load.

This issue affects ash: from 3.37.0 before 3.40.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118894

### CVE-2026-119633 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T07:19:16.420
- Description: The BackWPup – WordPress Backup & Restore Plugin plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 5.7.8 via the replaceValue function. This is due to insufficient serialized-string length repair in replaceValue() allowing a length desync when a crafted string boundary causes the regex capture to be truncated, skipping the length-fix branch while str_replace still grows the stored bytes. This makes it possible for authenticated attackers, with subscriber-level access and above, to execute code on the server. Exploitation requires a Subscriber-level (or higher) attacker to first log in with a crafted User-Agent header to store attacker-controlled bytes in their own session_tokens usermeta, and subsequently requires an Administrator to perform a backup restore with the Migrate URL feature enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119633

### CVE-2026-121650 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T07:19:20.290
- Description: The Smart Coupons For WooCommerce Coupons WordPress plugin before 2.3.4 does not check that a giveaway coupon has been applied before adding its free product to the cart, which could allow unauthenticated visitors to obtain a store's giveaway products for free without meeting the coupon's conditions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121650

### CVE-2026-123120 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T07:20:21.800
- Description: The گیت‌لند | درگاه پرداخت هوشمند گیت‌لند WordPress plugin through 2.5.2 does not authenticate its payment return callbacks with a keyed cryptographic MAC, allowing unauthenticated attackers who have started and abandoned two orders of their own to forge a valid callback for any other customer's pending order and force it to fail, even if that customer then completes payment.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123120

### CVE-2026-123457 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T07:20:21.957
- Description: Fortra DCS for Windows opens Office attachments through COM automation when applying attachment password protection. The automation workflow does not explicitly disable Office macros before opening untrusted documents. A specially crafted macro-enabled Office attachment may execute active content during password-protection processing when Office security policy permits macro execution. Successful exploitation may result in code execution in the security context of the user performing the operation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123457

### CVE-2026-123459 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-09T07:20:22.160
- Description: DCS for Windows improperly processes external resource references while extracting metadata from certain Microsoft Word documents. A remote attacker can cause the application to initiate outbound HTTP or SMB requests during document processing, resulting in server-side request forgery (SSRF) and potential exposure of NTLM authentication material.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123459

### CVE-2026-124275 — HIGH (CVSS: 8.0)

- Published: 2026-12-09T07:20:22.740
- Description: A security issue was discovered in Kubernetes where an authenticated user who can create or update a CustomResourceDefinition, and read its custom resources, may be able to execute arbitrary code as the kube-apiserver process. The vulnerable code path is reached only through a CustomResourceDefinition whose additionalPrinterColumns[].jsonPath uses the JSONPath range keyword, where concurrent Table-format reads of its custom resources cause a data race in the k8s.io/client-go JSONPath evaluator. Exploitation to code execution depends on the exact kube-apiserver binary and CPU architecture; the same issue may also crash kube-apiserver, causing a denial of service, on any build. Other components that use k8s.io/client-go/util/jsonpath and share a parsed JSONPath across goroutines may also be affected. This issue affects kube-apiserver versions 1.37.0 through 1.37.3, 1.36.0 through 1.36.7, and 1.35.11 and earlier, back to 1.11, and k8s.io/client-go versions 0.37.0 through 0.37.3, 0.36.0 through 0.36.7, and 0.35.11 and earlier.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124275

### CVE-2026-124658 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-09T07:20:23.060
- Description: The Greenpay Payment Gateway WordPress plugin before 4.0.10 does not verify the authenticity of an incoming webhook notification before acting on it, allowing unauthenticated attackers to delete any customer's saved payment method.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124658
