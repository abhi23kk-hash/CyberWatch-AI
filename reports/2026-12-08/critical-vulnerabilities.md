# Critical Vulnerability Watch

Generated: 2026-12-08 15:46 UTC
Records included: 55

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-104015 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T16:18:06.827
- Description: In jackson-dataformat-avro, decodeBytes() in both the default native decoder (JacksonAvroParserImpl) and the Apache-decoder variant (ApacheAvroParserImpl) allocates a byte[] directly from the attacker-controlled length prefix of an Avro bytes value, without checking it against the remaining input or any limit. A payload of about 5 bytes can force an allocation of up to about 2 GB before any data is read, causing an OutOfMemoryError and denial of service. Decimal fields decoded through decodeBytesDecimal are affected the same way. This affects com.fasterxml.jackson.dataformat:jackson-dataformat-avro 2.9.0 through 2.18.11, 2.19.0 through 2.21.7 and 2.22.0 through 2.22.3, and tools.jackson.dataformat:jackson-dataformat-avro 3.0.0 through 3.1.7 and 3.2.0 through 3.2.3. It is fixed in 2.18.12, 2.21.8, 2.22.4, 3.1.8 and 3.2.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104015

### CVE-2026-104017 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T16:18:06.983
- Description: In jackson-dataformat-protobuf, ProtobufParser._finishBytes() allocates a byte[] from the attacker-controlled length prefix of a length-delimited bytes field before reading the body, without checking the length against the remaining input or the enclosing message. A message of about 6 bytes can force an allocation of about 2 GB, causing an OutOfMemoryError that escapes the parser and crashes the request thread (denial of service). This affects com.fasterxml.jackson.dataformat:jackson-dataformat-protobuf 2.8.0 through 2.18.11, 2.19.0 through 2.21.7 and 2.22.0 through 2.22.3, and tools.jackson.dataformat:jackson-dataformat-protobuf 3.0.0 through 3.1.7 and 3.2.0 through 3.2.3. It is fixed in 2.18.12, 2.21.8, 2.22.4, 3.1.8 and 3.2.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104017

### CVE-2026-135485 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T16:18:15.200
- Description: Comodo Internet Security through 13.0.0.8190 with Cleaning Essentials or Kill Switch installed contains a local privilege escalation vulnerability in the ccekrnl.sys kernel driver (all versions before 13.0.1.8194, shipped as ccekrnl.dat), which creates the \Device\CCEKrnl device without a security descriptor and exposes IOCTL 0x22e01f, which calls ZwOpenProcess from kernel mode with a caller-supplied process ID and access mask and returns the handle to the caller. Any authenticated local user can open the device and obtain a PROCESS_ALL_ACCESS handle to any process, bypassing all access checks including Protected Process Light. An attacker can use the returned handle to terminate any process on the system, including PPL-protected security software such as antivirus and EDR agents, by calling NtTerminateProcess. The same handle also enables full privilege escalation to SYSTEM, for example through parent process spoofing. The vulnerability is fixed in Comodo Internet Security 13.0.1.8194 (ccekrnl.sys 13.0.1.8194). The affected component was also shipped in Xcitium Client Security, from which it was removed by November 5, 2026, and the signed vulnerable driver can be loaded on other Windows hosts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135485

### CVE-2026-140424 — HIGH (CVSS: 8.7)

- Published: 2026-12-01T16:18:21.130
- Description: markdownify-mcp before 1.2.0 contains a path traversal vulnerability in isWithinDirectory() that allows attackers to bypass MD_ALLOWED_PATHS and MD_SHARE_DIR restrictions. Attackers invoking local-file conversion tools directly or via prompt injection can target sibling directories sharing an allowed prefix to read files outside the allowlist.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140424

### CVE-2026-140425 — HIGH (CVSS: 7.3)

- Published: 2026-12-01T16:18:21.290
- Description: Hermes Agent 0.16.0 before 0.22.7 contains a permissive CORS and WebSocket origin check that lets other local-port pages steal the dashboard session token. Attacker content on another localhost port reads the token from GET /, opens /api/ws, calls shell.exec to run OS commands, and reads files via /api/files/download.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140425

### CVE-2026-140427 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T16:18:21.603
- Description: Durable Workflow 2.0.0-alpha.1 before 2.46.1 contains a missing authorization vulnerability that allows worker API callers to act on tasks leased by other workers by supplying only a task id. Attackers can use task ids exposed through the poll endpoint to complete, fail, or heartbeat another worker's task, injecting their own commands into workflow runs or hijacking leases.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140427

### CVE-2026-141307 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T16:18:22.127
- Description: AiSOC 7.2.0 before 24.0.1 contains an authorization bypass vulnerability that allows authenticated MSSP parent-tenant users to link other tenants' detection rules into their own rule packs by UUID. Attackers can assign the pack to a child tenant and query the effective-rules endpoint to read the foreign rule's name, body, severity and category.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141307

### CVE-2026-141311 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T16:18:22.767
- Description: Zr.Admin.NET before 4.0.0 contains a path traversal vulnerability that allows any authenticated user to write files outside the upload directory by supplying crafted fileName and fileDir parameters to /common/UploadFile. Attackers can use parent-directory segments or rooted paths to write or overwrite files anywhere the process can write, including the static web root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141311

### CVE-2026-141324 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T16:18:25.030
- Description: Taskosaur before 0.1.3 contains a missing authorization vulnerability in ProjectInboxController that allows any registered user to access other projects' inboxes because only JwtAuthGuard is applied without project membership checks. Attackers can read IMAP and SMTP settings including encrypted passwords, read synced inbound email, overwrite inbox account settings, and convert messages into tasks in projects they do not belong to.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141324

### CVE-2026-141327 — HIGH (CVSS: 8.7)

- Published: 2026-12-01T16:18:25.507
- Description: AgileConfig before 1.13.4 contains a broken access control vulnerability in PermissionCheckAttribute that allows non-admin users to act on unauthorized applications by supplying their identifiers. Attackers with configuration permissions for one application can search, add, edit and delete another application's configuration entries, exposing stored secrets such as connection strings.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141327

### CVE-2026-141328 — HIGH (CVSS: 8.7)

- Published: 2026-12-01T16:18:25.663
- Description: MeepleStats before commit 17b84d0 contains a missing authentication vulnerability that allows unauthenticated attackers to retrieve all user records via the GET /players route. Attackers can request the unprotected endpoint, which returns players_collection documents without field projection, to obtain emails and Werkzeug password hashes for offline cracking.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141328

### CVE-2026-141329 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T16:18:25.817
- Description: Fossasia eventyay before commit d6e8f9f contains a privilege escalation vulnerability that allows organizer members with team management permissions to grant permissions they do not hold through OrganizerTeamsView. Attackers can submit a TeamForm assigning their own team order, refund, bank transfer, voucher and gift card permissions for every event under the organizer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141329

### CVE-2026-141330 — HIGH (CVSS: 8.6)

- Published: 2026-12-01T16:18:25.970
- Description: oPodSync through 0.6.0 contains a session fixation vulnerability that allows unauthenticated attackers to hijack sessions because GPodder::startSession() accepts an attacker-supplied token passed to session_id() without regeneration after login. Attackers can send victims a login.php link with a chosen token, then poll the Nextcloud login flow v2 endpoint to obtain the victim's login name and persistent app password.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141330

### CVE-2026-141334 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T16:18:26.583
- Description: ValueMelody melody-auth through 1.3.8 contains a privilege escalation vulnerability in impersonateUser that allows users with a limited impersonation role to impersonate super_admin accounts. When S2sConfig.impersonationRoles includes a role such as support, attackers can obtain refresh tokens carrying the target's full roles, gaining super_admin control over the authorization server and relying applications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141334

### CVE-2026-141338 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T16:18:27.203
- Description: inStrain before 1.12.1 contains an OS command injection vulnerability that allows attackers to execute commands by embedding shell syntax in mapping file names. Attackers can supply a BAM or SAM file named with $(...) or backticks, which run_coverm, _sam_to_bam, or subset_bam pass unquoted to a shell, executing commands as the analyst.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141338

### CVE-2026-141339 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T16:18:27.353
- Description: Teriks dgenerate 6.0.0 development builds before commit b64fe08 contain an unsafe deserialization vulnerability in load_hunyuan_dit_clip_image_encoder that allows code execution through fallback pickle loading. Attackers can supply a malicious clip_img_encoder.pt in an adapter repository or folder, forcing torch.load with weights_only=False to run code with user privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141339

### CVE-2026-141340 — HIGH (CVSS: 7.3)

- Published: 2026-12-01T16:18:27.503
- Description: dRep before 4.0.5 contains an OS command injection vulnerability that allows attackers to execute commands by supplying crafted genome file names processed with the ANImf algorithm. Attackers can embed $(...), backticks or semicolons in genome file names so the unquoted nucmer and delta-filter commands run via shell=True execute arbitrary commands as the user during comparison or dereplication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141340

### CVE-2026-141341 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T16:18:27.650
- Description: Coconut through 3.3.0 contains an untrusted search path vulnerability in its Jupyter kernelspec that allows attackers to execute code by placing a malicious coconut package beside a notebook. Because python -m coconut.icoconut puts the notebook's directory first on sys.path, a planted coconut/__init__.py runs as the user when the notebook opens and the kernel auto-starts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141341

### CVE-2026-141342 — HIGH (CVSS: 8.7)

- Published: 2026-12-01T16:18:27.820
- Description: HoloViz Lumen through 1.4.0 contains a remote code execution vulnerability that allows dashboard viewers or Lumen AI chat users to run Python code by submitting YAML parsed with yaml.Loader in lumen.config.load_yaml. Attackers can submit python/object/apply tags through the YAML editor on config.editable dashboards, view spec edits, or prompt-injected LLM output to execute code as the server process and steal data source credentials and LLM API keys.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141342

### CVE-2026-141343 — HIGH (CVSS: 8.5)

- Published: 2026-12-01T16:18:27.990
- Description: DLOmix 0.2.8 before 0.4.1 contains an unsafe deserialization vulnerability that allows attackers to execute code by supplying malicious PyTorch model files to InferencePipeline.load. Attackers can publish a crafted model.pt in a Hugging Face Hub repository loaded via from_pretrained, triggering torch.load with weights_only=False to run code with the user's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141343

### CVE-2026-120665 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-01T17:17:20.197
- Description: Issue summary: A TLS client using Encrypted Client Hello (ECH) can be made to
accept a certificate for a domain chosen by an attacker as valid for the
server name the application requested.

Impact summary: An attacker who can forge DNS responses to a client can
impersonate any server the client connects to using ECH. The client then sends
its application data to the attacker and accepts the attacker's responses as
coming from the requested server.

CWE: CWE-295: Improper Certificate Validation

Description: When ECH is rejected, a client verifies the server's certificate
against the public name in the ECH configuration, so that it can obtain a
corrected configuration, and then aborts the handshake. The server's first
message decides whether ECH was accepted. If that message is a
HelloRetryRequest which rejects ECH, the OpenSSL client switches certificate
verification to the public name but does not treat the rejection as final. A
following ServerHello which signals ECH acceptance then causes the client to
complete the handshake and report ECH success, while the certificate is still
checked against the public name instead of the name the application set with
SSL_set1_dnsname(), SSL_set1_host() or X509_VERIFY_PARAM_set1_host().

ECH configurations are normally obtained from DNS HTTPS records, which are not
authenticated unless DNSSEC is used. An attacker who can forge those records
can give the client an ECH configuration for which it holds the private key,
with a public name for a domain it controls and holds a valid certificate
for. The same forged DNS responses can direct the client to connect to the
attacker's own server. That server can then send a HelloRetryRequest that
rejects ECH followed by a ServerHello that accepts it, and the client will
accept its certificate as authenticating the requested server. The same
applies to a client-facing server in a split-mode ECH deployment, which holds
the ECH private key and a certificate for the public name but must not be able
to impersonate the backend servers.

Only TLS clients that are configured to use ECH are affected. Clients that
send only GREASE ECH and servers are not affected. ECH support was added in
OpenSSL 4.0, it must be explicitly configured by the application, and the
attacker must be able to forge DNS responses to the client or otherwise supply
it with an ECH configuration. For these reasons this issue was assessed as
Moderate severity.

FIPS impact: no
No FIPS modules are affected by this issue as the affected code is outside
the OpenSSL FIPS module boundary.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120665

### CVE-2026-120667 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T17:17:20.510
- Description: Issue summary: An application that parses a maliciously crafted DER CRL,
certificate or CSR from a buffer larger than 4 GiB may trigger a heap buffer
overflow when OpenSSL re-encodes the item's cached encoding.

Impact summary: An attacker who supplies a crafted CRL, certificate or CSR to
an application that parses untrusted DER from a buffer larger than 4 GiB
causes a heap out-of-bounds write of attacker-controlled data, crashing the
process: Denial of Service.

CWE: CWE-787: Out-of-bounds Write

Description: ASN1_item_i2d() encodes an item in two passes, sizing the buffer
first and writing it second. For an item with a cached DER encoding,
ossl_asn1_enc_restore() reports that length through an int while copying the
full long. A cached encoding longer than INT_MAX is reported truncated, so the
caller allocates a small buffer and the second pass copies the whole span into
it.

The cache is kept for the signed parts of CRLs, certificates and CSRs. Parsing
a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and re-encodes that
part, and a CRL inside PKCS#7 or CMS triggers it when the container is parsed.
Certificates reach it at the first X509_verify() or extension-cache
fingerprint, CSRs at X509_REQ_verify(). The attacker must supply a DER object
whose signed part spans more than 2^32 bytes from a buffer of at least 4 GiB,
on a platform with a 64-bit long. TLS, the HTTP CRL fetch, the BIO, PEM,
decoder and store readers cap input below 4 GiB.

The oversized copy runs off the end of the heap mapping and the process dies.
Nothing is read out of bounds or returned to the attacker, and the fixed
overrun size leaves no partial overwrite to steer.

FIPS impact: no
The affected code is outside the FIPS module boundary.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120667

### CVE-2026-123780 — HIGH (CVSS: 7.5)

- Published: 2026-12-01T17:17:22.563
- Description: Issue summary: A peer that can make an OpenSSL TLS or DTLS server process
repeated ClientHellos on the same connection, causes the server to append
every message to a per-connection buffer without any limit. This happens even
if the server does not use ECH (Encrypted Client Hello) support.

Impact summary: An unauthenticated peer can exhaust a server's memory by
sending ClientHellos that the server retains, causing Denial of Service.
Servers in their default configuration are affected, including TLS 1.2 only
servers. The attacker must send as much data as is retained, and the memory is
released when the connection is freed.

CWE: CWE-770: Allocation of Resources Without Limits or Throttling

Description: OpenSSL keeps a per-connection copy of the inner ClientHello so
that ECH (Encrypted Client Hello) can confirm the handshake. However,
the server appends every ClientHello carrying an encrypted_client_hello
extension of type inner to that copy, including ones the server goes on
to refuse, and the copy is only freed with the connection.
Although ECH is only defined for TLS 1.3, this code runs for every ClientHello
a server receives, whether or not the server has an ECH configuration and
whether or not it supports TLS 1.3. ECH support is built in by default.

Any peer that can make a server read one ClientHello after another on the same
connection therefore controls how much memory that connection holds. By
default a TLS 1.2 or DTLS 1.2 server refuses a client-initiated renegotiation
with a warning alert and keeps the connection open, so a client that has
completed a handshake can repeat this indefinitely. A DTLS server doing cookie
exchange (as openssl s_server -dtls does, and as a DTLS listener created with
SSL_new_listener() does by default in OpenSSL 4.1) reads ClientHellos the same
way before the peer's address is validated, as does a TLS 1.3 server that
calls SSL_stateless() repeatedly on one SSL object. Servers using
DTLSv1_listen() are not affected by the cookie exchange path, but are affected
through renegotiation.

Each ClientHello can add up to about 128 KB. The attacker must send as much
data as the server retains, so there is no amplification, and the memory is
freed when the application frees the connection. Because a single connection
can grow without limit and servers in their default configuration are
affected, this issue was assessed as Moderate severity.

FIPS impact: no
The affected code is outside the FIPS module boundary.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123780

### CVE-2026-133347 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-01T17:17:26.997
- Description: Joomla! Core - [20261201] - Core - PHP object injection through file cache guard handling in Joomla 1.5.0-5.4.11, 6.0.0-6.2.1 - The file cache storage removed every occurrence of its protection header from cached data instead of only the leading one, leading to PHP object injection vectors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133347

### CVE-2026-135130 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:30.273
- Description: Insufficiently protected credentials in the apoc.ml.* procedures in Neo4j APOC Extended before 5.26.5 and 2026.01.0 before 2026.10.0 allows an authenticated user who is permitted to execute these procedures to obtain server-configured API keys and AWS credentials via a caller-supplied endpoint or path configuration option that directs outbound requests to a host under the user's control.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135130

### CVE-2026-140118 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:35.063
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on POSIX hosts, asynchronous extraction of an attacker-controlled archive with a deeply nested linkpath causes PathReservations.getDirs() to materialize every ancestor prefix. The quadratic allocation can exhaust the Node.js heap and terminate the process. The reserve() path is not used for this purpose on Windows. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140118

### CVE-2026-140119 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:35.237
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, asynchronous Unpack extraction of an attacker-controlled archive with a deeply nested linkpath reaches the quadratic PathReservations.getDirs() path. This can exhaust the Node.js heap and terminate the process. Synchronous extraction and the Windows reservation path are not affected by this vector. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140119

### CVE-2026-140229 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:35.413
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, when node-tar processes compressed attacker-controlled input, node zlib can materialize the inflated output before maxDecompressionRatio is evaluated. The guard therefore observes an allocation after it occurred rather than bounding it, allowing memory exhaustion despite the configured ratio limit. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140229

### CVE-2026-140230 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:35.583
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, extraction of a crafted archive with a shallow entry path and deeply nested entry.linkpath bypasses the maxDepth guard and drives quadratic PathReservations.getDirs() allocation. A small crafted archive can exhaust the available Node.js heap and terminate the process. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140230

### CVE-2026-140231 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:35.743
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, decompression within the ratio limit is buffered in memory without backpressure, and zero-size entries queue without bound. A service that extracts or lists untrusted compressed archives can be made to use much more memory than the archive size suggests, without hitting the ratio limit. The affected security path includes maxDecompressionRatio, ReadEntry, src/parse.ts:576-577, 551-555, 343. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140231

### CVE-2026-140232 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T17:17:35.910
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.17 until 8.0.0, during asynchronous extraction, string sanitization removes content after a NUL byte only within the same line. A line terminator followed by a later NUL byte can therefore leave that NUL in a pathname passed to an asynchronous filesystem operation, causing an uncaught exception and process termination. Listing and synchronous extraction do not expose this process-crash behavior. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140232

### CVE-2026-140233 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T17:17:36.077
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, an application that repacks attacker-controlled tar input through the documented archive-file input feature route and relies on an entry filter or inspection can be bypassed by conflicting local and global PAX size values. ReadEntry.size can disagree with the body bytes copied to the output, allowing body bytes to become an additional output member that the filter never inspected. Ordinary extraction is not the claimed filter-bypass surface. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140233

### CVE-2026-15268 — HIGH (CVSS: 7.8)

- Published: 2026-12-01T17:17:39.283
- Description: A flaw was found in libvirt. An unprivileged local user with access to a read-only socket can execute arbitrary commands by submitting a crafted nested Uniform Resource Identifier (URI). Because the privileged daemon executes external helper binaries during connection setup prior to applying read-only access restrictions, an attacker can exploit this issue to achieve local privilege escalation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-15268

### CVE-2026-85464 — HIGH (CVSS: 7.6)

- Published: 2026-12-01T17:17:44.620
- Description: A flaw was found in quay-operator. During an upgrade path, the Clair Postgres database is configured with hardcoded 'postgres' credentials. A remote attacker, from any pod on the cluster network, can exploit this by authenticating to the Clair vulnerability database using these publicly-known credentials. This allows for reading and writing of vulnerability scan results and arbitrary SQL execution as the 'postgres' superuser.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-85464

### CVE-2026-140044 — HIGH (CVSS: 8.7)

- Published: 2026-12-01T18:17:26.577
- Description: Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox httpd without an explicit document root or reduced-privilege user when HTTPD_OPTS is unset. In the validated standard OpenRC boot path, the service runs as UID/GID 0 with / as its working directory and listens on port 80. Because BusyBox uses its current directory as the default HTTP home, an unauthenticated network client can retrieve URL-addressable files and special filesystem objects that the root process can open.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140044

### CVE-2026-140234 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T18:17:26.853
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, /\0.*/ truncation stops at \n, \r, U+2028 and U+2029, so NUL bytes survive in ustar, GNU and PAX names: a name differential and an async crash. In async extraction, a name that still contains a NUL reaches fs and throws, which crashes a process that doesn't catch it. With strip, the surviving characters make node-tar's view of the name differ from other tools'. The affected security path includes /\0.*/, \n, \r. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140234

### CVE-2026-140235 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:27.007
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.0 until 8.0.0, parseKV splits length-delimited PAX records on newline characters, so a newline inside a record value can drop the original field and turn a trailing fragment into a forged path, size, linkpath, or other entry attribute. Default extraction confines a forged path to the extraction root. When preservePaths is enabled, the forged path may instead be absolute or contain a parent-directory component. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140235

### CVE-2026-140236 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:27.190
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, ReadEntry still applies PAX size values to GNU and PAX metadata entries, causing node-tar to frame archive bodies differently from other tar implementations. Related inconsistencies can bypass maxMetaEntrySize and reverse local-versus-global PAX precedence. The output-archive variant requires the archive-file input repacking feature or Pack.add(ReadEntry); a mismatch between the declared header size and copied body bytes can create additional members in the output archive. Ordinary creation from filesystem inputs is not that repacking surface. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140236

### CVE-2026-140238 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:27.547
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, newline splitting of PAX extended header records permits attacker-controlled entry attributes to be forged. Direct node-tar extraction without strip can overwrite a path within the extraction target. The npm execution chain additionally requires Windows strip:1 normalization, an overwrite of package.json, and later execution of the injected postinstall script; POSIX npm processing with strip:1 is not affected by that chain. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140238

### CVE-2026-140239 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:27.827
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a PAX Global Extended Header containing linkpath can populate entry.linkpath on every entry returned by tar.Parser without a strict-mode warning. Direct tar.Parser or tar.list consumers that trust this value can create paths or symlinks outside their intended directory, resulting in arbitrary file read or write. Node-tar's own tar.x and tar.extract operations are not affected because Unpack separately rejects an escaping linkpath. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140239

### CVE-2026-140240 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T18:17:27.983
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.2, a small crafted archive can exhaust memory or CPU through several path bookkeeping paths. Asynchronous PathReservations performs excessive work for unbounded linkpath depth and long path components, retains completed reservation state, and stores long names in the normalizeUnicode cache whose entry-count limit does not bound bytes. Separately, filesFilter memoizes path prefixes when the caller supplies a file list. This issue is fixed in version 8.0.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140240

### CVE-2026-140241 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T18:17:28.147
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar fails to handle an exception when automatically detecting Zstandard (zstd) compression on Node.js runtimes without native zstd support. An attacker who can supply a specially crafted input file to the asynchronous file listing or extraction API can cause an uncaught exception that terminates the process, resulting in denial of service. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140241

### CVE-2026-140242 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T18:17:28.307
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.0.0 until 7.5.24, tar: non-finite PAX size (Infinity) bypasses validation, causing extraction entry loss and an uncaught exception when re-packing. The affected security path includes tar, size, 17 size=Infinity\n. This issue is fixed in version 7.5.24.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140242

### CVE-2026-140243 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:28.470
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, there is a symlink escape from the extraction directory via a trailing /. in the entry path. Any application that extracts attacker-supplied tarballs with tar.x() / tar.extract() and then reads, serves, copies or rewrites the extracted files can be pointed at an arbitrary file outside the extraction directory. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140243

### CVE-2026-140244 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:28.623
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, the STRIPABSOLUTEPATH linkpath containment check uses path.resolve and collapses parent components without following an earlier archive-created symlink. A second symlink can therefore be planted inside the extraction root while pointing outside it. A later consumer that reads, serves, copies, or archives the extracted tree can follow the link and read an arbitrary file. Hardlinks and subsequent node-tar writes through the planted link remain blocked. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140244

### CVE-2026-140245 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:28.777
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink linkpath containment bypass via entry paths ending in '/.'. A crafted archive can create a symlink pointing outside the extraction directory using default options and without any warning. The affected security path includes [STRIPABSOLUTEPATH], linkpath, path.posix.dirname(entry.path). This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140245

### CVE-2026-140246 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:28.937
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, SymbolicLink extraction applies Windows-style backslash separator semantics during the linkpath containment check but passes the raw linkpath to the filesystem, where a backslash is an ordinary filename character. A crafted archive can therefore plant a link inside the extraction directory that resolves to a host path outside it. A later consumer can read through the link, but node-tar does not itself establish an arbitrary-write impact. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140246

### CVE-2026-140247 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:29.093
- Description: node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a crafted archive can create a SymbolicLink inside the extraction directory whose linkpath contains a previously created symlink component followed by a parent traversal. STRIPABSOLUTEPATH evaluates the target lexically, but the filesystem follows the earlier symlink first, so the planted link target resolves outside the extraction root. A later consumer that follows the link can read or write outside that root. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140247

### CVE-2026-140248 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:29.267
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, with preservePaths disabled, a crafted archive can first create an in-root symlink and then create a second SymbolicLink whose linkpath traverses that symlink followed by a parent component. STRIPABSOLUTEPATH evaluates the target lexically, while the filesystem follows the first symlink before applying the parent traversal. The resulting link remains inside the extraction tree but points outside it; access outside the root occurs when a later consumer follows the planted link. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140248

### CVE-2026-140249 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T18:17:29.427
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink target escapes the extraction directory through an in-archive symlink chain. An attacker who supplies a tarball can make tar.x() with default options leave symlinks inside the extraction directory that point to any path on the system. tar itself does not write through them, but any later read or write of the extracted files by the application follows them: the demonstration overwrites a file outside the extraction directory and resolves a link to /etc/hostname. This gives arbitrary file read and write as the extracting user. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140249

### CVE-2026-141382 — HIGH (CVSS: 8.1)

- Published: 2026-12-01T18:17:29.760
- Description: Exim before 4.100.3 allows attackers to send SMTP traffic that triggers a heap out-of-bounds write in expansion code running as root. NOTE: this issue occurs because of an incomplete fix for CVE-2026-137702.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141382

### CVE-2026-136936 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-01T19:17:11.340
- Description: Unverified ownership in WebPros SolusVM 2 WHMCS module before 1.0.75 allows WHMCS clients to take over SolusVM 2 accounts via an email address change.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136936

### CVE-2026-140250 — HIGH (CVSS: 7.2)

- Published: 2026-12-01T19:17:14.760
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, tar.x incorrectly validates symbolic link targets when an archive contains chained symbolic links. An attacker who can supply a crafted archive can cause extraction to create a symbolic link that resolves outside the extraction directory. If the application subsequently follows the link, it may disclose or modify files outside that directory with the application's privileges. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140250

### CVE-2026-140251 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T19:17:14.920
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar contains a path-reservation deadlock affecting asynchronous archive extraction on POSIX systems. An attacker who can supply a crafted archive containing an entry whose link target is an ancestor or descendant of its own path can cause extraction to stall indefinitely, resulting in denial of service. Synchronous extraction and extraction on Windows are unaffected. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140251

### CVE-2026-140252 — HIGH (CVSS: 7.1)

- Published: 2026-12-01T19:17:15.080
- Description: node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, during synchronous stream extraction, UnpackSync performs entry work without calling PEND, but inherited nonfatal error handling calls UNPEND after an entry fails. The pending counter becomes negative, so the exactly-zero completion condition is never reached and the stream does not emit end, finish, or close. The default asynchronous API and file-based synchronous API are not affected. This issue is fixed in version 8.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140252
