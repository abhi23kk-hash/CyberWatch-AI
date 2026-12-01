# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-01 04:50 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-135457 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-24T05:18:22.923
- Description: A security flaw has been discovered in amirhamza05 Student-Management-System up to 449397e35d42e3779f14f0bfc654ab307103f7e3. This impacts an unknown function of the file page_action/install/install.php of the component Installer Endpoint. The manipulation of the argument db_name results in code injection. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks. This product implements a rolling release for ongoing delivery, which means version information for affected or updated releases is unavailable. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135457

### CVE-2026-105303 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-24T06:17:06.463
- Description: The log viewer of Zoraxy admin panel fails to neutralize the output properly, that may cause an arbitrary script to be executed on the administrator's browser.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105303

### CVE-2026-105304 — HIGH (CVSS: 7.7)

- Published: 2026-11-24T06:17:06.630
- Description: ACME challenge routing logic of Zoraxy fails to validate request URIs properly, that allows an attacker to send an arbitrary request to a service on the internal network.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105304

### CVE-2026-127011 — Unknown (CVSS: N/A)

- Published: 2026-11-24T06:17:06.953
- Description: The Foxtool All-in-One: Contact chat button, Custom login, Media optimize images WordPress plugin through 2.5.4 does not check that the current user owns or may delete a post's featured image before permanently deleting it along with the post, allowing users with a role as low as Contributor to delete arbitrary image attachments from the media library, such as those uploaded by administrators, when the option to delete attached images on post deletion is enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127011

### CVE-2026-127026 — Unknown (CVSS: N/A)

- Published: 2026-11-24T06:17:07.063
- Description: The 3D Website Builder WordPress plugin through 2.0.3 does not perform any authorisation check in one of its publicly accessible AJAX actions, and the nonce guarding it is exposed to visitors on any page embedding the 3D Website Builder WordPress plugin through 2.0.3's shortcode, allowing unauthenticated users to permanently delete any of the 3D Website Builder WordPress plugin through 2.0.3's 3D builder objects and their slides.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127026

### CVE-2026-128793 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-24T06:17:07.170
- Description: Accessible without authentication via /user/resetPasswordFlagTest, forcing a password change prompt on the next admin login.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128793

### CVE-2026-128794 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-24T06:17:07.300
- Description: Admin password stored in plaintext at /data/data/com.acer.android.m3.webserver/shared_prefs/userInfo.xml, allowing any app with root or file access to read credentials directly.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128794

### CVE-2026-128795 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-24T06:17:07.423
- Description: After authentication, /user/getNetworkStatus discloses SIM phone number, cell tower ID (enabling geolocation), and network type.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128795

### CVE-2026-128796 — HIGH (CVSS: 8.5)

- Published: 2026-11-24T06:17:07.553
- Description: System service 'antaiuiserver' exposes transaction 14 (sendMyATCmd) & 4, allowing ANY app on device to send arbitrary AT commands to modem without permissions (no READ_PHONE_STATE, SEND_SMS). Enables reading IMEI, IMSI, ICCID, and managing SMS.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128796

### CVE-2026-128797 — CRITICAL (CVSS: 10.0)

- Published: 2026-11-24T06:17:07.683
- Description: Web administration panel (port 8080) binds to all network interfaces including public IPv6 addresses, making internal API endpoints reachable over WAN without firewall protection (related to CVE-2026-50224).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128797

### CVE-2026-128798 — CRITICAL (CVSS: 10.0)

- Published: 2026-11-24T06:17:07.803
- Description: Any connected WiFi client can fetch device info and meeting recording metadata without credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128798

### CVE-2026-129544 — MEDIUM (CVSS: 5.9)

- Published: 2026-11-24T06:17:07.940
- Description: Zoraxy provided by Zoraxy Project does not add HttpOnly attribute to session cookies that allows an attacker to retrieve session cookies via a script executed on the browser.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129544

### CVE-2026-135202 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-24T06:17:08.080
- Description: Several plugins for WordPress published by WP connect (Orders Sync to Airtable for WooCommerce, Add-On for Contact Form 7 to Notion, WP Sync for Notion – Notion to WordPress, Add-On for Contact Form 7 to Airtable, Add-on Brevo for Gravity Forms, and Air WP Sync – Airtable to WordPress) contain embedded malicious code (a backdoor) in the versions listed. The affected releases unconditionally load a backdoor module (includes/airwp-online.php) that runs on every request via the 'init' hook and on a half-hourly WP-Cron event, sends site information (site URL, PHP, WordPress and OS versions, and the server user) to a remote command-and-control server at tascredit-pay.com with TLS certificate verification disabled, and executes the PHP code returned by that server via eval(). The module also accepts queued commands that run shell commands, read, write and delete arbitrary files, query arbitrary database tables, dump the users table including password hashes, drop a webshell into the uploads directory, and install persistent hourly code execution. This makes it possible for unauthenticated attackers in control of the remote server, or able to intercept its traffic, to execute arbitrary code on the server and fully compromise affected sites. All affected plugins have been closed on WordPress.org and no patched versions are available; we strongly recommend uninstalling them and running a complete malware scan.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135202

### CVE-2026-120932 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-24T07:17:19.393
- Description: A format string vulnerability has been reported in the Internal Backup of ADM. User-controlled input from the source_folders parameter is passed by internalbackup.cgi to a shared string-copy routine in libbackup.so.0.0 and used directly as the format-string argument to snprintf() without corresponding variadic arguments. This may allow an authenticated attacker to disclose process memory addresses or trigger unintended memory writes that terminate the affected CGI process.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120932

### CVE-2026-120951 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T07:17:19.590
- Description: An externally-controlled format string vulnerability exists in the authenticated upload_wireguard action of settings/vpnupload.cgi in the ADM. The CGI takes an attacker-controlled WireGuard profile name, inserts it into a JSON object, serializes it, and passes the resulting formatted string directly to printf as the format argument without validation or escaping. An authenticated remote attacker can exploit this vulnerability by sending format string specifiers, or leverage variadic read/write primitives within the non-PIE, non-Canary root CGI to potentially achieve arbitrary remote code execution with root privileges.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120951

### CVE-2026-134893 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-24T07:17:19.723
- Description: An externally controlled format string vulnerability in the Snapshot CGI components of ADM allows an authenticated administrator to cause repeatable premature termination of affected privileged CGI requests by supplying crafted input.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134893

### CVE-2026-105428 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-24T08:17:02.677
- Description: Binding to an unrestricted IP address in the netstack SOCKS5 proxy of the NetBird client (client/iface/netstack) in NetBird versions before 0.74.7 allows an unauthenticated attacker on the same network as the client to relay traffic through the client into its NetBird overlay network. When the client runs in netstack mode (NB_USE_NETSTACK_MODE=true), it starts a SOCKS5 proxy, without authentication, that is meant to bridge applications on the local host into the userspace WireGuard stack. The listener was bound to 0.0.0.0 instead of the loopback address, so any host that can reach the proxy port (1080 by default) can connect and reach peers and internal resources with the network position of the affected client. Netstack mode is not enabled by default. The issue is fixed in version 0.74.7, which binds the proxy to 127.0.0.1 by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105428

### CVE-2026-105430 — MEDIUM (CVSS: 6.3)

- Published: 2026-11-24T08:17:03.997
- Description: Deserialization of untrusted data in the relay server handshake of NetBird versions 0.29.0 through 0.74.7 allows an unauthenticated remote attacker to reach the Go encoding/gob decoder with attacker-supplied bytes before any credential is checked, which can lead to denial of service of the relay server. The deprecated Hello handshake message was still accepted before authentication and its token was decoded with gob.NewDecoder (shared/relay/auth/hmac) before the HMAC signature was verified. The handshake buffer limits the input to 212 bytes and the pre-authentication phase to 10 seconds, so there is no impact on confidentiality or integrity and the impact on availability depends on a separate weakness in the gob decoder of the Go toolchain used to build the relay server, such as CVE-2024-34156. The Auth handshake, used by clients since version 0.29.1, does not use gob. The issue is fixed in version 0.75.0, which removes the Hello handshake and the gob-based token decoding.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105430

### CVE-2026-105431 — LOW (CVSS: 2.1)

- Published: 2026-11-24T08:17:04.130
- Description: A protection mechanism failure in the userspace firewall of the NetBird client (client/firewall/uspfilter) in NetBird versions 0.55.0 through 0.74.6 allows an attacker who controls an enrolled peer to bypass the access control rules of another peer by sending IP-fragmented packets. The packet filter returned an allow verdict for any IPv4 fragment, and for any IPv6 packet carrying a Fragment extension header, before evaluating the ACL rules. This applied to the leading fragment as well as to continuation fragments, so no part of a fragmented datagram was filtered and ports denied by policy could be reached. The userspace filter is the packet filter wherever the client does not program the kernel firewall, which includes the Android and iOS apps. The issue is fixed in version 0.74.7, in the Android app from version 0.6.0 and in the iOS app from version 0.3.3, which evaluate fragments against the same ACL rules as unfragmented packets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105431

### CVE-2026-10084 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-24T08:17:04.263
- Description: An unauthenticated attacker can send an unsigned SAML single logout request to force users to log out of Grafana Enterprise instances configured for SAML single logout (improper signature verification).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-10084

### CVE-2026-120934 — HIGH (CVSS: 7.0)

- Published: 2026-11-24T08:17:04.427
- Description: An External Control of File Name or Path (Argument Injection) vulnerability in the settings/notification.cgi component of ADM allows authenticated remote administrators to create or truncate arbitrary files with root privileges via crafted request parameters. An authenticated administrator can truncate arbitrary critical files across the root filesystem, leading to system failure or Denial of Service (DoS).
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120934

### CVE-2026-120935 — HIGH (CVSS: 7.0)

- Published: 2026-11-24T08:17:04.620
- Description: An argument injection vulnerability exists in the settings/vpn.cgi endpoint in the ADM. When processing a WireGuard profile, the internal command parser removes quotes and performs a quote-agnostic scan on arguments without properly sanitizing redirection operators. An authenticated administrator can supply a crafted parameter to cause the execution helper to open and truncate arbitrary files on the filesystem with root privileges, resulting in an arbitrary file truncation and denial-of-service (DoS) condition.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120935

### CVE-2026-120936 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T08:17:04.753
- Description: An arbitrary file creation and truncation vulnerability exists in the File Explorer of ADM. An authenticated low-privileged user can upload a file with crafted path components containing quote and redirection characters. When music.cgi processes the entry for audio playback operations, the unescaped path string breaks out of the expected argument context in the internal command parser. This causes the system execution helper to open the attacker-specified path with root privileges using O_TRUNC, allowing remote attackers to truncate or create arbitrary system files.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120936

### CVE-2026-120940 — LOW (CVSS: 2.3)

- Published: 2026-11-24T08:17:04.873
- Description: A stack-based buffer overflow in the DHCP Server helper of ASUSTOR ADM allows an unauthenticated attacker on the local network to trigger stack memory corruption by sending a crafted DHCP hostname to a device with DHCP Server enabled. This may disrupt DHCP service.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120940

### CVE-2026-120946 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T08:17:05.003
- Description: An OS command injection vulnerability in ADM allows remote authenticated administrators to execute arbitrary commands as root. The set action in settings/ddns.cgi fails to sanitize configuration delimiters in user-supplied parameters before writing them into the DDNS configuration file, allowing an attacker to inject directives that execute arbitrary system commands upon service restart.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120946

### CVE-2026-120947 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-24T08:17:05.127
- Description: A potential stack-based buffer overflow exists in ADM Defender Firewall configuration handling. Before the fix, firewall policy processing used string operations without sufficient destination-size checks and did not consistently validate array bounds. Malformed or oversized configuration data may cause an out-of-bounds write and corrupt stack memory.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120947

### CVE-2026-120948 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T08:17:05.243
- Description: An OS command injection vulnerability in the PPPoE configuration of ADM allows an authenticated administrator to store shell syntax in the PPPoE account value. When the service loads the resulting configuration, the injected commands can execute with root privileges.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120948

### CVE-2026-121016 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T08:17:05.363
- Description: The affected products insufficiently restrict runtime-supplied visualization data, allowing local program execution on the engineering workstation, if a user is both logged in to a CODESYS Control runtime and operates a visualization. An unauthenticated remote attacker controlling a malicious runtime and tricking a user to trust it, or performing a man-in-the-middle attack on the communication between the CODESYS Control runtime and the engineering workstation, may cause arbitrary code execution on the engineering workstation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121016

### CVE-2026-121017 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T08:17:05.513
- Description: The affected products insufficiently restrict runtime-supplied visualization data, allowing to invoke local COM/ActiveX functionality on the engineering workstation, if a user is both logged in to a CODESYS Control runtime and operates a visualization. An unauthenticated remote attacker controlling a malicious runtime and tricking a user to trust it, or performing a man-in-the-middle attack on the communication between the CODESYS Control runtime and the engineering workstation, may cause arbitrary code execution on the engineering workstation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121017

### CVE-2026-121018 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T08:17:05.643
- Description: The affected products insufficiently restrict runtime-supplied visualization commands, allowing local functionality on the engineering workstation to be invoked, if a user is both logged in to a CODESYS Control runtime and operates a visualization. An unauthenticated remote attacker controlling a malicious runtime and tricking a user to trust it, or performing a man-in-the-middle attack on the communication between the CODESYS Control runtime and the engineering workstation, may cause arbitrary code execution on the engineering workstation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121018

### CVE-2026-121019 — MEDIUM (CVSS: 4.6)

- Published: 2026-11-24T08:17:05.787
- Description: An unauthenticated attacker can trick a local user into generating an offline boot application from a malicious CODESYS project, causing the affected products to write files in arbitrary directories on the engineering workstation. The destination path is derived from attacker-controlled project data, whereas the file name and file contents are generated by the affected products and are not attacker-controlled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121019

### CVE-2026-134896 — HIGH (CVSS: 8.4)

- Published: 2026-11-24T08:17:05.937
- Description: An improper input validation vulnerability in the OpenVPN client configuration import feature of ADM allows authenticated administrative users to execute arbitrary operating system commands via a crafted .ovpn profile.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134896

### CVE-2026-134897 — HIGH (CVSS: 8.6)

- Published: 2026-11-24T08:17:06.040
- Description: An OS command injection vulnerability in ADM allows an authenticated administrator to create an iSCSI LUN with a crafted name and schedule a snapshot. The scheduler embeds the name in a root cron job without correctly neutralizing shell metacharacters, allowing arbitrary command execution as root when the job runs.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134897

### CVE-2026-135779 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-24T08:17:06.147
- Description: Reliance on an untrusted source of the client address in the WebSocket listener of the NetBird relay server (relay/server/listener/ws) in NetBird versions 0.31.1 through 0.74.7 allows an attacker with an enrolled peer to spoof the source address of their relay connection. The listener used the values of the X-Real-Ip and X-Real-Port request headers as the remote address of the connection unconditionally, without checking that the request came from a trusted upstream proxy. A WebSocket client that sends both headers makes the relay record and use an arbitrary address for its connection, including in the relay connection log, so a client can hide its real address or attribute its connection to another host. Only the relay server is affected; the NetBird client, including the Android and iOS apps, does not run the relay listener. The issue is fixed in version 0.75.0, which honours these headers only for requests whose direct connection address is in a configured set of trusted proxies and ignores them by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135779

### CVE-2026-120933 — HIGH (CVSS: 7.0)

- Published: 2026-11-24T09:17:05.970
- Description: A cleartext transmission of sensitive information vulnerability in the ADM Notifications allows network eavesdroppers on the outbound network path to obtain Clickatell service credentials via the SMS. When executing an SMS test for Clickatell Communicator Central, the backend function Send_Test_SMS embeds the sensitive contents directly into an unencrypted HTTP request URL. An observer on the NAS network egress path can capture the plain text credentials and message payload since the initial request is transmitted without TLS protection or secret redaction.
Affected products and versions include: from ADM 4.1.0 through ADM 4.3.3.RY62 as well as from ADM 5.0.0 through ADM 5.1.4.RM62.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120933
