# Critical Vulnerability Watch

Generated: 2026-12-26 11:11 UTC
Records included: 60

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-100742 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:05:13.073
- Description: The miniOrange OTP Login, Verification and SMS Notifications WordPress plugin before 5.5.8 does not require any password or one-time-code verification on one of its passwordless login flows, allowing unauthenticated attackers to log in as any user, including administrators, by supplying only a valid username. Exploitation requires the miniOrange OTP Login, Verification and SMS Notifications WordPress plugin before 5.5.8 to be configured for OTP-only login with its delayed-OTP option enabled, and the targeted user to have completed a legitimate OTP login within the configured delay window.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-100742

### CVE-2026-102575 — HIGH (CVSS: 8.7)

- Published: 2026-12-20T20:07:59.603
- Description: IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling File Gateway 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2 could allow a remote authenticated attacker to execute arbitrary SQL commands due to improper neutralization of special elements used in an SQL command.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102575

### CVE-2026-103759 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:09:13.973
- Description: FreeRDP from 3.32.0 before 3.34.0 contains an unbounded channel reassembly vulnerability in ChannelPduTracker for SHOW_PROTOCOL channels like cliprdr, rdpdr, and rail. Authenticated clients can send fragmented messages with FIRST but no LAST flag, causing the server to retain every byte until session end and exhaust memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103759

### CVE-2026-105393 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:11:07.420
- Description: The Asset CleanUp: Page Speed Booster WordPress plugin before 1.4.0.7 does not escape a user-supplied asset handle before reflecting it into an admin-bar menu that is rendered as raw HTML, allowing unauthenticated attackers to run arbitrary web scripts in the session of a high privilege user, such as an administrator, who is tricked into opening a crafted link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105393

### CVE-2026-105462 — HIGH (CVSS: 7.2)

- Published: 2026-12-20T20:11:11.770
- Description: IBM Sterling File Gateway 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2, and IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2 are vulnerable to persistent cross-site scripting.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105462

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

### CVE-2026-112220 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:21:54.180
- Description: The Elementor Agent Ready Website Builder WordPress plugin before 4.4.1 does not properly sanitize attacker-controlled data carried in a specially crafted link that can be placed in a comment before passing it to a client-side markup-insertion routine, allowing unauthenticated users to store a payload that executes arbitrary JavaScript in the browser of any visitor who views the page and clicks the link once the comment is publicly visible.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112220

### CVE-2026-112229 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:21:54.467
- Description: The Popup Builder  WordPress plugin before 4.4.7 does not escape a user-supplied value before reflecting it into an HTML attribute in the popup editor, and its own output filter permits event-handler attributes, allowing unauthenticated attackers to execute arbitrary JavaScript in the session of a logged-in user who is tricked into opening a crafted link, leading to full site takeover when that user is an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112229

### CVE-2026-112245 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:21:55.650
- Description: The All-in-One WP Migration and Backup WordPress plugin before 7.114 does not properly handle serialized data during its backup import process, allowing a value crafted by a Subscriber-level user to be deserialized into a PHP object when an administrator later exports and then imports or restores a backup. Depending on the other software installed on the site, this PHP Object Injection can lead to further impact.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112245

### CVE-2026-112246 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:21:55.747
- Description: The All-in-One WP Migration and Backup WordPress plugin before 7.114 does not properly handle serialized data during its backup import process, allowing a value crafted by a Subscriber-level user to be deserialized into a PHP object when an administrator later exports and then imports or restores a backup. Depending on the other software installed on the site, this PHP Object Injection can lead to further impact.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112246

### CVE-2026-114411 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:25:02.013
- Description: The ShortPixel Image Optimizer  WordPress plugin before 6.6.2 does not properly escape values when rewriting page output for its CDN delivery feature, allowing an unauthenticated user to store a comment author URL and name that is turned into executing JavaScript on any front-end page that renders the stored comment, running in the session of whoever views it, including an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-114411

### CVE-2026-114428 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:25:02.813
- Description: The InstaWP Connect  WordPress plugin before 0.1.0.89 does not perform an authorization check before serving its bundled database manager interface and leaks the site's database credentials to unauthenticated users, making it possible under certain conditions to access the site database and fully compromise the site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-114428

### CVE-2026-115234 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-20T20:26:17.027
- Description: The User Forms WordPress plugin before 1.3 does not properly restrict which account data can be set during its unauthenticated registration process, allowing an attacker to register an account and simultaneously grant it the administrator role, leading to a full site takeover.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115234

### CVE-2026-115238 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-20T20:26:17.297
- Description: The WP Roster WordPress plugin before 2.35 does not perform any authentication, capability, or ownership check in a function that updates WordPress user accounts, allowing unauthenticated attackers to overwrite any user's email address, including an administrator's, and, via the standard password-reset flow, take over the account and gain full control of the site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115238

### CVE-2026-115239 — HIGH (CVSS: 8.2)

- Published: 2026-12-20T20:26:17.390
- Description: The WP Roster WordPress plugin before 2.35 does not perform capability, nonce, or ownership checks on one of its member-update actions, allowing unauthenticated attackers to modify any user's profile and write arbitrary user metadata on any account, including overwriting an administrator's stored capabilities to strip their access and lock them out.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115239

### CVE-2026-115258 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-20T20:26:19.223
- Description: The Chat AI with Dispatcher WordPress plugin before 2.3 does not properly validate a user-supplied file path before deleting the referenced file, allowing unauthenticated users to delete arbitrary files on the server, which can lead to denial of service or, by removing core configuration files, a full site takeover. This requires the Chat AI with Dispatcher WordPress plugin before 2.3's public chat widget to be active.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115258

### CVE-2026-115344 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:26:25.653
- Description: The JetBackup  WordPress plugin before 3.1.25.1.5 does not prevent serialized input from being decoded into live HTML during a cross-domain backup restore, allowing an unauthenticated user to store a crafted value that becomes an executing cross-site scripting payload when the site is later restored onto a different domain.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115344

### CVE-2026-115528 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:26:39.677
- Description: With curl built against wolfSSL, curl successfully and without complaints
completes a TLS 1.2 handshake with a server that sends no certificate at all
(anonymous DH suite), without using `--insecure` or similar.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115528

### CVE-2026-115529 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:26:39.870
- Description: Using curl with Schannel, a TLS session resumption preserved the same cache
key even after automatic client certificate selection was toggled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115529

### CVE-2026-116024 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:27:15.120
- Description: StorageGRID (formerly StorageGRID Webscale) versions 11.9 and higher are susceptible to a vulnerability which when successfully exploited could allow unauthorized access and copying of any data the original signer is permitted to access. Earlier versions were not tested but should be assumed vulnerable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116024

### CVE-2026-116498 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:27:56.870
- Description: The Popup Builder  WordPress plugin before 4.4.8 does not properly sanitize and escape a popup shortcode attribute before storing it and passing it to a client-side script evaluation, allowing unauthenticated users to inject arbitrary JavaScript that executes in the browser session of any visitor, including a logged-in administrator, who views an affected front-end page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116498

### CVE-2026-118130 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:29:19.203
- Description: The Gravity Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 3.2.2 via the upload_tmp_file function. This is due to insufficient file extension validation caused by multiple defects: empty allow-list segments are not filtered, the deny-list is checked against the raw filename while the stored name derives from sanitize_file_name producing a mismatch, and configuring an allow-list disables MIME content checks entirely. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. Successful exploitation requires three non-default conditions to coincide: an administrator must have introduced an empty segment in the File Upload field's Allowed Extensions list (e.g. via a trailing or duplicate comma), the form must contain a File Upload field whose validation is bypassable (hidden, administrative, hidden-by-conditional-logic, or on a later page), and the server must not enforce an .htaccess-based PHP execution block (nginx, Apache with AllowOverride None, or any install where the uploads-root .htaccess was never written).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118130

### CVE-2026-120728 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:34:11.100
- Description: Gitea's Markdown footnote parser accepted an opener that was not followed by a bracket and then scanned the rest of the line for a closing bracket, so rendering some crafted lines took time quadratic in their length. A user who can post Markdown that others view, such as a comment on a public issue, could store text of about 100 KB that cost the server several seconds of CPU on every render of the page, including anonymous views. The impact is limited to availability. Footnote parsing is now linear.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120728

### CVE-2026-121487 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:35:03.613
- Description: The Ninja Job Board WordPress plugin before 2.0.0 does not have CSRF checks in its administrative actions, which could allow attackers to make logged in admins permanently delete, overwrite or publish arbitrary posts and pages, as well as change Ninja Job Board WordPress plugin before 2.0.0 forms, applications and settings, via a CSRF attack.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121487

### CVE-2026-121488 — HIGH (CVSS: 8.8)

- Published: 2026-12-20T20:35:03.717
- Description: The Ninja Job Board WordPress plugin before 2.0.0 does not validate that file names submitted with an application belong to files it uploaded, and does not escape them when displaying the application to administrators, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks against administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121488

### CVE-2026-121490 — HIGH (CVSS: 8.8)

- Published: 2026-12-20T20:35:03.870
- Description: The Ninja Job Board WordPress plugin before 2.0.0 does not sanitise and escape job application field values before storing them and displaying them in the admin dashboard, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks against administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121490

### CVE-2026-121634 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:35:17.383
- Description: The Send PDF for Contact Form 7 WordPress plugin before 1.0.3.12 does not sanitise a value submitted with Contact Form 7 forms before using it to build the path of the PDF and CSV files it generates, which could allow unauthenticated attackers to write or overwrite PDF and CSV files in any directory the web server can write to.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121634

### CVE-2026-121859 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:35:32.020
- Description: The Event Tickets with Ticket Scanner WordPress plugin before 3.5.0 does not sanitise and escape per-ticket attendee details supplied during checkout before displaying them on the public ticket page, the ticket scanner and the admin ticket view, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks against administrators and ticket holders.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121859

### CVE-2026-121867 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:35:32.680
- Description: The GIGA Slider WordPress plugin before 1.0.1 does not check authorization on, sanitise, or escape the video slide thumbnail URLs it accepts from any visitor, allowing unauthenticated attackers to store arbitrary JavaScript in a slider that executes for every visitor viewing it, including administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121867

### CVE-2026-123048 — HIGH (CVSS: 8.8)

- Published: 2026-12-20T20:36:53.910
- Description: The Webcake  WordPress plugin before 1.3 does not properly restrict access to one of its page-management endpoints, relying only on a loose comparison of an attacker-supplied API key, allowing unauthenticated users to create, delete and replace published pages and to store arbitrary JavaScript that executes in the sessions of visitors and administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123048

### CVE-2026-124332 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:38:31.137
- Description: In old versions of Windows, libcurl with Schannel may ignore a user-specified
TLS 1.3 minimum version requirement.

In Windows 10 and earlier, and in Windows Server 2019 and earlier, when
libcurl is built to use the native Windows TLS backend Schannel, and when
`CURLOPT_SSLVERSION` or `CURLOPT_PROXY_SSLVERSION` is set to
`CURL_SSLVERSION_TLSv1_3` without a maximum TLS version also set (or the
command line tool's --tlsv1.3 without a maximum TLS version also set), then
Windows Schannel attempts to negotiate the connection with any version of TLS
that is supported by Windows.

The most likely scenario here is that Schannel makes the connection with TLS
1.2, but it may choose any other TLS version that it supports.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124332

### CVE-2026-124334 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:38:31.307
- Description: With the libssh2 backend, an on-path attacker who holds no keys can cut the
end off an SCP upload while curl `-T` still exits 0 and `curl_easy_perform()`
returns CURLE_OK, even with host key verification on.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124334

### CVE-2026-124335 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:38:31.520
- Description: In Schannel builds of libcurl, multi-threaded applications that share the TLS
session cache between threads can hit a heap use-after-free, and later a
double free.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124335

### CVE-2026-124640 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:38:52.560
- Description: The Backup and Staging by WP Time Capsule WordPress plugin before 1.22.30 does not escape the database connection details it writes into a PHP configuration file generated by a restore helper it copies into the web root during a restore, and that helper requires no authentication, allowing unauthenticated attackers who can make the site connect to a database server they control to execute arbitrary code on sites where a restore has been performed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124640

### CVE-2026-125700 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:40:15.417
- Description: A flaw in libcurl makes use an already freed list of headers when the transfer
first sent an email over SMTP or IMAP, the header list is cleared and then the
curl handle is duplicated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125700

### CVE-2026-125701 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:40:25.390
- Description: A malicious HTTPS origin can unexpectedly receive the username and password a 
curl user has configured for their HTTPS proxy. This only happens when curl
reaches that origin over HTTP/3 through an HTTP/2 proxy.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125701

### CVE-2026-125928 — HIGH (CVSS: 7.1)

- Published: 2026-12-20T20:40:48.543
- Description: A flaw was found in the legacy v1 API of Red Hat Quay. Image identifiers supplied in a request body are resolved to a manifest without checking that the manifest belongs to the repository named in the request. A user with write access to any repository can create or move tags in another repository, and a user with read access to any repository can read another repository's v1 image metadata.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125928

### CVE-2026-125929 — HIGH (CVSS: 7.3)

- Published: 2026-12-20T20:40:49.277
- Description: A flaw was found in the upstream proxy of Red Hat Quay. When proxy cache is enabled, the proxy forwards the browsing user's cookies, including the session cookie, to the upstream configured by an organization administrator, and returns the upstream's response headers and body on the registry origin. An attacker who controls an upstream can obtain a user's session, or run script in that user's session, when the user opens a crafted link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125929

### CVE-2026-125930 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:40:49.457
- Description: A flaw was found in the legacy v1 API of Red Hat Quay. A signed grant issued by the v1 API carries the full rights of the account named in it, regardless of the scope of the credential used to obtain it. A credential of any scope, such as an OAuth token with read only access, can therefore be used to read private repository metadata and to set the account password, leading to account takeover.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125930

### CVE-2026-125931 — HIGH (CVSS: 8.1)

- Published: 2026-12-20T20:40:49.650
- Description: A flaw was found in Red Hat Quay. The OAuth application authorization endpoint does not compare the scope requested for a new token with the scopes of the credential used to authorize the application. An attacker holding a token of limited scope can obtain a token with any scope its user can approve, escalating a read only credential to repository, organization or user administration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125931

### CVE-2026-125962 — HIGH (CVSS: 7.3)

- Published: 2026-12-20T20:40:51.440
- Description: A flaw was found in the OAuth consent page of Red Hat Quay. Application names are rendered into a page that bootstraps AngularJS without being marked non-bindable, so a crafted application name is evaluated as an AngularJS expression. An organization administrator can store a name that executes script in the session of any user who opens the consent page, including co-administrators and superusers, which can lead to session compromise.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125962

### CVE-2026-127001 — HIGH (CVSS: 8.6)

- Published: 2026-12-20T20:42:14.660
- Description: The Court Reservation  WordPress plugin before 1.12.5 does not properly sanitize and escape a parameter before using it in a SQL statement, allowing unauthenticated users to perform SQL injection attacks and read arbitrary data from the database.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127001

### CVE-2026-127049 — HIGH (CVSS: 8.6)

- Published: 2026-12-20T20:42:16.937
- Description: The Library Viewer WordPress plugin before 3.3.2 does not prevent path traversal in its front-end file viewer, allowing unauthenticated users to download arbitrary files from the server, including files outside the WordPress directory, when the viewer is in use on a page. Files whose names contain .php or .ini are refused by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127049

### CVE-2026-127465 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-20T20:42:52.293
- Description: Vulnerability in the OpenGrok product of Oracle Open Source Projects.   The supported version that is affected is 1.15.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise OpenGrok.  Successful attacks of this vulnerability can result in takeover of OpenGrok. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127465

### CVE-2026-127503 — HIGH (CVSS: 7.5)

- Published: 2026-12-20T20:42:55.663
- Description: Vulnerability in the OpenGrok product of Oracle Open Source Projects.  Supported versions that are affected are 1.3.9 - 1.14.19. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise OpenGrok.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all OpenGrok accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127503

### CVE-2026-127586 — HIGH (CVSS: 8.8)

- Published: 2026-12-20T20:43:03.510
- Description: Vulnerability in the Oracle OCI CLI product of Oracle Open Source Projects.   The supported version that is affected is 3.94.1. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle OCI CLI.  Successful attacks require human interaction from a person other than the attacker. Successful attacks of this vulnerability can result in takeover of Oracle OCI CLI. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127586

### CVE-2026-128900 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-20T20:43:39.017
- Description: The Photo & Video Reviews for WooCommerce — PVR Media Reviews WordPress plugin before 1.3.8 does not properly validate the type of files uploaded with reviews, allowing unauthenticated users to upload arbitrary files, including PHP files, and achieve remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128900
