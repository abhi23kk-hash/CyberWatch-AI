# Critical Vulnerability Watch

Generated: 2026-12-19 10:13 UTC
Records included: 46

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2025-8387 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-12T10:19:00.047
- Description: The Zombify plugin for WordPress is vulnerable to arbitrary file uploads due to missing file type validation in the zf_createFileFromChunks function in all versions up to, and including, 1.7.5. This makes it possible for unauthenticated attackers to upload arbitrary files on the affected site's server which may make remote code execution possible.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-8387

### CVE-2026-144121 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:02.323
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Swings Event Tickets Manager for WooCommerce event-tickets-manager-for-woocommerce allows Stored XSS.This issue affects Event Tickets Manager for WooCommerce: from n/a before 1.6.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144121

### CVE-2026-144123 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:02.523
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Passionate Programmer Peter WP Data Access wp-data-access allows Stored XSS.This issue affects WP Data Access: from n/a before 5.5.96.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144123

### CVE-2026-148655 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:03.263
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dhruvin Custom Payment Gateways for WooCommerce custom-payment-gateways-woocommerce allows Stored XSS.This issue affects Custom Payment Gateways for WooCommerce: from n/a before 2.3.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148655

### CVE-2026-148658 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:03.440
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPXPO WowStore product-blocks allows Stored XSS.This issue affects WowStore: from n/a before 4.6.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148658

### CVE-2026-148661 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:03.623
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP ManageNinja LLC Fluent Booking fluent-booking allows Stored XSS.This issue affects Fluent Booking: from n/a before 2.7.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148661

### CVE-2026-150288 — HIGH (CVSS: 7.7)

- Published: 2026-12-12T10:19:04.347
- Description: A flaw has been found in Imou LC-TA4D 3.010.0000000.1.R.250704. This affects an unknown part of the component RTSP OPTIONS Header Handler. This manipulation causes allocation of resources. The attack is possible to be carried out remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150288

### CVE-2026-150561 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:05.360
- Description: Cross-Site Request Forgery (CSRF) vulnerability in E-goi Smart Marketing SMS and Newsletters Forms smart-marketing-for-wp allows Cross Site Request Forgery.This issue affects Smart Marketing SMS and Newsletters Forms: from n/a before 5.2.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150561

### CVE-2026-150602 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:06.563
- Description: Node Version Manager (nvm) is a POSIX-compliant shell function for managing multiple node.js versions. In versions 0.14.0 through 0.41.0, nvm runs npm in the current directory, where npm applies the `.npmrc` of the project that directory belongs to. A repository or archive that contains an `.npmrc` can therefore configure npm when the user runs nvm commands inside it, without running any of its code: `nvm debug`, and `nvm use` with npm 8.11 through 10.5, let it choose the directory npm writes its debug log to; with npm 11 that log quotes attacker-chosen text, which runs as a command in the next interactive bash on systems whose `~/.bashrc` sources every file in `~/.bashrc.d`, and `nvm debug` can be made to print lines of another file the user can read; and with npm 7.0 through 8.2, which apply a project `.npmrc` even to global commands, `nvm install-latest-npm`, `nvm install --latest-npm`, `nvm reinstall-packages`, and the installation of `$NVM_DIR/default-packages` install packages from a registry the project chooses, running their install scripts. `install.sh` also ran the system npm in the current directory. Version 0.42.0 runs npm from `/`.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150602

### CVE-2026-150603 — HIGH (CVSS: 7.5)

- Published: 2026-12-12T10:19:06.777
- Description: Node Version Manager (nvm) is a POSIX-compliant shell function for managing multiple node.js versions. In versions 0.2.0 through 0.41.0, nvm downloads each node.js or io.js archive to a fixed path derived from its name, verifies its checksum there, and then uses it. curl opens its output file only when the response body begins, so the download of an earlier, still running `nvm install` of the same version can open that path after a later install has removed it, and write into it after the later install's checksum has passed, while the archive is extracted. The substituted archive is installed and run, and stays in the cache that `nvm install --offline` uses without a checksum. Exploitation requires an attacker who controls the archive downloads but not `SHASUMS256.txt`, such as a mirror (`NVM_NODEJS_ORG_MIRROR`) that serves archives from a different CDN, redirect target, or caching proxy than its checksums, and two overlapping installs of the same version, which the install lock in 0.40.7 and later prevents unless it was removed by `nvm cache clear`, taken over as stale, or deleted by hand. Version 0.42.0 downloads each archive into a new private temporary directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150603

### CVE-2026-150608 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T10:19:07.790
- Description: Node Version Manager (nvm) is a POSIX-compliant shell function for managing multiple node.js versions. In versions 0.2.0 through 0.41.0, `install.sh` installs nvm with git into a new directory by running `git clone` with the source URL. git first looks for a clone source as a path relative to the current directory, so when the installer runs in a directory containing a repository or bundle at the path the URL also names, such as `https:/github.com/nvm-sh/nvm.git` inside an untrusted checkout or extracted archive, that content is installed as nvm and runs in every shell that loads nvm. Version 0.42.0 initializes the repository and adds the source URL as its remote, which git always treats as a URL.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150608

### CVE-2026-92614 — HIGH (CVSS: 7.5)

- Published: 2026-12-12T10:19:08.010
- Description: The Events Manager – Calendar, Bookings, Tickets, and more! plugin for WordPress is vulnerable to Missing Authorization leading to Account Takeover in all versions up to, and including, 7.4.3 The vulnerability exists because the bundled OAuth 2.0 authorization server allows unauthenticated dynamic client registration with no host allow-list on redirect URIs, and the consent screen's `collect_params` function passes the attacker-supplied `client_name` parameter through `Support::guess_app_name()` without any sanitization or validation, rendering it verbatim as the trusted-looking application name in the "Connect \<client_name\>" heading while the actual redirect destination is never displayed to the victim. This makes it possible for unauthenticated attackers to register a malicious OAuth client pointing to an attacker-controlled host, then lure an already-logged-in user into approving a spoofed consent screen on the site's own legitimate domain — causing WordPress to issue a full, persistent Application Password that is silently delivered to the attacker and authenticates against every REST API endpoint the victim's role permits, resulting in complete account takeover when the victim holds administrator privileges. The issued Application Password is not scope-limited despite the advisory "events-manager:mcp" label shown on the consent screen, and it survives a victim-side password reset.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-92614

### CVE-2026-121654 — HIGH (CVSS: 8.1)

- Published: 2026-12-12T13:18:57.777
- Description: The Complianz | GDPR/CCPA Cookie Consent plugin for WordPress is vulnerable to unauthenticated Arbitrary File Read in versions up to, and including, 7.5.8 The cookie-blocker output filter scans rendered HTML for images with a regex but allows '|' as a quote delimiter. An unauthenticated user can submit a comment whose author name carries a pipe-quoted carrier URL. When the captured URL contains a google-maps service marker and the unanchored substring maps.googleapis.com/maps/api/staticmap, cmplz_download_to_site() fetches the attacker's server bytes server-side (no MIME check) and cmplz_create_webp() hands them to wp_get_image_editor()->save(image/webp). On an ImageMagick-6 stack with the SVG coder enabled, Imagick decodes the attacker SVG by magic bytes and its <image xlink:href="text:/path"> renders the named local file's text into a web-served .webp, which the unauthenticated attacker then fetches and reads/OCRs. This allows an attacker to read arbitrary files on the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121654

### CVE-2026-132253 — HIGH (CVSS: 7.5)

- Published: 2026-12-12T13:18:58.007
- Description: The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts Plugin plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.6.1.2 via the excelBasedConstruct function. This is due to missing file extension and content-type validation on the attacker-supplied source URL, combined with an unconditional file_put_contents write before the reader validates the response body. This makes it possible for authenticated attackers, with subscriber-level access and above, to upload files that may be executable, which makes remote code execution possible. Exploitation requires that an administrator has used the plugin's built-in Permissions screen to delegate the edit_tables or create_tables capability to a lower-privileged role such as Subscriber.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132253

### CVE-2026-148645 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T13:18:58.263
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pluginkollektiv Snitch snitch allows Stored XSS.This issue affects Snitch: from n/a before 1.2.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148645

### CVE-2026-148723 — HIGH (CVSS: 8.8)

- Published: 2026-12-12T13:18:58.450
- Description: Cross-Site Request Forgery (CSRF) vulnerability in WP ManageNinja LLC Fluent Booking fluent-booking allows Cross Site Request Forgery.This issue affects Fluent Booking: from n/a before 2.7.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148723

### CVE-2026-148733 — HIGH (CVSS: 8.8)

- Published: 2026-12-12T13:18:58.810
- Description: Cross-Site Request Forgery (CSRF) vulnerability in WebAppick Discount Rules for WooCommerce – Disco | Dynamic Pricing, Conditions, Bulk, Bundle, BOGO disco allows Cross Site Request Forgery.This issue affects Discount Rules for WooCommerce – Disco | Dynamic Pricing, Conditions, Bulk, Bundle, BOGO: from n/a before 1.4.36.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148733

### CVE-2026-148820 — HIGH (CVSS: 8.8)

- Published: 2026-12-12T13:18:59.000
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Extend Themes Kubio AI Page Builder kubio allows Cross Site Request Forgery.This issue affects Kubio AI Page Builder: from n/a through 2.9.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148820

### CVE-2026-150420 — HIGH (CVSS: 7.7)

- Published: 2026-12-12T13:19:00.307
- Description: A vulnerability has been found in Wavlink WL-WN570HA1B, WL-WN570HA2 and WL-WN575A3-B M_V260622/A3_V260724. This affects an unknown function of the file /cgi-bin/upload_settings.cgi of the component Upload Settings. The manipulation of the argument token leads to stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150420

### CVE-2026-9020 — HIGH (CVSS: 8.8)

- Published: 2026-12-12T13:19:01.040
- Description: The Simple User Registration plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 6.8 This is due to a missing role validation on the wp_field array before it is passed to wp_insert_user() in WPR_Register::create_user(), allowing the attacker-supplied 'role' key to be accepted without restriction. This makes it possible for unauthenticated attackers to register accounts with arbitrary roles, including administrator, leading to full site compromise.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-9020

### CVE-2026-148730 — HIGH (CVSS: 8.8)

- Published: 2026-12-12T17:19:19.030
- Description: Cross-Site Request Forgery (CSRF) vulnerability in John-Michael L'Allier Create mediavine-create allows Cross Site Request Forgery.This issue affects Create: from n/a before 3.2.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148730

### CVE-2026-150421 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-12T17:19:19.910
- Description: A vulnerability was found in WAVLINK WL-WN570HA1-B and WL-WN570HA2 M_V260622. This impacts an unknown function of the file /protocol.csp of the component Login Handler. The manipulation results in missing authentication. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150421

### CVE-2026-150638 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T17:19:21.467
- Description: changedetection.io before 0.60.3 contains a cross-site request forgery vulnerability because state-changing actions such as /delete, /settings/reset-api-key and /tags/delete_all are registered as GET routes without CSRF token or Origin checks. Attackers can lure a logged-in operator to a page navigating to these URLs to delete all watches, pause monitoring, mute notifications, regenerate API tokens, or remove backups.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150638

### CVE-2026-150640 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:21.870
- Description: Soul before 0.14.3 contains an uncaught exception vulnerability that allows unauthenticated remote attackers to terminate the server process with one malformed WebSocket frame. Attackers can send a protocol-violating frame, such as an unmasked client frame, triggering an unhandled error event that shuts down the REST API and subscriptions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150640

### CVE-2026-150641 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T17:19:22.053
- Description: Soul before 0.14.3 contains an allocation of resources without limits vulnerability in its WebSocket server that allows attackers with table read access to exhaust memory and CPU. Attackers can open thousands of subscriptions so broadcastToTable() amplifies each row write, or stream 100 MiB frames over many connections to crash the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150641

### CVE-2026-150642 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T17:19:22.227
- Description: Soul before 0.14.3 contains an allocation of resources without limits vulnerability that allows attackers with table read access to block the server via an unbounded _limit parameter. Attackers can send concurrent GET requests to /api/tables/{name}/rows with huge _limit values, forcing synchronous full-table scans that stall the event loop and exhaust process memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150642

### CVE-2026-150644 — HIGH (CVSS: 8.6)

- Published: 2026-12-12T17:19:22.570
- Description: Hanko before 3.2.2 contains a use of default cryptographic key vulnerability that allows unauthenticated attackers to take over accounts on deployments that do not set secret_keys. Attackers can forge third-party OAuth state with a chosen redirect_to and code_verifier to capture a victim's hanko_token and redeem it for a session.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150644

### CVE-2026-150648 — HIGH (CVSS: 7.1)

- Published: 2026-12-12T17:19:23.350
- Description: SGLang 0.5.9 through 1.0.0 with the Mori disaggregation backend contains a missing authentication vulnerability in MoriKVManager's bootstrap worker, which accepts REGISTER and TRANSFER messages from any peer. Network-adjacent attackers can read the ZMQ socket address from the bootstrap /route endpoint and send uncapped registration frames to exhaust prefill memory or forge transfer entries.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150648

### CVE-2026-150649 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-12T17:19:23.550
- Description: Letta through 0.16.8 contains an insecure default configuration in compose.yaml that exposes the letta_db PostgreSQL superuser on port 5432 with default letta/letta credentials. Remote unauthenticated attackers can log in to read and modify every tenant's agents, messages and secrets, and run OS commands via COPY FROM PROGRAM.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150649

### CVE-2026-150650 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:23.757
- Description: openIMIS before 26.10.2 and 1.8.1 contains a path traversal vulnerability in the reportbro/preview endpoint, letting attackers read arbitrary files through an unvalidated key parameter. Attackers can supply absolute paths or '..' sequences, unauthenticated before openimis-be-report 1.8.0, to read files like /proc/self/environ and obtain database and cache credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150650

### CVE-2026-150652 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:24.127
- Description: league/commonmark from 0.6.0 before 2.9.1 contains a regular expression denial of service vulnerability in the FencedCodeStartParser backtick fence pattern that allows unauthenticated attackers to exhaust CPU. Attackers can submit a long Markdown line of backticks, filler text and one trailing backtick, triggering quadratic backtracking that consumes about 27 seconds of CPU per request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150652

### CVE-2026-150653 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:24.307
- Description: League CommonMark from 2.6.0 before 2.9.1 contains a denial of service vulnerability in DelimiterStack::processDelimiters because delimiter processor cache keys embed raw run lengths, leaving the key space unbounded. Unauthenticated attackers can submit about 800 KB of asterisks with many distinct run lengths, forcing full opener rescans and consuming roughly 27 seconds of CPU per request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150653

### CVE-2026-150654 — HIGH (CVSS: 8.2)

- Published: 2026-12-12T17:19:24.487
- Description: WWBN AVideo through 29.14.0 contains a missing authorization vulnerability in its shipped NGINX configuration that allows unauthenticated attackers to access password-protected live streams by requesting /live HLS resources directly. Attackers who know a stream path can download the .m3u8 playlist, AES-128 key files, and segments, bypassing Live password protection and HLS encryption.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150654

### CVE-2026-150663 — HIGH (CVSS: 8.5)

- Published: 2026-12-12T17:19:26.207
- Description: PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability because JsonConverter.json2object passes stored JSON 'data' fields to eval(). Attackers can embed a Python expression in an HDF5 node attribute of a crafted .h5 file and execute code with the user's privileges when the file is opened or browsed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150663

### CVE-2026-150664 — HIGH (CVSS: 8.5)

- Published: 2026-12-12T17:19:26.397
- Description: PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains an insecure deserialization vulnerability in load_layout_state() that uses pickle.load() on dock layout files. Attackers can trick a user into loading a crafted .dock file through the Dashboard 'Load layout' action to execute Python code with that user's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150664

### CVE-2026-150665 — HIGH (CVSS: 8.5)

- Published: 2026-12-12T17:19:26.660
- Description: PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability in the XML settings reader, which passes parameter attributes to eval() in elt_to_dict and set_txt_from_elt. Attackers can trick users into loading crafted preset or settings XML files with malicious limits, states, list, color, dict or date values to execute Python code with the user's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150665

### CVE-2026-150666 — HIGH (CVSS: 8.3)

- Published: 2026-12-12T17:19:26.837
- Description: OpenEMR from 7.0.1 before 8.4.0 contains a token replay vulnerability in OneTimeAuth.php that allows unauthenticated attackers to reuse service_auth tokens because enforce_onetime_use and max_access_count are never checked. Attackers who obtain a used token from email, Referer headers, logs, or browser history can resubmit it to /portal/index.php until expiry to open patient-portal sessions exposing PHI.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150666

### CVE-2026-150669 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:27.387
- Description: Nezha Dashboard from 2.1.0 before 2.6.0 contains an incorrect authorization vulnerability in createCron and updateCron that allows personal access token holders to schedule commands without the nezha:cron:exec scope. Attackers with a token scoped only to nezha:cron:write can create or modify cron tasks via POST /api/v1/cron or PATCH /api/v1/cron/{id} to run shell commands on reachable agent servers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150669

### CVE-2026-150670 — HIGH (CVSS: 7.6)

- Published: 2026-12-12T17:19:27.587
- Description: Nezha Dashboard before 2.6.0 contains a cross-site request forgery vulnerability that allows unauthenticated attackers to bind their OAuth2 identity to a victim's account because bind state is not tied to the initiating user. Attackers can start a bind flow and induce a logged-in victim to complete the /api/v1/oauth2/callback request with the attacker's state and code, then sign in as the victim.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150670

### CVE-2026-150671 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:27.773
- Description: Nezha Dashboard before 2.6.0 contains a memory exhaustion vulnerability in ServeNAT that allows unauthenticated attackers to crash the process by sending oversized NAT request bodies. Attackers can send large or many concurrent requests to enabled NAT routes, which NewRequestWrapper buffers entirely in memory without limits, exhausting Dashboard memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150671

### CVE-2026-150674 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-12T17:19:28.417
- Description: better-auth 1.3.7 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability in the emailOTP plugin that allows unauthenticated attackers to reset victims' passwords. Attackers controlling an accent-variant email address can request a reset via requestPasswordResetEmailOTP or forgetPasswordEmailOTP on accent-insensitive databases, receiving the victim's OTP to take over the account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150674

### CVE-2026-150675 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-12T17:19:28.610
- Description: @better-auth/electron 1.5.0-beta.12 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability that lets attackers skip two-factor authentication using desktop authorization codes issued before the second factor. Attackers who know a user's password can complete the first factor in the desktop sign-in flow and exchange the code at the electron token endpoint for a full session.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150675

### CVE-2026-150677 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:28.977
- Description: PdfPig through 0.1.16 contains an uncontrolled recursion vulnerability in Page.GetOptionalContentsRecursively that allows attackers to crash applications by supplying deeply nested marked content. Attackers can craft a PDF page content stream with deeply nested BDC or BMC operators to trigger an uncatchable StackOverflowException, terminating the process reading optional content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150677

### CVE-2026-150678 — HIGH (CVSS: 7.3)

- Published: 2026-12-12T17:19:29.147
- Description: Gitoxide gix before 0.91.0 contains a trust bypass vulnerability in ThreadSafeRepository::open_from_paths that keeps repository-local config at full trust after worktree-induced trust demotion. Attackers supplying a repository with a foreign or missing worktree can have filter drivers, core.sshCommand, or credential.helper honored, executing commands during checkout or filtering.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150678

### CVE-2026-150680 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T17:19:29.547
- Description: OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Comlink Telehealth module's moduleConfig.php that allows any authenticated user to overwrite telehealth configuration. Attackers can post a modified videoApiUri and registrationUri to redirect telehealth video sessions and capture the clinic's Comlink API credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150680

### CVE-2026-150681 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-12T17:19:29.733
- Description: Incus before 7.7.0 contains a project restriction bypass vulnerability in AllowProfileUpdate and allowInstanceUpdate that allows restricted project users to store blocked configuration by exploiting a rename race. Attackers can rename a profile away and back around a PUT/PATCH to store raw.lxc keys, running commands as root on the host or crashing the daemon.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150681
