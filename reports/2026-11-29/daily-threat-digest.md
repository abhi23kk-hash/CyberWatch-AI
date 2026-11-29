# Cybersecurity Daily Intelligence Digest

Generated: 2026-11-29 21:52 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-134761 — MEDIUM (CVSS: 5.8)

- Published: 2026-11-22T22:17:31.267
- Description: libical before 4.0.7 contains a use-after-free and double free vulnerability in icalparser_clean() that allows attackers to corrupt heap memory by supplying truncated iCalendar input. Attackers can provide an iCalendar file or stream missing a matching END line, causing the returned component to be freed twice and crashing applications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134761

### CVE-2026-134762 — LOW (CVSS: 2.1)

- Published: 2026-11-22T22:17:31.450
- Description: ntop nDPI through 6.0 contains a heap out-of-bounds read and unsigned length underflow in ndpi_serializer_get_buffer() in src/lib/ndpi_serializer.c when stripping leading NUL and space bytes. Buffers holding only spaces or NULs, or a used length of 0 set through ndpi_serializer_set_buffer_len(), cause reads past the heap buffer or a wrapped 4294967295 length, crashing the embedding application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134762

### CVE-2026-134763 — LOW (CVSS: 2.1)

- Published: 2026-11-22T22:17:31.630
- Description: FreeRDP before 3.33.1 contains a heap use-after-free vulnerability in the WinPR wLinkedList collection because LinkedList_FreeNode() frees nodes without updating the cached list->current enumerator pointer. When calling code removes the node the enumerator references, LinkedList_Enumerator_MoveNext() or LinkedList_Enumerator_Current() reads freed heap memory, which can crash the process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134763

### CVE-2026-134764 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-22T22:17:31.823
- Description: Ground Station before 0.8.25 contains a path traversal vulnerability that allows authenticated non-administrator operators to write files outside data/decoded via the post_process_pipeline value. Attackers can insert ../ sequences into a scheduled observation's IQ task configuration so SatDump creates directories, overwrites same-named files, and recursively deletes created trees on failure.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134764

### CVE-2026-134765 — HIGH (CVSS: 8.7)

- Published: 2026-11-22T22:17:31.983
- Description: Kirby 5.0.0 before 5.6.4 contains a race condition in Kirby\Api\Upload::processChunk() that allows authenticated users with upload permission to bypass SVG sanitization. Attackers can race concurrent chunked uploads sharing a filename to swap a benign SVG with a script-bearing SVG, executing stored cross-site scripting in the site origin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134765

### CVE-2026-134793 — HIGH (CVSS: 8.5)

- Published: 2026-11-22T22:17:32.177
- Description: Electerm before 5.9.0 on Windows contains an OS command injection vulnerability that allows attackers to execute PowerShell code via crafted file or folder names containing Unicode quote characters. Attackers can deliver names containing U+2019 through archives, WSL distributions, or SMB shares, which break out of getFolderSizeWin() and calcLocal() quoting when victims request folder sizes, executing code as the electerm user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134793

### CVE-2026-134794 — HIGH (CVSS: 7.1)

- Published: 2026-11-22T22:17:32.390
- Description: HedgeDoc before 1.12.1 contains a prototype pollution vulnerability in the POST /history/:noteId endpoint that allows authenticated users to modify Object.prototype by supplying __proto__ as the noteId. Attackers can send a pinned value to /history/__proto__, which historyPost() in lib/history.js assigns onto the prototype, crashing the Node.js process and causing denial of service for all users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134794

### CVE-2026-134795 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-22T22:17:32.570
- Description: graphql-core 3.2.12 before 3.2.14 and 3.3.0rc1 before 3.3.2 contains a denial of service vulnerability that allows unauthenticated attackers to bypass the parser max_tokens limit using long runs of comments. Attackers can submit GraphQL documents of consecutive comments that Lexer.lookahead fully tokenizes before limit checks, consuming CPU and memory proportional to document size.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134795

### CVE-2026-134796 — MEDIUM (CVSS: 6.3)

- Published: 2026-11-22T22:17:32.727
- Description: Donetick before 0.1.86 contains a path traversal vulnerability in the GET /api/v1/assets/*filepath route that allows unauthenticated attackers to bypass URL signature checks by prefixing paths with profiles/. Attackers who know a private upload's storage key can request profiles/../users/<id>/<uuid>.<ext> to retrieve private attachments without a signature or login.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134796

### CVE-2026-134797 — LOW (CVSS: 2.3)

- Published: 2026-11-22T22:17:32.873
- Description: Donetick before 0.1.86 contains a path traversal vulnerability that allows authenticated users to delete other users' files by storing a crafted image value via PUT /api/v1/users. Attackers can set their image to a traversal key and upload a new profile photo, causing storage.Delete to remove other users' attachments or photos under the storage root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134797

### CVE-2026-134798 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-22T22:17:33.040
- Description: Donetick through 0.1.86 contains a blind server-side request forgery vulnerability that allows self-registered users to make the server send requests by setting unvalidated circle webhook or Discord notification URLs. Attackers can point these URLs at loopback or internal services, causing EventsProducer and the Discord notifier to POST partly attacker-influenced bodies to internal network hosts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134798

### CVE-2026-134799 — LOW (CVSS: 2.3)

- Published: 2026-11-22T22:17:33.190
- Description: ByteStash 1.5.0 before 1.6.1 contains a login cross-site request forgery vulnerability in the /api/auth/oidc/callback handler because OIDC state is not bound to the initiating browser. Attackers can start an OIDC login with their own account and lure victims into opening the withheld callback URL, logging them into the attacker's account to read saved snippets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134799

### CVE-2026-134800 — LOW (CVSS: 2.3)

- Published: 2026-11-22T22:17:33.367
- Description: VoidAuth before 1.19.2 contains an insufficient session expiration vulnerability that allows attackers to retain account access because the POST /reset_password/passkey/end handler never calls endUserSessions(). Attackers holding a stolen session cookie keep authenticated access to the victim's account even after the victim recovers it by registering a new passkey.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134800

### CVE-2026-134801 — LOW (CVSS: 2.3)

- Published: 2026-11-22T22:17:33.527
- Description: VoidAuth before 1.19.2 contains an improper verification vulnerability that allows authenticated users to retain the emailVerified flag by changing their email address while EMAIL_VERIFICATION is disabled. Attackers with a previously verified account can set another person's address via the PATCH /email handler, receiving OIDC email_verified=true claims to impersonate that owner in relying applications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134801

### CVE-2026-134802 — HIGH (CVSS: 7.6)

- Published: 2026-11-22T22:17:33.703
- Description: VoidAuth before 1.19.2 contains an access control bypass vulnerability that allows authenticated users to evade stricter ProxyAuth domain rules by sending percent-encoded path separators. Attackers can request paths with encoded slashes, backslashes, semicolons, or dot segments that match a broader rule, reaching restricted paths once the reverse proxy or backend decodes them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134802

### CVE-2026-134803 — HIGH (CVSS: 7.2)

- Published: 2026-11-22T22:17:33.857
- Description: DBHub before 1.7.0 contains a read-only mode bypass vulnerability that allows MCP clients restricted to readonly execute_sql to run write and DDL statements via backslash-escaped quotes. Attackers can hide stacked statements that clear transaction_read_only or COMMIT inside strings misparsed by scanSingleQuotedString, letting them modify or drop MySQL, MariaDB, or PostgreSQL data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134803

### CVE-2026-134804 — HIGH (CVSS: 8.7)

- Published: 2026-11-22T22:17:34.037
- Description: Portainer 2.39.0 before 2.39.9, 2.40.0 before 2.45.4, and 3.0.0 before 3.1.0 contains an authorization bypass vulnerability that allows Standard users to access other users' containers via the WebSocket attach and exec endpoints. Attackers with shared environment access can use leaked container or exec IDs to hijack sessions over /api/websocket/attach or /api/websocket/exec, gaining interactive root shells.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134804

### CVE-2026-134805 — HIGH (CVSS: 7.0)

- Published: 2026-11-22T22:17:34.203
- Description: Zipline before 4.8.3 contains a server-side request forgery vulnerability that allows authenticated OIDC users to make the server fetch arbitrary URLs via the userinfo picture claim. Attackers who control their picture claim at the identity provider can force fetchToDataURL() to request internal or cloud-metadata URLs and read responses from their stored avatar.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134805

### CVE-2026-134806 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-22T22:17:34.380
- Description: Opencast before 20.6 contains a path traversal vulnerability in WorkspaceImpl.toWorkspaceFile that allows authenticated ingest users to write files outside the workspace root via unvalidated element paths. Attackers can submit media packages whose element URIs or identifiers contain ../ sequences, causing Workspace.get to create directories and write fetched content with Opencast process privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134806

### CVE-2026-134807 — MEDIUM (CVSS: 6.3)

- Published: 2026-11-22T22:17:34.537
- Description: Reposilite 3.5.27 before 3.6.7 contains a brute-force protection bypass vulnerability that allows unauthenticated remote attackers to evade login bans by spoofing the X-Forwarded-For header. Attackers can rotate the header value to make unlimited password or token guesses, or forge failed attempts to lock out legitimate clients.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134807

### CVE-2026-134808 — HIGH (CVSS: 7.7)

- Published: 2026-11-22T22:17:34.697
- Description: Gogs before 0.14.4 on Windows contains a path equivalence vulnerability in isRepositoryGitPath that allows authenticated users with write access to bypass .git directory protection using NTFS aliases. Attackers can create, rename or upload files via aliases like git~1 or .git::$INDEX_ALLOCATION to overwrite .git/config or hooks and execute commands as the Gogs process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134808

### CVE-2026-134809 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-22T22:17:34.873
- Description: OpenOLAT 20.2.2 before 20.3.12, 21.0.0 before 21.0.7, and 21.1.0 before 21.1.2 contains a missing authentication vulnerability in the TranscodingDeliveryDispatcher notifyResult callback endpoint. Unauthenticated attackers can POST crafted TranscoderJobResult JSON with attacker-supplied URLs to overwrite transcoded video and audio files and force server-side requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134809

### CVE-2026-134810 — HIGH (CVSS: 7.1)

- Published: 2026-11-22T22:17:35.030
- Description: diaspora* before 0.10.0 contains a path traversal (zip slip) vulnerability in ImportService#unzip_photos_file that allows authenticated users to write files outside the extraction folder. Attackers can upload a crafted photos zip archive during account import with ../ entry names to create new files at arbitrary locations writable by the diaspora* process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134810

### CVE-2026-134811 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-22T22:17:35.183
- Description: diaspora* before 0.10.0 contains an HTML injection vulnerability in Notifier#invite that allows authenticated users to inject HTML or markdown into invitation emails through unescaped profile names. Attackers can set profile first or last names containing raw HTML, links, or images so invitation emails sent from the pod render spoofed content in recipients' mail clients.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134811

### CVE-2026-134812 — HIGH (CVSS: 8.7)

- Published: 2026-11-22T22:17:35.343
- Description: msgpackr before 2.1.4 contains an inefficient algorithmic complexity vulnerability that allows remote attackers to cause denial of service by repeatedly re-decoding buffered incomplete values. Attackers can stream a large container of small elements in small chunks to UnpackrStream or decodeIter, triggering quadratic decoding cost that blocks the Node.js event loop.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134812

### CVE-2026-134813 — HIGH (CVSS: 8.7)

- Published: 2026-11-22T22:17:35.497
- Description: Faye websocket-driver 0.5.0 before 0.8.0, permessage-deflate before 0.2.0, and websocket-extensions before 0.2.0 contain a decompression bomb vulnerability because messages are fully inflated before maxLength is enforced. Unauthenticated remote clients negotiating permessage-deflate can send highly compressible messages, forcing processIncomingMessage() to allocate excessive memory and crash the server process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134813

### CVE-2026-134814 — CRITICAL (CVSS: 9.2)

- Published: 2026-11-22T22:17:35.660
- Description: binary-parser before 2.3.1 contains a code injection vulnerability that allows attackers controlling parser definitions to inject JavaScript through string-typed options passed unvalidated by Context.generateOption(). Attackers can supply crafted length, lengthInBytes, key, tag, offset, or namely() alias values to execute arbitrary JavaScript in the Node.js process when the parser is compiled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134814

### CVE-2026-134815 — CRITICAL (CVSS: 9.2)

- Published: 2026-11-22T22:17:35.807
- Description: simple-git before 4.1.0 contains an argument injection vulnerability that allows attackers to bypass the allowUnsafePack guard by supplying the --exec option to non-push git operations. Attackers who influence arguments passed to listRemote() or raw() can inject --exec for ls-remote, archive, fetch-pack or send-pack to execute commands on the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134815

### CVE-2026-134816 — HIGH (CVSS: 8.2)

- Published: 2026-11-22T22:17:35.973
- Description: sigstore-js @sigstore/oci before 0.8.0 contains a credential exposure vulnerability that leaks registry credentials by replaying OAuth2 password-grant request bodies on cross-origin 307 or 308 redirects. Attackers who can make a trusted token service redirect to their host via open redirect or compromise receive the username and password POSTed by RegistryClient.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134816

### CVE-2026-134817 — HIGH (CVSS: 7.1)

- Published: 2026-11-22T22:17:36.147
- Description: mcp-server-kubernetes before 4.2.0 contains an argument injection vulnerability that allows remote MCP clients to inject kubectl flags by supplying dash-prefixed values as positional operands in tools such as exec_in_pod, kubectl_patch, and kubectl_logs. Attackers connected over SSE or Streamable HTTP transport can supply values like --filename to make kubectl read files from the server host, bypassing file-read restrictions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134817

### CVE-2026-134818 — HIGH (CVSS: 7.1)

- Published: 2026-11-22T22:17:36.307
- Description: oasdiff 1.24.0 before 1.34.1 fails to enforce --allow-external-refs=false when --open is used, because the recordingReader() capture reader in load/capture.go never applies the external-reference policy. Attackers supplying an untrusted OpenAPI spec can use external $ref values to read local files or trigger HTTP requests, with contents uploaded in the review bundle.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134818

### CVE-2026-134819 — HIGH (CVSS: 7.1)

- Published: 2026-11-22T22:17:36.467
- Description: Delta Sharing reference server 1.4.0 before 1.5.0 contains an incorrect permission assignment vulnerability that allows share recipients to read unshared data via container-scoped Azure SAS tokens. Recipients with a valid bearer token can request credentials from the temporary-table-credentials endpoint to read every blob in the storage container, including unshared tables.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134819

### CVE-2026-134820 — MEDIUM (CVSS: 6.3)

- Published: 2026-11-22T22:17:36.620
- Description: Gunicorn 25.2.0 before 27.0.0 contains an HTTP request smuggling vulnerability in the pure-Python ASGI parser that allows unauthenticated remote attackers to desynchronize request framing by sending malformed framing headers. Attackers can send whitespace-padded Transfer-Encoding or Content-Length headers, signed Content-Length values, or invalid chunk terminators to smuggle requests past front-end proxies to the ASGI application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134820

### CVE-2026-134821 — HIGH (CVSS: 8.7)

- Published: 2026-11-22T22:17:36.770
- Description: Gunicorn 25.2.0 before 27.0.0 contains a memory exhaustion vulnerability in the pure-Python ASGI HTTP/1 parser that buffers protocol lines without size limits. Unauthenticated remote attackers can send request lines, headers, chunk-size lines or trailers lacking CRLF to grow worker memory and consume CPU, causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134821

### CVE-2026-134822 — MEDIUM (CVSS: 5.1)

- Published: 2026-11-22T22:17:36.913
- Description: Sustainsys.Saml2 before 1.0.4 and 2.x before 2.11.1 contains an improper signature verification vulnerability that allows attackers to tamper with signed parameters by exploiting mis-parsing in CheckSignature() of Saml2RedirectBinding.cs. Attackers can append data after an extra '=' in RelayState of an intercepted or replayed Redirect-binding message, causing applications to trust the tampered value.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134822
