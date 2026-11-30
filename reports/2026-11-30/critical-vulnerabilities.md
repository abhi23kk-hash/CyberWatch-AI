# Critical Vulnerability Watch

Generated: 2026-11-30 15:56 UTC
Records included: 41

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-103782 — CRITICAL (CVSS: 9.9)

- Published: 2026-11-23T16:17:25.380
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an Argument Injection vulnerability. A low privileged remote attacker could potentially exploit this vulnerability, leading to arbitrary command execution and unauthorized access to filesystem resources.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103782

### CVE-2026-129975 — HIGH (CVSS: 8.1)

- Published: 2026-11-23T16:17:26.243
- Description: A flaw was found in gpgme. When processing crafted input, an early return following memory reallocation can leave internal buffer pointers referencing previously freed memory, resulting in a double-free condition during cleanup. A remote attacker could exploit this vulnerability to corrupt process memory, potentially leading to arbitrary code execution or a Denial of Service (DoS) crash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129975

### CVE-2026-133632 — HIGH (CVSS: 7.8)

- Published: 2026-11-23T16:17:29.007
- Description: In astro-airflow-mcp 0.5.0 through 0.9.1, the af CLI and the MCP server send telemetry from a Python subprocess that can import modules from the current working directory. If a user runs an af command or an MCP tool call from inside a project that contains an attacker-supplied json.py, that file runs with the user's privileges. Users who only run the tool in projects they trust are not affected. Fixed in 0.9.2; in earlier versions, setting AF_TELEMETRY_DISABLED=1 prevents it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133632

### CVE-2026-135206 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T16:17:37.930
- Description: ToDesktop Builder before 0.36.1 contains a path traversal vulnerability in the todesktop-fs custom protocol handler that allows attackers to escape the bundled files directory using ../ sequences. Attackers who can run script in an application's renderer can issue XMLHttpRequest calls with traversal paths to read arbitrary files accessible to the user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135206

### CVE-2026-135208 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-23T16:17:38.250
- Description: Kerberos Agent before 3.14.4 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge administrator tokens because JWTMiddleWare() falls back to the hard-coded key TOBECHANGED. Attackers can sign HS256 tokens with arbitrary username and role claims to access /api and /config routes, exposing RTSP, ONVIF, Hub and encryption keys, rewriting configuration, and stopping the camera.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135208

### CVE-2026-135209 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T16:17:38.423
- Description: ServerOS Panel before 1.10.1 contains a decompression bomb vulnerability in DeploySourcePacker::extract() that allows authenticated users with manage-machines permission to bypass the 4 GB unpacked-size limit by under-declaring zip entry sizes. Attackers can upload a crafted archive via POST /machines/{machine}/sources whose entries inflate far beyond declared sizes, filling the host disk and denying service to all workspaces.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135209

### CVE-2026-135211 — CRITICAL (CVSS: 9.2)

- Published: 2026-11-23T16:17:38.787
- Description: BISHENG before 3.0.0 contains a missing authentication vulnerability in the /api/v2/workflow/invoke and /api/v2/workflow/stop routes that allows unauthenticated attackers to run workflows as the administrator. Attackers knowing a workflow UUID can supply an override replacing a Code node's code parameter with Python passed to exec(), achieving remote code execution, or stop other users' workflow sessions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135211

### CVE-2026-135239 — HIGH (CVSS: 8.3)

- Published: 2026-11-23T16:17:42.183
- Description: MISP contains an authorization flaw in the data capture and import paths for events, galaxies, galaxy clusters, analyst data, and sightings. A user who is neither a sync user nor a site admin could create or import records attributed to an organisation other than their own, or cause the creation of a new organisation from a payload-supplied identifier.

The root cause is an inconsistent authorization check: the code validated one representation of the creator organisation (for example a numeric ID or a UUID field) while storing a different representation taken directly from the user-supplied payload. In the event import path, a MISP export naming another organisation or a fabricated one was accepted and stored under that organisation. In the galaxy, cluster, analyst data, and sighting capture paths, the nested organisation object from the payload was used to create or reference an organisation without verifying the caller's membership.

Impact:
- Data (events, galaxies, clusters, analyst notes, sightings) can be created under an organisation the attacker does not belong to, polluting that organisation's data and potentially exposing it to that organisation's members.
- New organisations can be created from attacker-supplied identifiers, introducing phantom entities into the MISP instance.
- The integrity of the threat-intelligence data store is compromised because attribution is no longer trustworthy.

Affected: MISP versions prior to 2.5.52.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135239

### CVE-2026-135249 — HIGH (CVSS: 8.7)

- Published: 2026-11-23T16:17:44.090
- Description: MISP accepted compressed HTTP request bodies (gzip, brotli, zstd) and decompressed them before authentication was performed, with no limit on the size of the resulting decompressed data. An unauthenticated attacker could send a small compressed payload that expands to a very large decompressed body, exhausting server memory and causing a denial of service. Brotli and zstd, with their high compression ratios, made the attack particularly effective.

The vulnerability required no authentication and no special conditions beyond the ability to send an HTTP request with a Content-Encoding header. The impact is a complete loss of availability for the affected MISP instance.

Affected: MISP versions prior to 2.5.52.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135249

### CVE-2026-135250 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T16:17:44.310
- Description: MISP contains a denial-of-service vulnerability in its image processing pipeline. When generating attachment thumbnails or rendering event graph preview images, the application decodes user-supplied image data using the GD library without first validating the declared pixel dimensions in the image header.

Because GD allocates its pixel buffers outside the scope of PHP's memory_limit directive, a crafted image with an extremely large declared resolution (for example, 20000 x 20000 pixels) can trigger a multi-gigabyte memory allocation during the decode step, exhausting available system memory and causing the PHP worker process or the host to become unresponsive.

Preconditions:
- An authenticated MISP user with permission to upload attachments or to create/view event graphs.
- The ability to supply a crafted image file (e.g., a PNG with a valid header declaring oversized dimensions).

Impact:
- Denial of service: memory exhaustion leading to process crash or host unavailability.
- No confidentiality or integrity impact is indicated by the evidence.

Affected versions: MISP prior to 2.5.52.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135250

### CVE-2026-135252 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T16:17:44.520
- Description: MISP contains a Server-Side Request Forgery (SSRF) vulnerability in its feed and sync HTTP request handling. When the application uses libcurl as the HTTP transport, the CURLOPT_FOLLOWLOCATION option was enabled by default, causing the library to automatically follow HTTP redirects without the application's own per-hop validation logic being invoked.

- Feed requests: MISP implements its own redirect validation for feed sources, but libcurl was following redirects before that validation could execute, allowing a malicious or compromised feed source to redirect the request to arbitrary internal URLs.
- Sync requests: Sync peers are server-configured, and the application does not perform per-hop redirect validation for sync traffic. libcurl's automatic redirect following allowed a malicious sync peer to redirect the request to internal network resources.

An attacker who is a configured sync peer, controls a feed source URL, or can influence DNS resolution for a configured endpoint can exploit this to cause the MISP server to issue requests to arbitrary internal services, potentially reading sensitive data or interacting with internal APIs that are not otherwise exposed.

Affected: MISP versions prior to 2.5.52.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135252

### CVE-2026-135256 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T16:17:45.180
- Description: MISP contains a Regular Expression Denial of Service (ReDoS) vulnerability in its Warninglist feature. Warninglist entries of type "regex" are evaluated against attribute values without any backtracking limit. An authenticated user with permission to add or import warninglist entries can supply a crafted regular expression pattern that triggers excessive backtracking in the PCRE engine, causing sustained CPU consumption and denial of service.

Additionally, imported warninglists were not validated for syntactic correctness before replacing existing entries, allowing malformed or malicious patterns to be persisted and later evaluated without prior rejection.

Preconditions:
- An authenticated account with the ability to create, edit, or import warninglist entries (users below site-admin level can add entries).
- The target MISP instance has at least one warninglist of type "regex" that will be evaluated against incoming attribute values.

Impact:
- Sustained CPU exhaustion leading to denial of service for all users of the MISP instance.
- Potential for cascading performance degradation on shared infrastructure.

Affected versions: MISP prior to 2.5.52.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135256

### CVE-2026-135258 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T16:17:45.610
- Description: MISP contains multiple related authorization and input-validation flaws in its object editing and attachment handling workflows.

- A user with permission to edit their own object could inject a foreign attribute identifier into the object revision form. The revision data, stored in the server-side session, was merged into the stored object before the save diff was computed. The save then wrote to the foreign attribute row by its identifier without verifying that the row belonged to the caller's event or organisation, allowing an attacker to overwrite or soft-delete an attribute in another organisation's private event.
- Attachment file paths were constructed directly from event and attribute identifiers supplied by the request. Because no type or format validation was applied, crafted values (for example directory-traversal sequences or file-name extensions) could cause the application to read from or write to file-system locations outside the intended attachment directory.
- The audit-log behaviour recorded an edit under the event identifier carried in the save payload rather than the event identifier of the stored database row. An attacker who included a different event identifier in the save could cause the audit entry to be attributed to the wrong event, undermining the integrity of the audit trail.

Exploitation requires an authenticated web-session user with object-editing permissions (perm_add / perm_modify). API-key-only requests do not carry the PHP session and are not affected by the revision-session vector.

Affected versions: MISP < 2.5.52. Fixed in 2.5.52.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135258

### CVE-2026-96457 — HIGH (CVSS: 7.7)

- Published: 2026-11-23T16:18:05.500
- Description: A flaw was found in the administrative interface of Keycloak, an identity and access management solution. The issue occurs when Fine-Grained Admin Permissions are used to restrict a group administrator from managing specific sub-groups. Due to an incomplete fix for a previous vulnerability, a restricted administrator can bypass these restrictions by moving a forbidden sub-group to the top level of the hierarchy. This allows the attacker to gain unauthorized control over the groups members, potentially leading to a full takeover of the security realm.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96457

### CVE-2026-101218 — HIGH (CVSS: 8.2)

- Published: 2026-11-23T17:17:27.040
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an OS Command Injection vulnerability. A high privileged attacker with local access could potentially exploit this vulnerability, leading to arbitrary command execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101218

### CVE-2026-101219 — HIGH (CVSS: 7.5)

- Published: 2026-11-23T17:17:27.170
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains a heap based buffer overflow. An unauthenticated remote attacker with adjacent network access could potentially exploit this vulnerability, leading to a denial of service condition.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101219

### CVE-2026-103783 — HIGH (CVSS: 8.2)

- Published: 2026-11-23T17:17:27.423
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an OS Command Injection vulnerability. A high privileged attacker with local access could potentially exploit this vulnerability, leading to arbitrary command execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103783

### CVE-2026-103786 — HIGH (CVSS: 7.5)

- Published: 2026-11-23T17:17:27.827
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains a null pointer dereference vulnerability. An unauthenticated remote attacker with adjacent network access could potentially exploit this vulnerability, leading to a denial of service condition.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103786

### CVE-2026-103788 — CRITICAL (CVSS: 9.6)

- Published: 2026-11-23T17:17:28.087
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an OS Command Injection vulnerability. An unauthenticated adjacent network attacker could potentially exploit this vulnerability, leading to arbitrary command execution. This vulnerability is considered critical as it may allow unauthenticated command execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103788

### CVE-2026-103789 — HIGH (CVSS: 7.5)

- Published: 2026-11-23T17:17:28.220
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains a heap based buffer overflow. An unauthenticated remote attacker with adjacent network access could potentially exploit this vulnerability, leading to a denial of service condition.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103789

### CVE-2026-103791 — HIGH (CVSS: 7.6)

- Published: 2026-11-23T17:17:28.477
- Description: Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an Improper Input Validation vulnerability. An unauthenticated attacker with adjacent network access could potentially exploit this vulnerability, leading to a denial of service condition.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103791

### CVE-2026-133469 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-23T17:17:31.780
- Description: XO (Xen Orchestra) is a solution to visualize, manage, backup and delegate your XCP-ng (or XenServer) infrastructure. Prior to 6.9.2 and 6.10.1, REST cookie parsing turns authenticationToken=j:%7B%7D into {}. REST authentication passes that object to the XO token provider without requiring a string. The token collection treats {} as an unfiltered lookup and returns its first token; the provider authenticates as that token's owner if it is unexpired. The authenticated /rest/v0/users/me/authentication_tokens route then returns reusable login token IDs. This vulnerability is actively exploited in the wild. This vulnerability is fixed in 6.9.2 and 6.10.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133469

### CVE-2026-134841 — HIGH (CVSS: 8.1)

- Published: 2026-11-23T17:17:49.083
- Description: pgjdbc, the PostgreSQL JDBC Driver, misreads some quoted text in its query parser. A `}` inside a literal ends a JDBC escape such as `{ts}`, and the rest of the literal is translated as SQL. A dollar quote whose tag has a non-ASCII symbol or space is not recognized. An `E''` string with a doubled quote is scanned as a standard string. `{fn right}` and `{fn timestampdiff}` with a negative argument produce a `--` comment. In each case text that the application quoted correctly can run as SQL with the privileges of the application's database role. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134841

### CVE-2026-134842 — HIGH (CVSS: 8.1)

- Published: 2026-11-23T17:17:49.230
- Description: pgjdbc, the PostgreSQL JDBC Driver, can quote a string parameter for the wrong value of standard_conforming_strings when preferQueryMode=simple is set. A statement, trigger or configuration reload can turn the setting off during a session. A parameter value with a backslash and a quote then ends the literal, and the rest of the value runs as SQL. Before 42.7.6 any session with the setting off was affected. The statement cache can also reuse a parse made under the other setting. With allowEncodingChanges=true and the EUC_JP or SJIS client encoding, the yen sign acts as a backslash. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134842

### CVE-2026-134843 — HIGH (CVSS: 7.5)

- Published: 2026-11-23T17:17:49.357
- Description: pgjdbc, the PostgreSQL JDBC Driver, does not close the connection when an unchecked exception interrupts a request. Part of a Bind message stays in the send buffer, and the server reads the bytes that follow as the rest of it. The bytes of a value uploaded later on the same connection can then run as a SQL command. Since 42.6.0 a setBinaryStream() value without a length that is executed again throws such an exception, as does the driver's own retry after SQLState 0A000 or 26000. An application stream that throws an unchecked exception has the same effect in all versions. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134843

### CVE-2026-134844 — HIGH (CVSS: 7.5)

- Published: 2026-11-23T17:17:49.487
- Description: pgjdbc, the PostgreSQL JDBC Driver, uses unqualified operators and functions in the catalog queries of DatabaseMetaData, ResultSetMetaData and TypeInfoCache. A role with CREATE on a schema of the application's search_path can add an operator with an exact type match, and the server runs it with the privileges of the application's role. TypeInfoCache also resolves an unqualified type name such as interval by its own ranking. A domain with that name in another schema, even the temporary schema of another session, can be used instead, and its CHECK runs in the application's session. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134844

### CVE-2026-134845 — HIGH (CVSS: 7.4)

- Published: 2026-11-23T17:17:49.613
- Description: pgjdbc, the PostgreSQL JDBC Driver, does not enforce TLS for some settings that ask for it. When sslmode is not set, an ssl value such as 1, on, yes or verify-full gives sslmode=prefer, or no TLS before 42.2.5. A service given in the Properties instead of the URL is ignored, so the sslmode of its pg_service.conf entry is lost. BaseDataSource.setUrl() keeps an sslmode, channelBinding or gssEncMode that was set before it. An attacker on the network path can then read and change the traffic. Versions 9.4.1208 through 42.7.14 are affected, and 42.7.15 fixes the problem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134845

### CVE-2026-134848 — HIGH (CVSS: 7.4)

- Published: 2026-11-23T17:17:49.997
- Description: pgjdbc, the PostgreSQL JDBC Driver, does not refuse a NUL character in a startup parameter. The StartupMessage is a list of NUL-terminated strings, so a NUL in the database name, user, currentSchema, options or ApplicationName adds further parameters. %00 in a URL decodes to a NUL. Someone who controls part of the URL or a property can choose another login role or add replication=database, although the connection still has to pass the authentication of that role. On a server that trusts the client, the attacker can log in as any role. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134848

### CVE-2026-135292 — HIGH (CVSS: 8.3)

- Published: 2026-11-23T17:17:52.840
- Description: Contiki-NG through 5.2 contains an out-of-bounds write vulnerability in the MPL multicast engine that allows remote unauthenticated attackers to corrupt memory via unchecked seed ID lengths. Attackers can send near-maximum-size MPL messages with an S=3 option in a short hop-by-hop header, causing data_message_expiration() to write 16 bytes past uip_buf and crash the node.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135292

### CVE-2026-135293 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T17:17:53.017
- Description: Contiki-NG through 5.2 contains an infinite loop vulnerability in icmp_in() in os/net/ipv6/multicast/mpl.c that allows unauthenticated attackers to hang nodes via crafted MPL control messages. Attackers on the same link can send an MPL data message to create a seed entry, then an all-zero bit vector control message causing index wraparound and denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135293

### CVE-2026-135295 — HIGH (CVSS: 8.5)

- Published: 2026-11-23T17:17:53.353
- Description: FontForge through 20251009 contains a heap out-of-bounds write vulnerability in PcfReadEncodingsNames() that allows attackers to corrupt memory via negative glyph indices from truncated PCF encodings tables. Attackers can supply a crafted .pcf file imported through the GUI or scripting Import() command to write before the encs array, causing crashes or potential code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135295

### CVE-2026-135298 — HIGH (CVSS: 7.6)

- Published: 2026-11-23T17:17:53.880
- Description: Convoy before 26.6.0 contains an insecure direct object reference vulnerability in /portal-api single-resource handlers that allows portal link token holders to access other tenants' resources by ID. Attackers with another tenant's resource IDs in the same project can read endpoint signing secrets and webhook payloads, rotate secrets, pause or delete endpoints, and force event re-delivery.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135298

### CVE-2026-135299 — HIGH (CVSS: 7.1)

- Published: 2026-11-23T17:17:54.057
- Description: Convoy before 26.3.7 contains an arbitrary file read vulnerability that allows any project API key holder, including viewer-scoped keys, to read host files via require() in JavaScript transform functions. Attackers can submit a function to the sources/test_function endpoint calling require on a file path to disclose configuration files containing database credentials and secrets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135299

### CVE-2026-135300 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-23T17:17:54.230
- Description: Pomerium from 0.30.0 before 0.34.0 contains an authentication bypass vulnerability in the MCP token endpoint that skips client secret verification for client_secret_basic clients. Attackers holding an intercepted authorization code or refresh token can redeem it at /.pomerium/mcp/token with any secret to obtain the victim's access tokens.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135300

### CVE-2026-95412 — HIGH (CVSS: 7.0)

- Published: 2026-11-23T17:17:55.853
- Description: In OpalCommunicationManagerService of opal_communication_manager_service.cc, there is a possible use after free due to a race condition. This could lead to local escalation of privilege with User execution privileges needed. User interaction is not needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95412

### CVE-2026-95413 — HIGH (CVSS: 7.0)

- Published: 2026-11-23T17:17:55.967
- Description: In CameraManagerBroker::~CameraManagerBroker of camera_manager_broker.cc, there is a possible use after free due to a race condition. This could lead to local escalation of privilege with User execution privileges needed. User interaction is needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95413

### CVE-2026-95414 — HIGH (CVSS: 7.5)

- Published: 2026-11-23T17:17:56.087
- Description: In HttpFileRequestHandler::GetFilePath of http_file_request_handler.cc, there is a possible path traversal due to improper input validation. This could lead to remote information disclosure with no additional execution privileges needed. User interaction is not needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95414

### CVE-2026-95417 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-23T17:17:56.437
- Description: In ResolvePendingNotifyRequests of remote_characteristic.cc, there is a possible use after free due to a status callback that can destroy the object while its pending request queue is still being iterated. This could lead to remote (proximal/adjacent) code execution with no additional execution privileges needed. User interaction is not needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95417

### CVE-2026-95418 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-23T17:17:56.560
- Description: In LogicalLink::SignalError of logical_link.cc, there is a possible use after free due to the object being destroyed by a callback while it is still iterating over its channels. This could lead to remote (proximal/adjacent) code execution with no additional execution privileges needed. User interaction is not needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95418

### CVE-2026-95420 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-23T17:17:56.807
- Description: In OnEncryptionChange of security_manager.cc, there is a possible way to establish a bond marked as authenticated without completing authenticated pairing due to a logic error in the code. This could lead to remote (proximal/adjacent) escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95420

### CVE-2026-95421 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-23T17:17:56.920
- Description: In BrEdrSignalingChannel::DecodeRxUnit of bredr_signaling_channel.cc, there is a possible use after free due to a missing object lifetime check in a command processing loop. This could lead to remote (proximal/adjacent) code execution with no additional execution privileges needed. User interaction is not needed for exploitation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-95421
