# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-08 03:41 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-119000 — MEDIUM (CVSS: 5.0)

- Published: 2026-12-01T04:17:18.160
- Description: DoS vulnerability in the image codec module. Impact: Successful exploitation of this vulnerability may affect availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119000

### CVE-2026-119001 — HIGH (CVSS: 8.4)

- Published: 2026-12-01T04:17:18.313
- Description: OOB write vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affect availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119001

### CVE-2026-119002 — HIGH (CVSS: 8.4)

- Published: 2026-12-01T04:17:18.437
- Description: OOB read vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119002

### CVE-2026-119010 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-01T04:17:18.563
- Description: Race condition vulnerability in the DSoftBus module. Impact: Successful exploitation of this vulnerability will affect availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119010

### CVE-2026-121474 — LOW (CVSS: 3.3)

- Published: 2026-12-01T04:17:18.930
- Description: A flaw was found in sequoia-net. When inserting a certificate into a Web Key Directory (WKD) or creating a policy file, the application opens and writes to destination files without checking for symbolic links. In environments where certificate directories are shared between users, a local attacker could create a symbolic link, causing another user updating the certificate store to overwrite or truncate arbitrary files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121474

### CVE-2026-121475 — LOW (CVSS: 3.8)

- Published: 2026-12-01T04:17:19.087
- Description: A flaw was found in openpgp-cert-d. When acquiring a write lock, the application opens and truncates the lock file without verifying whether it is a symbolic link (a reference pointing to another file). In environments where a certificate directory is shared among multiple users, a local attacker can replace the write lock file with a symbolic link targeting another file. When a different user subsequently updates the certificate store, the targeted file is truncated, leading to unintended data loss or corruption.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121475

### CVE-2026-121476 — LOW (CVSS: 3.8)

- Published: 2026-12-01T04:17:19.243
- Description: A flaw was found in openpgp-cert-d. When updating a certificate, the application opens the certificate file for writing without checking for symbolic links (symlinks). In environments where a certificate directory is shared between users, a local attacker could replace a certificate file with a symlink pointing to an arbitrary file. This can lead to unauthorized file modification, causing another user updating the certificate store to inadvertently overwrite or alter files of the attacker's choice.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121476

### CVE-2026-121477 — LOW (CVSS: 3.8)

- Published: 2026-12-01T04:17:19.397
- Description: A flaw was found in openpgp-cert-d. When reading a certificate, the component opens and reads the certificate file without verifying whether it is a symbolic link. In an environment where a certificate directory is shared between users, a local attacker could create a symbolic link pointing to a file outside the directory. When another user reads that certificate, this can lead to unauthorized information disclosure of the targeted file's contents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121477

### CVE-2026-139983 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T04:17:19.927
- Description: A vulnerability was identified in walinejs Waline up to 1.43.4. This issue affects some unknown processing. Such manipulation of the argument mail leads to sql injection. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139983

### CVE-2026-139984 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T04:17:20.227
- Description: A weakness has been identified in walinejs Waline up to 1.43.6. The affected element is an unknown function of the component OAuth Login Callback Handler. Executing a manipulation of the argument Type can lead to improper input validation. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139984

### CVE-2026-140040 — HIGH (CVSS: 8.6)

- Published: 2026-12-01T04:17:20.420
- Description: A vulnerability was detected in WAVLINK WL-WN530BE1-A M30BE1_V251117. The affected element is the function port_forward of the file /protocol.csp of the component ioos. Performing a manipulation of the argument Name results in os command injection. Remote exploitation of the attack is possible. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140040

### CVE-2026-140041 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T04:17:20.630
- Description: A flaw has been found in WAVLINK WL-WN530BE1-A M30BE1_V251117. The impacted element is the function FUN_0001f94c of the file /protocol.csp of the component ioos. Executing a manipulation of the argument mac can lead to os command injection. It is possible to launch the attack on the local host. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140041

### CVE-2025-7377 — MEDIUM (CVSS: 5.2)

- Published: 2026-12-01T05:18:21.350
- Description: Information Exposure Vulnerability in Storage Virtualization OS.

This issue affects Hitachi Virtual Storage Platform 5100, 5500, 5100H, 5500H, 5200, 5600, 5200H, 5600H: before GUM Ver. 90-09-28/00, SVP Ver. 90-09-28/00; Hitachi Virtual Storage Platform E390, E590, E790, E990, E1090, E390H, E590H, E790H, E1090H: before GUM Ver. 93-07-27/00，SVP Ver. 93-07-27-X0/00; Hitachi Virtual Storage Platform G130, G150, G350, G370, G700, G900, F350, F370, F700, F900: before GUM Ver. 88-08-21/00, SVP Ver. 88-08-19-XX/00; Hitachi Virtual Storage Platform G100, G200, G400, G600, G800: before SVP Ver. 83-06-28-X0/00; Hitachi Virtual Storage Platform G1000, F1000, F1500: before SVP Ver. 80-06-95/00; Hitachi Virtual Storage Platform One Block 23, One Block 24, One Block 26, One Block 28: before ESM Ver. A3-04-21/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-7377

### CVE-2026-119003 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-01T05:18:24.233
- Description: OOB read vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119003

### CVE-2026-119006 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-01T05:18:24.367
- Description: Permission control vulnerability in the network management module. Impact: Successful exploitation of this vulnerability may affect availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119006

### CVE-2026-119007 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-01T05:18:24.500
- Description: Race condition vulnerability in the location service module. Impact: Successful exploitation of this vulnerability will affect availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119007

### CVE-2026-119008 — MEDIUM (CVSS: 6.2)

- Published: 2026-12-01T05:18:24.623
- Description: Vulnerability of improper data management in the location service module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119008

### CVE-2026-11550 — MEDIUM (CVSS: 4.9)

- Published: 2026-12-01T05:18:24.753
- Description: Insertion of Sensitive Information into Log File in Hitachi Disk Array Systems.

This issue affects Hitachi Virtual Storage Platform One Block 28: before DKC MAIN A3-05-42-x0/00, ESM A3-05-42/00; Hitachi Virtual Storage Platform One Block 26: before DKC MAIN A3-05-42-x0/00, ESM A3-05-42/00; Hitachi Virtual Storage Platform One Block 24: before DKC MAIN A3-05-42-x0/00, ESM A3-05-42/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-11550

### CVE-2026-140042 — HIGH (CVSS: 8.6)

- Published: 2026-12-01T05:18:40.367
- Description: A vulnerability has been found in WAVLINK WL-WN530BE1-A M30BE1_V251117. This affects the function FUN_0001f94c of the file /protocol.csp of the component ioos. The manipulation of the argument device_name leads to stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140042

### CVE-2026-140043 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T05:18:40.660
- Description: A vulnerability was found in frangoteam FUXA up to 1.3.5. This impacts the function updateDeviceValues of the file server/runtime/index.js of the component Socket.IO Runtime. The manipulation results in denial of service. The attack may be performed from remote. The exploit has been made public and could be used. Upgrading to version 1.3.6 will fix this issue. The patch is identified as 6f8a0dfd00a23279160a8711a44940ef38ea6a3c. Upgrading the affected component is recommended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140043

### CVE-2026-140050 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T05:18:40.900
- Description: A vulnerability has been found in NASA Trick up to 25.1.1. Affected by this vulnerability is the function Trick::MonteCarlo::handle_initialization of the file trick_source/sim_services/MonteCarlo/MonteCarlo_receive_results.cpp of the component Monte Carlo Master TCP Results Listener. The manipulation leads to stack-based buffer overflow. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140050

### CVE-2026-140051 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T05:18:41.127
- Description: A vulnerability was found in g-mr SmartCall 1.0.9. Affected by this issue is the function online of the file smart-upms/smart-user/src/main/java/com/qidiangk/smart/user/controller/UserController.java of the component Smart-user User-Online API. The manipulation of the argument userId results in improper access controls. The attack may be launched remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140051

### CVE-2026-140052 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T05:18:41.423
- Description: A vulnerability was identified in g-mr SmartCall up to 1.0.9. This vulnerability affects the function token of the file smart-maxkb/src/main/java/com/qidiangk/smart/maxkb/controller/TokenController.java of the component smart-maxkb. Such manipulation leads to information disclosure. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140052

### CVE-2026-34869 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-01T05:18:41.797
- Description: Insertion of Sensitive Information into Log File in Hitachi Disk Array Systems.


This issue affects Hitachi Virtual Storage Platform One Block 28: before DKC MAIN A3-05-21-40/00, ESM A3-05-21/00; Hitachi Virtual Storage Platform One Block 26: before DKC MAIN A3-05-21-40/00, ESM A3-05-21/00; Hitachi Virtual Storage Platform One Block 24: before DKC MAIN A3-05-21-40/00, ESM A3-05-21/00; Hitachi Virtual Storage Platform One Block 85: before DKC MAIN A0-05-41-00/01, ESM A0-05-41/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-34869

### CVE-2026-34870 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-01T05:18:41.950
- Description: Allocation of Resources Without Limits or Throttling in Hitachi Disk Array Systems.

This issue affects Hitachi Virtual Storage Platform One Block 28: before DKC MAIN A3-05-21-40/00, ESM A3-05-21/00; Hitachi Virtual Storage Platform One Block 26: before DKC MAIN A3-05-21-40/00, ESM A3-05-21/00; Hitachi Virtual Storage Platform One Block 24: before DKC MAIN A3-05-21-40/00, ESM A3-05-21/00; Hitachi Virtual Storage Platform One Block 85: before DKC MAIN A0-05-41-00/01, ESM A0-05-41/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-34870

### CVE-2026-41531 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-01T05:18:42.113
- Description: Improper Validation of Integrity Check Value in Hitachi Disk Array Systems.

This issue affects Hitachi Virtual Storage Platform One Block 28: before DKC MAIN A3-05-42-40/00, ESM A3-05-42/00; Hitachi Virtual Storage Platform One Block 26: before DKC MAIN A3-05-42-40/00, ESM A3-05-42/00; Hitachi Virtual Storage Platform One Block 24: before DKC MAIN A3-05-42-40/00, ESM A3-05-42/00; Hitachi Virtual Storage Platform One Block 85: before DKC MAIN A0-05-42-00/00, ESM A0-05-42/00; Hitachi Virtual Storage Platform E390, E590, E790, E990, E1090, E390H, E590H, E790H, E1090H: before DKC MAIN 93-07-31-x0/00, GUM 93-07-30/00; Hitachi Virtual Storage Platform F350, F370, F700, F900, G130, G150, G350, G370, G700, G900: before DKC MAIN 88-08-21-x0/00, GUM 88-08-24/00.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-41531

### CVE-2026-123085 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-01T06:17:23.323
- Description: The WPvivid Plugins Pro plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 2.2.53 via the 'file_name' parameter. This makes it possible for authenticated attackers, with Subscriber-level access and above, to read the contents of arbitrary files on the server, which can contain sensitive information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123085

### CVE-2026-124997 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-01T06:17:23.540
- Description: The WP Remote Users Sync plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in versions up to, and including, 2.3.0. The `handle_notification()` function in the Password sync action resolves the target user exclusively by login string via `get_user_by('login', $data['username'])` and performs no cross-site identity attestation — such as email, numeric ID, or UUID mapping — and no role parity check before passing the peer-supplied password to `wp_set_password()`, meaning a signed low-privilege password-reset event is blindly applied to any higher-privileged local account that shares the same login name. This makes it possible for authenticated attackers with Subscriber-level access on the source site to overwrite the password hash of an Administrator account on the target peer site that shares the attacker's `user_login`, then authenticate as that Administrator to gain full administrative control of the target site. Exploitation requires both sites to be intentionally configured as trusted peers with the Password sync direction enabled, public Subscriber registration open on the source site, and an Administrator account on the target site sharing the exact `user_login` of the attacker's Subscriber account on the source site. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124997

### CVE-2026-130037 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T06:17:23.707
- Description: The Hippoo Mobile App for WooCommerce plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 1.13.0. This is due to `hippoo_rest_re_register_external_routes()` re-registering every non-Hippoo REST route — including the core `/wp/v2/users` endpoint — under the plugin's own `/wc-hippoo/v1/ext` namespace while replacing each route's original `permission_callback` with `'__return_true'` via `hippoo_permissions_override_extension_permission_callback()`, which discards all original capability checks whenever the current user's role has 'Access extensions' enabled and an empty per-role extension allowlist. This makes it possible for authenticated attackers with Subscriber-level access and above to send a single authenticated PUT request to `/wp-json/wc-hippoo/v1/ext/wp/v2/users/1` with a new password, which `WP_REST_Users_Controller::update_item()` accepts and persists without any capability check, allowing the attacker to take over the administrator account and obtain full Administrator capabilities including `manage_options`, `edit_plugins`, and `promote_users`. The vulnerable condition — an empty per-role extension allowlist — is the natural default state when a site administrator enables 'Access extensions' in Hippoo's Role & permissions tab without selecting specific extension slugs, meaning this is exploitable in typical plugin configurations rather than only specially crafted ones. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130037

### CVE-2026-131579 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T06:17:23.877
- Description: The Hippoo Mobile App for WooCommerce plugin for WordPress is vulnerable to Missing Authorization via the `wc-hippoo/v1/ext/wp/v2/settings` REST endpoint in all versions up to, and including, 1.13.0. This is due to the `hippoo_rest_re_register_external_routes()` function copying every non-Hippoo REST route — including WordPress core routes such as `/wp/v2/settings`, `/wp/v2/users`, `/wp/v2/plugins`, and `/wp/v2/themes` — into the `wc-hippoo/v1/ext/` namespace and replacing each route's `permission_callback` with `__return_true` via the `hippoo_extension_permission_check` filter whenever the requesting role has `access_extensions` enabled and the extensions allowlist is empty, without re-applying the original core route's capability requirement. This makes it possible for authenticated attackers with subscriber-level access and above to modify arbitrary `manage_options`-gated site options — including `blogname`, `blogdescription`, and any other setting exposed by the WordPress core REST Settings controller — effectively granting administrator-equivalent control over all core REST endpoints mirrored into the plugin's namespace. Exploitation requires that an administrator has configured the attacker's role in the Hippoo Role & Permissions screen with both "Enable access" and "Access extensions" enabled, and that the "Limit to selected extensions" allowlist is empty, which is the default state on sites without any Hippoo extension plugins installed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131579

### CVE-2026-132227 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-01T06:17:24.030
- Description: The ShopLentor – All-in-One WooCommerce Growth & Store Enhancement Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'customlabel_days' parameter in all versions up to, and including, 3.5.9 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with author-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires Elementor to be active and a WooCommerce product on sale with an active sale end date included in the widget query, so that the countdown block renders and the injected attribute is emitted.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132227

### CVE-2026-133420 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-01T06:17:24.207
- Description: The WP Job Portal – AI-Powered Recruitment System for Company or Job Board website plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'category' parameter in all versions up to, and including, 2.9.1 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The JavaScript injection vectors (category and company attributes) bypass the plugin's wp_kses() filter entirely because the inline script is emitted through wp_add_inline_script() in a separate pipeline that wp_kses() never processes, while the moduleheight attribute escapes the style attribute and survives wp_kses() because WPJOBPORTAL_ALLOWED_TAGS explicitly permits onmouseover, onclick, and onmouseout on div elements.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133420

### CVE-2026-135625 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T06:17:26.323
- Description: The Simple Download Monitor plugin for WordPress is vulnerable to Path Traversal in all versions up to, and including, 4.1.5 via the `sdm_upload` parameter. The vulnerability exists because `SDM_Utils_File_System_Related::get_uploaded_file_path_from_url()` strips a fixed number of characters from the stored download URL without verifying the URL begins with the expected `$wp_content_url` prefix, performs no post-`realpath()` containment check to confirm the resolved path stays within the sdm-uploads directory, and relies on `SDM_File_Protection_Handler::contains_protected_dirname()` — a substring regex that matches `uploads/sdm-uploads` anywhere in the URL rather than enforcing a structural prefix — while `esc_url_raw()` on the save path leaves `../` sequences intact. This makes it possible for authenticated attackers with Administrator-level access (or lower, if the site owner has reduced the plugin's "Admin Dashboard Access Permission" setting) to store a crafted traversal URL in an sdm_downloads post's `sdm_upload` field, enabling any unauthenticated visitor to subsequently stream non-PHP server files outside the uploads directory — including `.bak`, `.log`, `.sql`, `.sqlite`, `.conf`, `.ini`, `.inc`, and `.zip` files such as wp-config.php backups, database dumps, and debug logs — via a single GET request to `/?sdm_process_download=1&download_id=N`. PHP, CGI, and executable file extensions are blocked by the plugin's extension blocklist, but that blocklist does not cover the file types listed above, and no authentication or capability check is enforced at the download-streaming endpoint.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135625

### CVE-2026-140053 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-01T06:17:50.323
- Description: A weakness has been identified in g-mr SmartCall up to 1.0.9. Impacted is the function queryUserByLoginId of the file UserClientController.java of the component smart-user. Executing a manipulation of the argument loginId can lead to improper access controls. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140053

### CVE-2026-140056 — LOW (CVSS: 2.0)

- Published: 2026-12-01T06:17:50.593
- Description: A security vulnerability has been detected in yangzongzhuan RuoYi up to 4.8.3. The affected element is the function menuItem of the file ruoyi-admin/src/main/resources/static/ruoyi/index.js of the component Menu Management Sidebar Tab Renderer. The manipulation of the argument menuName leads to cross site scripting. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140056
