# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-26 18:58 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2025-15704 — LOW (CVSS: 3.5)

- Published: 2026-12-20T18:54:16.100
- Description: The Countdown Timer & CountUp, Sales Countdown for WooCommerce WordPress plugin before 3.1.0 does not sanitise and escape some of its widget settings, which could allow high privilege users such as administrators to perform Stored Cross-Site Scripting attacks even when the unfiltered_html capability is disallowed, for example in a multisite setup.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-15704

### CVE-2026-100742 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:05:13.073
- Description: The miniOrange OTP Login, Verification and SMS Notifications WordPress plugin before 5.5.8 does not require any password or one-time-code verification on one of its passwordless login flows, allowing unauthenticated attackers to log in as any user, including administrators, by supplying only a valid username. Exploitation requires the miniOrange OTP Login, Verification and SMS Notifications WordPress plugin before 5.5.8 to be configured for OTP-only login with its delayed-OTP option enabled, and the targeted user to have completed a legitimate OTP login within the configured delay window.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-100742

### CVE-2026-102575 — HIGH (CVSS: 8.7)

- Published: 2026-12-20T20:07:59.603
- Description: IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling File Gateway 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2 could allow a remote authenticated attacker to execute arbitrary SQL commands due to improper neutralization of special elements used in an SQL command.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102575

### CVE-2026-103477 — Unknown (CVSS: N/A)

- Published: 2026-12-20T20:08:56.743
- Description: Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103477

### CVE-2026-103759 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:09:13.973
- Description: FreeRDP from 3.32.0 before 3.34.0 contains an unbounded channel reassembly vulnerability in ChannelPduTracker for SHOW_PROTOCOL channels like cliprdr, rdpdr, and rail. Authenticated clients can send fragmented messages with FIRST but no LAST flag, causing the server to retain every byte until session end and exhaust memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103759

### CVE-2026-105082 — LOW (CVSS: 2.0)

- Published: 2026-12-20T20:10:39.587
- Description: FreeRDP from 2.0.0 before 3.34.0 contains a 32-bit integer overflow in remdesk_send_ctl_authenticate_pdu() that wraps the PDU allocation size. A malicious Remote Assistance server with a crafted .msrcIncident file can shrink the heap buffer and write attacker-controlled ticket data, corrupting the heap and crashing the client.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105082

### CVE-2026-105136 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-20T20:10:44.470
- Description: FreeRDP before 3.34.0 contains an integer overflow in the cliprdr FILECONTENTS_RESPONSE length computation that leads to a heap buffer overflow. A malicious RDP server can send a FILECONTENTS_REQUEST with a large cbRequested value, wrapping the allocation size and writing roughly 4 GiB past the buffer to crash the client.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105136

### CVE-2026-105200 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-20T20:10:52.417
- Description: The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce WordPress plugin before 2.0.0 does not sanitise or escape a department field submitted through one of its HR REST API routes before storing it and later outputting it on an administrative screen, allowing users with a ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce WordPress plugin before 2.0.0-specific HR management role to inject arbitrary web scripts that execute when any higher-privileged user, including an administrator, views that screen.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105200

### CVE-2026-105201 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-20T20:10:52.520
- Description: The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce WordPress plugin before 2.0.0 does not sanitise or escape a transaction field submitted through its accounting REST API before storing it and rendering it back in the accounting views, allowing users with the ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce WordPress plugin before 2.0.0's Accounting Manager role to inject arbitrary web scripts that execute when any user, including an administrator, opens the affected transaction.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105201

### CVE-2026-105202 — LOW (CVSS: 2.7)

- Published: 2026-12-20T20:10:52.617
- Description: The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce WordPress plugin before 2.0.0 does not perform capability or ownership checks before returning employee HR records, allowing any authenticated user holding its low-privilege staff role to read other employees' salary history and personal data by enumerating record identifiers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105202

### CVE-2026-105393 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:11:07.420
- Description: The Asset CleanUp: Page Speed Booster WordPress plugin before 1.4.0.7 does not escape a user-supplied asset handle before reflecting it into an admin-bar menu that is rendered as raw HTML, allowing unauthenticated attackers to run arbitrary web scripts in the session of a high privilege user, such as an administrator, who is tricked into opening a crafted link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105393

### CVE-2026-105395 — LOW (CVSS: 3.7)

- Published: 2026-12-20T20:11:07.617
- Description: The Asset CleanUp: Page Speed Booster WordPress plugin before 1.4.0.7 does not prevent user-submitted content from containing an internal marker string that it later searches for and strips from the whole rendered page, allowing unauthenticated users to remove legitimate page content for all visitors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105395

### CVE-2026-105462 — HIGH (CVSS: 7.2)

- Published: 2026-12-20T20:11:11.770
- Description: IBM Sterling File Gateway 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2, and IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2 are vulnerable to persistent cross-site scripting.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105462

### CVE-2026-106467 — LOW (CVSS: 2.7)

- Published: 2026-12-20T20:12:37.133
- Description: The Code Snippets WordPress plugin before 4.2.0 does not check whether the author of a post is allowed to manage snippets before rendering a snippet's source code through its shortcodes, allowing users with a role as low as Contributor to read the code of any snippet, including inactive ones and, on multisite, network-wide ones.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-106467

### CVE-2026-107236 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:13:09.067
- Description: The Backup and Staging by WP Time Capsule WordPress plugin before 1.22.30 does not prevent unauthenticated access to a restore helper it copies into the web root during a restore, and it builds a PHP configuration file from unsanitised request input which it then includes, allowing unauthenticated attackers to execute arbitrary code on sites where a restore has been performed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107236

### CVE-2026-107374 — HIGH (CVSS: 8.8)

- Published: 2026-12-20T20:13:20.587
- Description: IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote authenticated attacker to read and write arbitrary files due to improper limitation of a pathname to a restricted directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107374

### CVE-2026-107499 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:13:29.887
- Description: The Drag and Drop Multiple File Upload for Contact Form 7 WordPress plugin before 1.4.2 does not adequately restrict the file types that can be uploaded through one of its upload modes, relying on an incomplete blacklist of file extensions, which makes it possible for unauthenticated attackers to upload a file that the browser renders as active content from the site's own origin, leading to Stored Cross-Site Scripting that executes in the session of a logged-in user, such as an administrator, who opens it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107499

### CVE-2026-107741 — MEDIUM (CVSS: 4.4)

- Published: 2026-12-20T20:13:46.827
- Description: The Search & Replace WordPress plugin before 3.2.5 does not verify the origin of the database backup files it serves for download and names them identically for every site of a multisite network, allowing an administrator of one subsite to download another site's database backup, including the password hashes of all network users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107741

### CVE-2026-108369 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:14:21.280
- Description: IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote attacker to obtain sensitive information due to improper authentication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-108369

### CVE-2026-108370 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-20T20:14:21.467
- Description: IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote unauthenticated attacker to execute arbitrary code on the system due to the deserialization of untrusted data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-108370

### CVE-2026-110027 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:18:28.090
- Description: The Testimonial Slider WordPress plugin before 1.3.4 does not validate a nonce when importing its settings and does not sanitise or escape the imported values, which could allow attackers to make a logged-in administrator import crafted settings through a forged request, leading to Stored XSS that executes in the administrator's session and for site visitors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110027

### CVE-2026-110028 — MEDIUM (CVSS: 4.7)

- Published: 2026-12-20T20:18:28.210
- Description: The Kama Click Counter WordPress plugin before 4.2.0 does not validate the destination of a user-supplied redirect, allowing unauthenticated attackers to craft links that redirect visitors to arbitrary external websites for phishing or malware distribution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110028

### CVE-2026-110038 — LOW (CVSS: 2.3)

- Published: 2026-12-20T20:18:29.143
- Description: The OCSP responder certificate's signature previously was not properly checked. The OCSP responder feature is off by default. wolfSSL versions before 5.9.4 are affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110038

### CVE-2026-111480 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-20T20:20:31.113
- Description: Doing pause or unpause of a transfer from within the write callback could
 result in a heap use-after-free and potentially a double-free.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111480

### CVE-2026-111481 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-20T20:20:31.743
- Description: When writing a long cookie name and value to a Netscape cookie jar, when
accessing a long request path, a remote HTTP server can make `curl` write a
record that exceeds its line-length parsing limit. Consequently, any
subsequent `curl` invocation reading from that same cookie jar using
`--cookie` silently aborts parsing prematurely upon encountering the too long
line, ignoring all subsequent valid cookies in the file.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111481

### CVE-2026-111482 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-20T20:20:31.870
- Description: When curl is built with libssh2, its host-key type selection can match a
`[host]:port` entry in the known hosts file against a longer URL hostname
with the same prefix and port. This can select the wrong host-key algorithm
and cause connection failures. Subsequent host-key verification still checks
the requested hostname, port and server key, rejecting mismatches by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111482

### CVE-2026-111483 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:20:32.000
- Description: curl built with GnuTLS, `--cert-status` (`CURLOPT_SSL_VERIFYSTATUS`) only
checks that some stapled OCSP response was received. It no longer checks the
response status or the certificate status inside it. A server presenting a
revoked certificate can staple a bogus, unsigned 5-byte OCSP response and curl
completes the transfer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111483

### CVE-2026-111484 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:20:32.103
- Description: When Apple SecTrust handles certificate chain verification during OCSP
stapling, curl skips its internal check and defers staple evaluation entirely
to SecTrust. A staple it cannot validate counts as 'no information' and the
handshake succeeds. This makes curl wrongly accept a staple with a forged
signature, a stale 'good' staple and an 'unknown' staple.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111484

### CVE-2026-111878 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:01.300
- Description: A mistake in libcurl made it do a Use-After-Free in some circumstances with
the libcurl multi interface when tearing down a connection that used an
OpenSSL provider.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111878

### CVE-2026-111950 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:08.567
- Description: curl can reuse a TLS session created for a transfer using a particular scheme
when opening a new connection to the same hostname and port using a different
scheme. The TLS session-cache key contains the hostname, port, transport, TLS
backend, and TLS configuration, but it does not contain the URL scheme or
application protocol family.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111950

### CVE-2026-111951 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:08.667
- Description: When `curl -O -J` encounters a `Content-Disposition:` header lacking a usable
`filename=`, it can prematurely open and truncate an existing file whose name
matches the URL-derived output filename. If a later `Content-Disposition:`
header specifies that same filename, curl terminates with return code 23,
but the file has already been truncated, violating its documented no-overwrite
behavior.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111951

### CVE-2026-111952 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:08.813
- Description: When performing transfers using OpenSSL 3 providers, libcurl can cache a CA
certificate store on the multi handle. Certificates loaded under a provider
library context can remain in this shared store after the context is freed,
leaving dangling references and causing a heap-use-after-free upon a
subsequent connection shutdown.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111952

### CVE-2026-111953 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:08.930
- Description: When curl is built with GnuTLS and Apple SecTrust, a flaw in the OCSP stapling
logic makes curl accept some staples as fine when it should not.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111953

### CVE-2026-111954 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:09.030
- Description: When resetting the request state between two requests, the function does not
properly clear the pending rewind flag, which leaves an outdated client reader
stack attached to the session handle.

If a redirected request fails because of for example an invalid URL, the
orphaned stack persists into subsequent transfers instead of being
reinitialized or freed.

When a subsequent non-HTTP protocol transfer reuses the same handle, it might
read already freed memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111954

### CVE-2026-111969 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-20T20:21:10.323
- Description: The Pricing Table WordPress Plugin  WordPress plugin before 4.1.4 does not sanitise and escape some of its data before outputting it back in a page, which could allow users with the Contributor role and above to perform Stored Cross-Site Scripting attacks even when the unfiltered_html capability is disallowed (for example in multisite setups).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111969
