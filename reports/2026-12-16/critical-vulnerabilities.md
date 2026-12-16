# Critical Vulnerability Watch

Generated: 2026-12-16 00:36 UTC
Records included: 38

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

### CVE-2025-71480 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:19:06.223
- Description: Shinobi before commit 92d34a63 contains a path traversal vulnerability in the HLS stream API route in libs/webServerStreamPaths.js that allows authenticated attackers to read arbitrary files via the :file parameter. Low-privileged accounts permitted to watch a monitor's stream can send encoded ..%2f sequences to read files like super.json containing the superuser password hash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71480

### CVE-2025-71481 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-09T07:19:06.533
- Description: Shinobi before commit faf94ed6 contains an authentication bypass vulnerability in s.superAuth and superUserAuth that accepts the stored superuser password hash from super.json as a valid password. Attackers who obtain the hash, such as by reading super.json through a file disclosure flaw, can log in as superuser and control all accounts and system settings.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71481

### CVE-2026-101332 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T07:19:07.350
- Description: The BackWPup  WordPress plugin before 5.7.9 does not avoid storing a reusable administrator authentication cookie in the database included in its backups, allowing unauthenticated attackers who can download a backup on servers that ignore .htaccess to forge an administrator session when a non-default cron authentication setting is enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101332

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

### CVE-2026-117589 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T07:19:12.650
- Description: The Flying Scripts: Delay JavaScript to Improve Site Speed & Performance WordPress plugin before 1.2.6 does not properly sanitize and escape comment content, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks that execute in the browser of any visitor who views an affected page.

This is an incomplete fix of CVE-2026-109990, which version 1.2.5 does not fully resolve.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-117589

### CVE-2026-118044 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-09T07:19:12.947
- Description: The Black-Desk WordPress plugin before 1.10.14 does not perform capability or nonce checks on a request handler and does not validate the database identifiers it receives before using them in schema-altering SQL statements, allowing unauthenticated attackers to delete columns from and rename arbitrary database tables, including WordPress core tables, resulting in data loss and site unavailability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118044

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

### CVE-2026-118512 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:15.000
- Description: The Complianz GDPR/CCPA Cookie Consent Banner WordPress plugin before 7.5.8 does not escape the placeholder value it injects while rewriting embedded video players for its cookie blocker, and that rewrite can span unauthenticated comment content, so an unauthenticated attacker can post a comment that breaks out of an HTML attribute and runs arbitrary JavaScript in the browser of any logged-in user, including an administrator, who views the post after it has been approved.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118512

### CVE-2026-118524 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:19:15.150
- Description: The Complianz GDPR/CCPA Cookie Consent Banner WordPress plugin before 7.5.8 does not escape a value it injects while rewriting embedded video players for its cookie blocker, which allows unauthenticated users to perform Stored Cross-Site Scripting attacks against users, including administrators, who view a post carrying a malicious approved comment.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118524

### CVE-2026-119633 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T07:19:16.420
- Description: The BackWPup – WordPress Backup & Restore Plugin plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 5.7.8 via the replaceValue function. This is due to insufficient serialized-string length repair in replaceValue() allowing a length desync when a crafted string boundary causes the regex capture to be truncated, skipping the length-fix branch while str_replace still grows the stored bytes. This makes it possible for authenticated attackers, with subscriber-level access and above, to execute code on the server. Exploitation requires a Subscriber-level (or higher) attacker to first log in with a crafted User-Agent header to store attacker-controlled bytes in their own session_tokens usermeta, and subsequently requires an Administrator to perform a backup restore with the Migrate URL feature enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119633

### CVE-2026-123457 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T07:20:21.957
- Description: Fortra DCS for Windows opens Office attachments through COM automation when applying attachment password protection. The automation workflow does not explicitly disable Office macros before opening untrusted documents. A specially crafted macro-enabled Office attachment may execute active content during password-protection processing when Office security policy permits macro execution. Successful exploitation may result in code execution in the security context of the user performing the operation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123457

### CVE-2026-124275 — HIGH (CVSS: 8.0)

- Published: 2026-12-09T07:20:22.740
- Description: A security issue was discovered in Kubernetes where an authenticated user who can create or update a CustomResourceDefinition, and read its custom resources, may be able to execute arbitrary code as the kube-apiserver process. The vulnerable code path is reached only through a CustomResourceDefinition whose additionalPrinterColumns[].jsonPath uses the JSONPath range keyword, where concurrent Table-format reads of its custom resources cause a data race in the k8s.io/client-go JSONPath evaluator. Exploitation to code execution depends on the exact kube-apiserver binary and CPU architecture; the same issue may also crash kube-apiserver, causing a denial of service, on any build. Other components that use k8s.io/client-go/util/jsonpath and share a parsed JSONPath across goroutines may also be affected. This issue affects kube-apiserver versions 1.37.0 through 1.37.3, 1.36.0 through 1.36.7, and 1.35.11 and earlier, back to 1.11, and k8s.io/client-go versions 0.37.0 through 0.37.3, 0.36.0 through 0.36.7, and 0.35.11 and earlier.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124275

### CVE-2026-124661 — HIGH (CVSS: 8.2)

- Published: 2026-12-09T07:20:23.503
- Description: The Greenpay Payment Gateway WordPress plugin before 4.0.10, GreenPay Payment Service WordPress plugin before 1.0.8 do not ensure that their checkout handler only ever creates a new order, allowing unauthenticated attackers to overwrite existing orders belonging to other customers (contact and delivery details, items, total, status and payment state) and, on stores using legacy post storage, to unpublish arbitrary posts and pages.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124661

### CVE-2026-124800 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T07:20:23.820
- Description: The Ajax Login Registration WordPress plugin before 1.0.5 does not build password reset links from a trusted site URL, allowing unauthenticated attackers to make a victim's reset link point to a site they control and, once the victim clicks it, use the captured token to set the victim's password, including administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124800

### CVE-2026-124801 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T07:20:24.760
- Description: The Ajax Login Registration WordPress plugin before 1.0.5 does not properly validate password reset tokens, allowing unauthenticated attackers to reset the password of any user who has never requested a password reset, including administrators, when the site runs on PHP 7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124801

### CVE-2026-125730 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:20:25.580
- Description: The LiteSpeed Cache WordPress plugin before 7.9.4 does not restrict one of its CDN URL rewriting routines to genuine attribute values, so it can delete the markup that closes an attribute in the rendered page, and combined with unescaped comment author output this allows unauthenticated users whose comments are published to inject event-handler attributes that run JavaScript in the browser of any visitor, including a logged-in administrator, viewing front-end pages while CDN mapping with a wildcard original URL is enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125730

### CVE-2026-126533 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T07:20:26.420
- Description: A security issue was discovered in Kubernetes where an authenticated user who can create resources and control Services, Pods, or Nodes may be able to obtain the kube-controller-manager garbage collector's service account token. The garbage collector can get, list, watch, update, patch, and delete any resource in the cluster, including Secrets in every namespace. The issue is triggered by a crafted owner reference on an object the user creates; setting owner references requires no permission beyond creating the object. The garbage collector looks up the owner named in that reference through the k8s.io/client-go metadata client, and a crafted name can redirect the lookup to the pods, services, or nodes proxy subresource. Clusters are not affected if the garbage collector is disabled, if kube-controller-manager runs with --use-service-account-credentials=false and authenticates to the API server with a client certificate, or if kube-controller-manager cannot open network connections to anything other than the API server. Other components that pass user-controlled names or namespaces to the k8s.io/client-go metadata client may also be affected. This issue affects kube-controller-manager versions 1.37.0 through 1.37.3, 1.36.0 through 1.36.7, and 1.35.11 and earlier, back to at least 1.12.0, and k8s.io/client-go versions 0.37.0 through 0.37.3, 0.36.0 through 0.36.7, and 0.35.11 and earlier, back to at least 0.16.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126533

### CVE-2026-126674 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-09T07:20:26.693
- Description: The HelpGent  WordPress plugin before 3.1.6 does not validate the extension of files uploaded through a route available to unauthenticated users, allowing attackers to upload arbitrary files such as PHP scripts to the server and leading to remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126674

### CVE-2026-126690 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:20:26.833
- Description: The WP STAGING  WordPress plugin before 4.22.0 does not limit its table prefix placeholder rewrite to table names when importing a database during a backup restore or staging site creation, so the rewrite also changes row data and breaks the length prefixes of serialized values, allowing users with a role as low as subscriber to turn text stored in their own serialized user data into a PHP object of a class they choose once an administrator restores a backup or creates a staging site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126690

### CVE-2026-126691 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:20:26.980
- Description: The WP STAGING  WordPress plugin before 4.22.0 does not restrict its collation compatibility rewrite to table definitions when importing a database during a backup restore or staging site creation, so the rewrite also changes row data and breaks the length prefixes of serialized values, allowing users with a role as low as subscriber to turn text stored in their own serialized user data into a PHP object of a class they choose once an administrator restores a backup or creates a staging site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126691

### CVE-2026-127006 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T07:20:27.277
- Description: The Nexi XPay WordPress plugin before 8.5.0 does not sanitize and escape a parameter before outputting it back in a page served by one of its public REST routes, leading to a Reflected Cross-Site Scripting which could be used against high privilege users such as admin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127006

### CVE-2026-127023 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-09T07:20:27.570
- Description: The Coupon API WordPress plugin before 6.2.18 does not properly verify the API key on a public REST route, nor properly sanitise and escape a parameter before using it in a SQL query, allowing unauthenticated users to disclose the Coupon API WordPress plugin before 6.2.18's API key and configuration and perform SQL injection attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127023

### CVE-2026-128820 — HIGH (CVSS: 8.1)

- Published: 2026-12-09T07:20:27.927
- Description: The WP STAGING  WordPress plugin before 4.22.0 does not make a staging copy non-bootable when it deletes the copy's database tables, so WordPress core's installer becomes reachable again on the still web-served copy, allowing unauthenticated visitors to reinstall the copy with credentials of their choosing and, since the copy shares the live site's database credentials and sits inside the live web root, execute arbitrary PHP on the server hosting the live site. The exposed state persists when an administrator deletes a staging site while keeping its folder, and exists transiently during a full delete between the table removal and the file removal.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128820

### CVE-2026-128839 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-09T07:20:28.073
- Description: The Sirat Demo Importer WordPress plugin before 0.0.2 does not have authorisation and CSRF checks in an AJAX action, nor does it restrict where Sirat Demo Importer WordPress plugin before 0.0.2 archives are downloaded from, allowing any authenticated user, such as subscriber, to install an archive from an arbitrary URL and achieve remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128839

### CVE-2026-132624 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:20:32.810
- Description: The SiteOrigin Widgets Bundle plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 1.76.0 via the 'siteorigin_widget' shortcode. This is due to the Price Table widget using the shortcode-supplied 'design.theme' value as its template name without restricting the resolved path to the plugin's template directory. This makes it possible for unauthenticated attackers to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. Successful exploitation requires the Price Table widget to be enabled, and an administrator to approve a comment whose author name carries the shortcode so that it is rendered by a Recent Comments block placed in a widget area (such as a classic theme's sidebar or footer); the attacker cannot trigger the vulnerability on their own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132624

### CVE-2026-133417 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T07:20:34.367
- Description: The Seraphinite Accelerator plugin for WordPress is vulnerable to PHP Code Injection in all versions up to, and including, 2.31.2 via the 'seraph_accel/contPr/rpl/items/N/data' parameter. This is due to the settings serializer (_VarExport) mishandling a single quote that precedes a newline, which lets the value break out of the PHP string literal the plugin writes into wp-config.php, combined with a missing capability check on the settings save handler, which is protected only by a nonce. This makes it possible for authenticated attackers, with Subscriber-level access and above, to inject arbitrary PHP code into wp-config.php, which leads to remote code execution. Successful exploitation requires that wp-content/advanced-cache.php is a Batcache drop-in, so that the plugin stores its configuration in wp-config.php, that wp-config.php is writable by the web server, and that the plugin's block in wp-config.php is out of date, for example after an administrator changed the Site Address (URL) or added a site to a multisite network; in that state the plugin displays the full contents of wp-config.php, including the NONCE_KEY and NONCE_SALT values needed to compute the required nonce, to any logged-in user on any admin page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133417

### CVE-2026-135181 — HIGH (CVSS: 8.2)

- Published: 2026-12-09T07:20:35.807
- Description: The woocommerce-xcore-plugin WordPress plugin before 1.15.3 does not perform authorization checks on some of its REST API routes, allowing unauthenticated users to read draft and private content of any post type, create draft posts, and modify or unpublish any existing post, page or product.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135181

### CVE-2026-137719 — HIGH (CVSS: 7.3)

- Published: 2026-12-09T07:20:40.127
- Description: **unsupported-when-assigned** An uncontrolled Search Path Element in ASUS Touchpad driver package, allows a local, low-privileged user to execute arbitrary code with SYSTEM privileges via a crafted library placed in a user-writable installation staging directory. (This issue affects the following ASUS laptop models: X751MA/X751MD, T200TA, T300FA, X205TA/X205TAW, X453MA, T100TAF, UX303LAB/UX303LNB, T300CHI/T300CHIA, UX305FA, X553MA, T100TAL, X455LAB/X455LDB/X455LNB, TP550LAB/TP550LJ, TP300LA/TP300LD, Q502LAB, X751LAB/X751LDB/X751LNB, X751SA/X751SJ/X751SV, X555LAB/X555LDB/X555LNB, TP300LAB/TP300LDB/TP300LJ, Q302LAB, N551ZU, T100CHI, GL552JX, TP500LAB/TP500LB, N751JX/N751JW, UX301LAB, X555LJ/X555LB/X555LF, X302LA/X302LJ, X550MJ, X751MJ, X455LJ/X455LF/X455LB, N501JW, G501JW, X751LJ/X751LB/X751LX, X450MJ, N551JX/N551JW, T100TAN, G771JW, K401LB, K501LB/K501LX, X550JF/X550JX, UX305LA, E402MA/E502MA, T100HAF, UX303LB, G551JX/G551JW, N551JB, X555LI, Q551LB, X450JB, Z450LA, X555DA/X555DG, X555YA/X555YI, P552SJ/P452SJ/P452SA/P552SA, T100HA, Z550MA, E403SA, E202SA, UX303UA/UX303UB, T100HAN, GX700VO, E205SA, X751LJC, X751YI, X455YI/X455YA, X456UA/X456UJ/X456UF/X456UB, X556UA/X556UB/X556UJ/X556UF, GL552VW, N552VX, T301CA, X555UA/X555UJ/X555UB/X555UF, K501UB/K501UX, G752VL/G752VY/G752VT, UX305CA, X453SA/X553SA, N551VW, G551VW, Q503UA, E402SA/E502SA, X555SJ, Q552UB, TP300UA/Q302UA, GL752VW, X756UA/X756UB/X756UJ/X756UX, UX305UA, TP501UA/TP501UB, TP301UA/TP301UJ/Q303UA, N552VW, P453UA/P453UJ, K401UB, X302UA/X302UJ, P553UA/P553UJ, E200HA, N501VW, G501VW, N752VX, X550WA/X550WE/X550WAK/X550WEK, X540LA/X540LJ, X540SA/X540SAA, X540SC/X540SCA, PU403UA/PU403UF, X550ZE/X550ZA, P452LA/P452LJ, P552LA/P552LJ, X302UV, X456UAM/X456UV/X456UR/X456UQ, X556UAM/X556UQ/X556UR/X556UV, K501UQ/K501UXM/K501UW, X756UAM/X756UV, K401UQ, X756UQ/X756UXM/X756UW, T100CHIN, TP501UAM/TP501UQ, X540YA, X555QG/X555QA/X555BP/X555BA, X540UP, X550IU, X556UQK/X556UAK, K401UQK, X756UAK/X756UVK, X756UQK/X756UXK/X756UWK, TP501UAK/TP501UQK, P2540UA/P2540UV, P4540UQ, X556URK, E402BA/E402BP, B9440UA/B9440UAV, X550VQ, X751NA/X751NV, P2440UA/P2440UQ, X751BP, X550VXK, P5440UA/P5340UA/P5340UF/P5240UA/P5240UF/P5440UF, T103HAF, X550IK, E402WA, X411UF, W700G3P.)

Refer to the 'End-of-Life Notice for ASUS Touchpad Driver' section on the ASUS Security Advisory for more information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137719

### CVE-2026-137752 — HIGH (CVSS: 8.4)

- Published: 2026-12-09T07:20:41.190
- Description: Type confusion vulnerability in the key management module. Impact: Successful exploitation of this vulnerability may affect integrity and availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137752

### CVE-2026-137757 — HIGH (CVSS: 7.4)

- Published: 2026-12-09T07:20:42.490
- Description: Vulnerability of improper authentication in the update module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137757

### CVE-2026-137758 — HIGH (CVSS: 8.4)

- Published: 2026-12-09T07:20:42.713
- Description: SQL injection vulnerability in the media library module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137758
