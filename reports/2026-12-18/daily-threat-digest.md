# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-18 19:08 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-72002 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T19:18:20.600
- Description: Homarr from 1.65.0 prior to 2.5.0 contains a cross-site request forgery vulnerability in the MCP OAuth authorization endpoint that allows unauthenticated attackers to obtain a persistent API key bound to a logged-in user. The GET /api/mcp/oauth/authorize handler issues an authorization code for any session cookie sent with the request, without a consent step or origin check, and dynamic client registration is unauthenticated. Attackers can register a client with their own redirect URI and lure a logged-in user to a page that navigates to the authorization endpoint, then exchange the returned code for an API key that carries the victim's full privileges, including administrative access when the victim is an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-72002

### CVE-2026-82534 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T19:18:21.270
- Description: OpenSign from 2.3.2 through 3.3.1 contains a missing authorization vulnerability in the declinedoc Parse cloud function that allows unauthenticated attackers to decline documents and attribute the decline to another user. When a document does not have OTP verification enabled, which is the default, the handler loads the document with the master key and sets IsDeclined, DeclineReason and DeclineBy from request parameters without checking the caller's session or whether the caller is a signer. Attackers who know a document's ID can cancel a pending signing workflow and record an arbitrary user as the decliner. In versions prior to 3.0.0, the attacker-supplied decline reason is also inserted unescaped into the notification email sent to the document owner, allowing HTML injection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-82534

### CVE-2026-129527 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-11T20:17:59.247
- Description: Observable discrepancy vulnerability in elixir-mint hpax lets an attacker who can get chosen header values stored in an HPACK encoder's dynamic table, and who can see the size of the encoded header blocks, confirm guesses of a header value the caller encodes with :never_store.

HPAX.encode/2 and HPAX.encode/3 accept the :never_store action, which maps to RFC 7541's literal header field never indexed (section 6.2.3), the representation RFC 7541 section 7.1.3 defines as the protection for sensitive values against compression side channels. HPAX looks the header up in the table before it checks the action, and when the exact name and value are already in the table it emits a one-byte indexed field regardless of the action. The encoded size of the sensitive header therefore shows whether a guessed value stored earlier on the same connection matches it.

This issue affects hpax: from 0.1.1 before 1.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129527

### CVE-2026-139970 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T20:18:01.087
- Description: Inefficient algorithmic complexity vulnerability in elixir-mint hpax lets a remote HTTP/2 peer make the other side's HPACK header encoding cost grow with every message on a connection, so encoding N messages costs O(N²) CPU, and lets the encoder table's memory grow up to 2^32-1 bytes.

The HPAX.resize/2 documentation tells callers to use it when an HTTP/2 SETTINGS frame is received, and the table takes the whole size it is permitted. SETTINGS_HEADER_TABLE_SIZE is chosen by the peer and can be up to 4,294,967,295. HPAX.encode/2 and HPAX.encode/3 look up every header without a full static table match by scanning the dynamic table linearly. A caller that follows the documentation and encodes headers with per-message values using :store adds entries on every message and never evicts them, so each message costs more to encode than the one before.

This issue affects hpax: from 1.0.1 before 1.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139970

### CVE-2026-144493 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T20:18:01.580
- Description: Allocation of resources without limits vulnerability in elixir-mint hpax allows a remote HTTP/2 peer to make the other side hold far more memory than its HPACK dynamic table size, for as long as the connection is open.

HPAX.decode/2 stores string literals that aren't Huffman-coded in the dynamic table as sub-binaries of the header block it was given. A sub-binary longer than 64 bytes keeps its whole parent binary alive, and HTTP/2 implementations pass header blocks that are themselves sub-binaries of a socket read. Each table entry with a name or value longer than 64 bytes therefore keeps one whole socket read alive, while the table counts only the entry's bytes against its size. With the default 4,096-byte table, 41 entries with a 65-byte value hold 41 socket reads.

This issue affects hpax: from 0.1.1 before 1.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144493

### CVE-2026-146489 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T20:18:02.080
- Description: This vulnerability exists in the Tenda A9 N300 Wireless Universal Range Extender due to the use of an open wireless network during initial configuration and transmission of setup credentials over unencrypted HTTP. An unauthenticated attacker within wireless range could exploit this vulnerability by connecting to the open setup network and intercepting HTTP traffic sent to the setup wizard endpoint.
Successful exploitation of this vulnerability could allow the attacker to obtain the configured Wi-Fi network name (SSID) and password and then gain unauthorized access to the wireless network of the targeted device.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146489

### CVE-2026-149519 — HIGH (CVSS: 8.4)

- Published: 2026-12-11T20:18:09.247
- Description: This vulnerability exists in the UNext Labs due to the coding-lab preview functionality executing untrusted JavaScript within the same origin as the main application, in conjunction with the authentication JWT cookie being configured without the HttpOnly attribute. An attacker could exploit this vulnerability by enticing a logged-in user to execute specially crafted JavaScript through the coding-lab preview on the targeted system.
Successful exploitation of this vulnerability could allow the attacker to access the authentication JWT cookie of the logged-in user, potentially resulting in session hijacking and unauthorized access to the user's account on the targeted system.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149519

### CVE-2026-150294 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-11T20:18:11.180
- Description: WWBN AVideo before 29.10.0 contains an authorization bypass vulnerability in the CustomizeUser plugin that fails to require fresh consent when confirmed affiliations are changed. Authenticated users can edit existing affiliations to swap in other participants, attributing videos to another user's channel without that user's consent.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150294

### CVE-2026-150295 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-11T20:18:11.727
- Description: WWBN AVideo before 29.10.0 contains a cross-site request forgery vulnerability in CSRF-exempted encoder endpoints because useVideoHashOrLogin() falls back to session cookie authentication. Attackers can lure logged-in uploaders to submit cross-origin POSTs to aVideoEncoderNotifyIsDone.json.php or aVideoEncoderReceiveImage.json.php, activating draft videos, deleting source files, or replacing thumbnails.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150295

### CVE-2026-150296 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-11T20:18:12.230
- Description: SiYuan before 3.9.0 contains a cross-site scripting vulnerability that allows attackers to inject unsafe markup by supplying derived rich-text preview content in database archives. Attackers can craft a database archive whose primary key preview markup is retained and rendered by the desktop preview without display-side sanitization, executing script in the user's client.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150296

### CVE-2026-150297 — HIGH (CVSS: 7.3)

- Published: 2026-12-11T20:18:12.737
- Description: SiYuan before 3.9.0 contains a cross-site scripting vulnerability that allows attackers to execute scripts by embedding event-handler attributes in document attributes carried into PDF and image export previews. Attackers can craft documents whose attributes survive the export preview API and preview renderers, running script when a user previews the export.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150297

### CVE-2026-150298 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-11T20:18:13.257
- Description: SiYuan before 3.9.0 contains an information disclosure vulnerability that allows publish-service readers to view private workspace save destinations by reading configuration responses. Readers can request the full or file-tree configuration sections to obtain destination notebook IDs, save paths, and the document template path.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150298

### CVE-2026-150299 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T20:18:13.770
- Description: NocoDB before 2026.10.2 contains an information disclosure vulnerability in shared view nested-link routes that allows unauthenticated attackers to filter linked tables on non-exposed columns by using alternative where and sort parameter spellings. Attackers with a shared view link can send repeated filtered or sorted requests that bypass restrictNestedLinkQuery to infer hidden column values of linked records.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150299

### CVE-2026-150300 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T20:18:14.323
- Description: Hono 4.5.0 before 4.13.23 and 5.0.0-rc.0 through 5.0.0-rc.1 has a TrieRouter flaw that anchors constrained path parameter regular expressions without grouping alternations, so paths that only start or end with one alternative match. Unauthenticated attackers can request such paths to skip middleware passed to except() in hono/combine and reach protected routes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150300

### CVE-2026-150301 — HIGH (CVSS: 8.2)

- Published: 2026-12-11T20:18:14.837
- Description: Hono 3.11.7 before 4.1.2, 4.8.0 before 4.13.23, and 5.0.0-rc.0 through 5.0.0-rc.1 contain a prototype pollution vulnerability in TrieRouter, which looks up route handlers by HTTP method name on a plain object, allowing a __proto__ method to add an enumerable property to Object.prototype. Unauthenticated attackers can send a single request with __proto__ as the method over HTTP/2 on Node.js or through the Method Override Middleware to make later responses, including JSON responses, fail until the process restarts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150301

### CVE-2026-150302 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-11T20:18:15.343
- Description: Hono before 4.13.23 and 5.0.0-rc.0 through 5.0.0-rc.1, when running on Bun, contains a path confusion vulnerability in getPath(), which assumes request URLs include a scheme and host and drops the first path segment when they do not. Unauthenticated attackers can send HTTP/1.0 requests without a Host header, or requests with an empty Host header, to reach routes that a reverse proxy blocks by path.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150302

### CVE-2026-150303 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-11T20:18:15.813
- Description: Actix-http before 3.21.1 contains an HTTP request smuggling vulnerability in the read_trailer function of chunked.rs that accepts bare LF-terminated trailer lines instead of requiring CRLF. Attackers can pipeline a request after a bare-LF trailer line behind a lenient proxy, desynchronizing framing to poison caches or bypass front-end access controls.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150303

### CVE-2026-150304 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T20:18:16.357
- Description: AzuraCast through 0.24.1 contains a command injection vulnerability where a media file name with a line break is written verbatim into the Liquidsoap playlist file. A station user with only Manage Station Media permission can upload via SFTP a file whose name carries a second Liquidsoap request line to execute commands as the azuracast user inside the container.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150304

### CVE-2026-150305 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-11T20:18:16.920
- Description: AzuraCast through 0.24.1 contains a path traversal vulnerability that allows users with Manage Station Streamers permission to write recordings into other stations by using ../ sequences in streamer_username. Attackers can create a streamer named like ../../<other_station>/media and broadcast to the DJ port, causing Liquidsoap to drop attacker-controlled audio into another station's media library and potentially air it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150305

### CVE-2026-150306 — LOW (CVSS: 2.3)

- Published: 2026-12-11T20:18:17.450
- Description: Nezha before 2.8.0 contains a TOCTOU authorization bypass in batch-delete handlers that check ownership against a snapshot then run an unscoped DELETE. Any RoleMember can loop batch-delete requests over the next sequential IDs to permanently destroy other tenants' newly created crons, services, notifications, NAT profiles, alert rules, and server groups.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150306

### CVE-2026-150307 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-11T20:18:17.940
- Description: Nezha before 2.8.0 contains an observable response discrepancy vulnerability that allows authenticated RoleMember users to enumerate other tenants' server IDs, including servers marked hide_for_guest. Attackers can probe the terminal, file manager, server edit, batch-delete, NAT and server-group endpoints to distinguish unknown from foreign IDs and track agent online state.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150307

### CVE-2026-150308 — MEDIUM (CVSS: 6.0)

- Published: 2026-12-11T20:18:18.503
- Description: Nezha before 2.8.0 contains an insufficient session expiration vulnerability that allows attackers holding a stolen API token to execute requests after revocation by withholding request bodies. Attackers can open MCP or REST connections before a password change, then release bodies later to run tools/call actions like server.exec or REST writes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150308

### CVE-2026-150309 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-11T20:18:19.020
- Description: Trigger.dev before 4.8.4 contains an information disclosure vulnerability that allows callers with a development environment API key to receive notifications for runs in other environments due to missing environment checks. Attackers who know a run ID can subscribe to its development run notifications to learn the run ID and update timing across environments.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150309

### CVE-2026-150310 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T20:18:19.560
- Description: pypdf before 7.2.0 does not limit the size of lookup tables built for images using the /Indexed color space, leading to excessive memory consumption. Attackers can craft a PDF containing /Indexed images with large hival entries so that loading those images allocates oversized lookup tables, causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150310

### CVE-2026-150311 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T20:18:20.113
- Description: pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage through crafted PDFs with embedded files. Attackers can supply a malicious PDF whose attachments, when loaded via the dictionary-based API, are fully retrieved without an upper limit, exhausting memory and causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150311

### CVE-2026-150312 — HIGH (CVSS: 8.7)

- Published: 2026-12-11T20:18:20.560
- Description: pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage through crafted CMap entries in PDF files. Attackers can supply a PDF with oversized cmap entries that are split before being rejected, exhausting memory and causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150312

### CVE-2026-150313 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T20:18:21.033
- Description: Incus before 7.7.0 contains an authorization flaw in the guest API that allows a caller inside an instance to be answered as another instance by exploiting pid reuse. Attackers can hold connections from exited children and wrap the host pid counter to read another instance's user.* and cloud-init.* configuration, metadata, and device list across project boundaries.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150313

### CVE-2026-150314 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-11T20:18:21.603
- Description: Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted clients, incus-user local users, or OCI image authors to execute code as host root by injecting environment variables into the privileged container start helper. Attackers can set PATH through environment.* keys or image Env to point at a setuid id-mapping helper they own, or export a bash shell function, to gain root execution on the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150314

### CVE-2026-150315 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-11T20:18:22.113
- Description: Incus from 6.0.0 before 6.0.8 contains a configuration injection vulnerability that allows restricted clients to inject liblxc directives by placing line breaks in instance configuration keys or values. Attackers can embed line feeds or carriage returns in linux.sysctl.*, environment.*, or limits.kernel.* entries to add hooks that run as unconfined root on the host at container start.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150315

### CVE-2026-150316 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T20:18:22.603
- Description: Incus from 6.0.0 before 6.0.8 contains an argument injection vulnerability that allows restricted clients to read arbitrary host files by crafting smbios11.<key> configuration key names containing argument separators. Attackers in restricted projects or local incus-user users can append SMBIOS parameters to the QEMU invocation, making QEMU read host files as root and expose them to their virtual machine.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150316

### CVE-2026-150317 — HIGH (CVSS: 7.1)

- Published: 2026-12-11T20:18:23.097
- Description: Incus before 7.7.0 contains an authorization flaw that discloses default-project bucket S3 keys to clients of projects inheriting those buckets. Restricted clients can query the bucket GET or list endpoints with recursion to obtain access and secret keys, gaining read, write and delete access to bucket contents through S3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150317

### CVE-2026-150318 — HIGH (CVSS: 8.3)

- Published: 2026-12-11T20:18:23.627
- Description: Incus before 7.7.0 contains a MAC filtering bypass because the host bridge records a spoofed source MAC against the sending port before security.mac_filtering drops the frame. An attacker with root in an instance on a shared managed bridge can hijack a neighbour's forwarding entry to read and deny part of its inbound traffic, despite security.ipv4_filtering, security.ipv6_filtering or port isolation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150318

### CVE-2026-150319 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-11T20:18:24.193
- Description: Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to mount attacker-built filesystems over any host path by importing a filesystem stream declared as block content. Attackers can set a chosen mount point that ZFS mounts as root persistently, overlaying SSH keys, sudo or cron files, or placing setuid-root binaries to gain root on the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150319

### CVE-2026-150320 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-11T20:18:24.633
- Description: Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to read and write host devices by opening device nodes through the root file transfer helper. Attackers can import images or backups containing block or character device nodes, then use file pull or push to access host disks and take over the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150320

### CVE-2026-150321 — HIGH (CVSS: 7.2)

- Published: 2026-12-11T20:18:25.090
- Description: Incus before 7.7.0 contains a path traversal vulnerability that allows project-confined users to delete other projects' instance snapshots by importing a backup containing a snapshot named '..'. On directory storage pools, the import synchronizes backup content onto the pool-wide snapshot directory, irrecoverably destroying snapshot data of every other instance on that pool.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150321
