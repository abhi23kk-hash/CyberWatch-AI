# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-06 21:59 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-130488 — HIGH (CVSS: 8.8)

- Published: 2026-11-29T22:18:15.110
- Description: PAGI::FastAPI versions from 1.0.0 before 1.4.0 for Perl serve requests without registered authentication or CSRF middleware in applications built with to_app.

add_middleware keeps middleware objects in a separate stack. These include PAGI::Middleware classes such as Auth::Basic, and the CSRF middleware that enable_csrf installs. to_app, the entry point the documentation deploys with, never applies that stack, and nothing warns that the middleware does not run. Middleware registered as a code reference is unaffected.

A remote attacker can call protected routes without credentials and forge cross-site state-changing requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130488

### CVE-2026-138314 — LOW (CVSS: 1.9)

- Published: 2026-11-29T22:18:15.243
- Description: A flaw has been found in RT-Thread up to 5.3.0. Affected by this issue is the function msix_table_remap of the file components/drivers/pci/msi/msi.c of the component PCI MSI Driver/MSI-X Driver. Executing a manipulation can lead to improper validation of array index. The attack requires local access. The exploit has been published and may be used. This patch is called f6857f9fb0f8e1a7e6064ed3078e21587d497ea5. A patch should be applied to remediate this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138314

### CVE-2026-138315 — LOW (CVSS: 2.1)

- Published: 2026-11-29T22:18:15.447
- Description: A vulnerability has been found in CodeAstro Student Management System 1.0.1. This affects an unknown part of the file sms/api.py of the component REST API. The manipulation of the argument student leads to authorization bypass. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138315

### CVE-2026-138328 — LOW (CVSS: 2.1)

- Published: 2026-11-29T22:18:15.633
- Description: A vulnerability was found in chenhg5 cc-connect up to 1.5.1-beta.3. This vulnerability affects the function handleUserMessage of the file platform/wps-agentspace/wpsagentspace.go of the component WPS Agentspace Platform Adapter. The manipulation results in missing authorization. It is possible to launch the attack remotely. The exploit has been made public and could be used. Upgrading to version 1.5.1-beta.4 is able to resolve this issue. The patch is identified as 3c3158303bde48d44af642906633f7673584f9e4. The affected component should be upgraded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138328

### CVE-2026-138257 — HIGH (CVSS: 7.5)

- Published: 2026-11-29T23:17:00.347
- Description: HTTP::Message::Signature versions before 0.0.4 for Perl do not limit the number of public keys read from a signatures directory.

The directory is fetched from the host named in the request's Signature-Agent header. Every key in it is decoded and kept, and verify searches all of them for the signature's keyid.

A remote client can point the verifier at a directory holding a very large number of keys, using memory and CPU for each request it verifies.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138257

### CVE-2026-138258 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-29T23:17:00.477
- Description: HTTP::Message::Signature versions before 0.1.1 for Perl download public keys from a client-named host without a response size limit.

To verify a request, the module fetches the signatures directory from the host named in the Signature-Agent header. The default user agent sets no maximum response size, so the whole response is read into memory.

A remote client can send a signed request naming its own server, which then returns an arbitrarily large response and exhausts the verifier's memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138258

### CVE-2026-138259 — HIGH (CVSS: 7.5)

- Published: 2026-11-29T23:17:00.597
- Description: HTTP::Message::Signature versions from 0.1.0 before 0.1.1 for Perl decompress a downloaded signatures directory without a size limit.

The directory is fetched from the host named in the request's Signature-Agent header and decoded according to the response's Content-Encoding, with no limit on the decoded size.

A remote client can name a server that returns a small compressed response which expands to exhaust the verifier's memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138259

### CVE-2026-138329 — LOW (CVSS: 2.1)

- Published: 2026-11-29T23:17:00.720
- Description: A vulnerability was determined in jackwener OpenCLI up to 1.8.8. This issue affects the function installSinglePlugin/installLocalPlugin/installMonorepo/uninstallPlugin of the file src/plugin.ts of the component Plugin Handler. This manipulation of the argument Name causes path traversal. The attack can be initiated remotely. Upgrading to version 2.0.0 is capable of addressing this issue. Patch name: 3653906d3ee882f7ce08bcb1dc51774c202efc5f. It is suggested to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138329

### CVE-2026-138330 — LOW (CVSS: 1.9)

- Published: 2026-11-29T23:17:00.920
- Description: A vulnerability was identified in Anil-matcha open-duet up to 0.8.1. Impacted is the function classify_bash_command of the file backend/app/services/github_classifier.py of the component Git Risk Classifier. Such manipulation leads to improper input validation. Local access is required to approach this attack. The exploit is publicly available and might be used. Upgrading to version 0.8.2 is recommended to address this issue. The name of the patch is de582316ae62fee59bbf523718b33b698b1799fd. Upgrading the affected component is recommended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138330

### CVE-2026-138331 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-29T23:17:01.123
- Description: A security flaw has been discovered in GopeedLab Gopeed up to 2.0.0-beta.3. The affected element is the function DoProxy of the file pkg/rest/api.go of the component Web Proxy Endpoint. Performing a manipulation of the argument X-Target-Uri results in server-side request forgery. The attack may be initiated remotely. Upgrading to version 2.0.0-beta.4 is sufficient to fix this issue. The patch is named 4214765d3966e72e1315b8d78eca23d47fe36a27. It is recommended to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138331

### CVE-2026-138332 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-29T23:17:01.340
- Description: A weakness has been identified in xlang-ai OpenAgents up to ff2e46440699af1324eb25655b622c4a131265bb. The impacted element is the function run_program_local of the file real_agents/data_agent/evaluation/python_evaluator.py of the component Data Agent. Executing a manipulation can lead to code injection. The attack may be launched remotely. This product operates on a rolling release basis, ensuring continuous delivery. Consequently, there are no version details for either affected or updated releases. This patch is called ff2e46440699af1324eb25655b622c4a131265bb. Applying a patch is advised to resolve this issue. The pull request to fix this issue awaits acceptance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138332

### CVE-2026-138443 — LOW (CVSS: 2.3)

- Published: 2026-11-29T23:17:01.557
- Description: uvwt agentdock through 1.2.0 contains a missing authentication vulnerability in the GET /context endpoint that allows attackers to read the capability index without Host or Origin validation. Attackers can use DNS rebinding against default tokenless loopback setups or reach exposed tunnels to disclose filesystem paths, plugin inventory, and memory metadata.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138443

### CVE-2026-138444 — HIGH (CVSS: 8.4)

- Published: 2026-11-29T23:17:01.717
- Description: CHGNet through 0.4.2 contains an insecure deserialization vulnerability that allows attackers to execute code because CHGNet.from_file() calls torch.load() with weights_only=False. Attackers can supply a crafted .pth.tar model file containing a pickle __reduce__ gadget to execute code with the privileges of the user loading it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138444

### CVE-2026-138445 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-29T23:17:01.870
- Description: Umami through 3.5.0 contains an sql injection vulnerability that allows share token holders or authenticated users to inject SQL by supplying a crafted prefix field in Reports API object filters. Attackers can send crafted filters to /api/reports/ endpoints, which getFilterQuery concatenates unquoted into Postgres WHERE clauses, to read or modify data beyond the requested website.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138445

### CVE-2026-40558 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-29T23:17:02.033
- Description: Net::FTP versions before 3.17 for Perl connect the passive data channel to the address named in the server's PASV reply.

The pasv method uses the IP address from the server's 227 reply for the data connection and never compares it with the control connection's peer.

A malicious FTP server can make the client open TCP connections to arbitrary hosts and ports, including internal addresses reachable only from the client.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-40558

### CVE-2026-124290 — MEDIUM (CVSS: 5.9)

- Published: 2026-11-30T00:17:57.517
- Description: Net::Server versions through 2.018 for Perl allow CPU exhaustion via a read_until loop that keeps reading after the client disconnects.

read_until reads one byte per iteration and leaves the loop only once it has the requested number of bytes or a match for the end pattern. Nothing checks the return value of read(), so once the peer has closed the connection every read returns 0 and the loop spins at full CPU. The TCP, UNIX and SSL protocol classes and Net::Server::INET share this loop. The SSLEAY protocol class is not affected.

Net::Server::HTTP reads every request header through read_until, so a client that connects and closes before ending its headers holds a worker at full CPU until timeout_header (15 seconds by default) fires. A stream of such short-lived connections keeps every worker busy. Other callers of read_until without their own timeout spin indefinitely.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124290

### CVE-2026-124291 — MEDIUM (CVSS: 4.3)

- Published: 2026-11-30T00:17:57.647
- Description: Net::Server::Proto::SSL versions through 2.018 for Perl allow clients to hold server processes indefinitely via a TLS handshake that has no timeout and runs before allow/deny checks.

The handshake runs in post_accept, before the client address is read and the allow/deny rules are applied. The listening socket is created without a timeout, so the handshake blocks until the client speaks. A failed handshake dies, and nothing in the server loop catches it without re-throwing it.

A remote client, including one the allow/deny rules reject, can hold a server process with an idle connection, so enough idle connections stop the server from answering. A client that sends plaintext ends a PreFork child process, or stops a Single server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124291

### CVE-2026-124292 — HIGH (CVSS: 7.8)

- Published: 2026-11-30T00:17:57.770
- Description: Net::Server versions through 2.018 for Perl allow the run-as account to take ownership of any file via a symlink at the log or pid file path, which is opened and chowned as root at startup.

A server started as root with a user to drop to opens log_file, pid_file and, in Net::Server::HTTP, access_log_file before the drop, then chowns each path to the run-as user. Both the open and the chown follow a symlink. Root creates a missing target, or opens an existing one for the log files, and the chown hands it to the run-as account.

An account that can write to the directory holding these files, typically the run-as account itself, gains ownership of any file it links to at the next start as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124292

### CVE-2026-124293 — MEDIUM (CVSS: 6.5)

- Published: 2026-11-30T00:17:57.887
- Description: Net::Server::Thread versions through 2.018 for Perl start a handler thread for every connection regardless of max_servers and exit when thread creation fails.

The accept loop waits while threads->list() exceeds max_servers, but each handler thread is detached as soon as it is created, and threads->list() does not count detached threads. The count stays near zero, so the limit never applies. When thread creation fails, the loop calls detach on an undefined value and dies.

A remote client that holds connections open makes the server clone a Perl interpreter for each one until memory or thread limits are reached, and the server process then exits.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124293

### CVE-2026-124294 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-30T00:17:58.000
- Description: Net::Server versions through 2.018 for Perl admit unlisted clients when an allow rule contains top-level alternation, as allow_deny anchors only the first and last branch.

Each allow and deny rule is matched against the peer address, and against the peer hostname under reverse_lookups, as /^$_$/. In a rule with an ungrouped |, the ^ binds to the first branch and the $ to the last, so the rule 10\.0\.0\.1|10\.0\.0\.2 matches any address that starts with 10.0.0.1 or ends with 10.0.0.2.

A remote client at an address the operator never listed, such as 10.0.0.15 or 110.0.0.2, passes the allow check. Under double  reverse_lookups, a hostname rule of the same shape also admits a PTR name such as a.example.attacker.test.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124294

### CVE-2026-124295 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:58.110
- Description: Net::Server::PSGI versions through 2.018 for Perl allow one malformed request to kill a worker or stop a single-process server, as process_request re-throws the error after sending a 500 response.

When header parsing or the application dies, process_request sends the 500 response and then dies with the same error. Nothing above it catches the error without re-throwing it: a PreFork child exits, and the Single server type, whose accept loop has no eval, ends the server.

A remote attacker can kill one worker per request under PreFork, the default server type, for example with an unknown method such as FOO, and can stop a Single server outright.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124295

### CVE-2026-124296 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T00:17:58.223
- Description: Net::Server::HTTP versions through 2.018 for Perl allow a single request to abort a worker with out-of-memory via the client's Content-Length used as a read size in exec_cgi.

exec_cgi forwards the request body to the CGI script with read() calls sized by the Content-Length header. Perl grows the buffer to that size before reading, so a request declaring a huge length aborts the worker with an out-of-memory error that no eval can catch.

The same loop never treats a 0 return from read() as end of input. When the client closes its side before sending the declared body, the remaining length stays unchanged and the loop spins at full CPU until the request times out.

Any server that dispatches requests to a CGI script, including an app target given as an executable, is affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124296

### CVE-2026-124297 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:58.337
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl skip client certificate verification by silently ignoring the verify mode, CA and cipher list options.

SSL_verify_mode, SSL_ca_file, SSL_ca_path and SSL_cipher_list are accepted as configuration and stored on the socket, but bind_SSL applies only the key and certificate files to the TLS context. Nothing warns that the other options have no effect. Net::Server::Proto::SSL honours the same option names.

A server configured to require client certificates completes the handshake with any client and serves it without one. A restricted cipher list falls back to the OpenSSL default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124297

### CVE-2026-124298 — HIGH (CVSS: 8.8)

- Published: 2026-11-30T00:17:58.447
- Description: Net::Server versions through 2.018 for Perl keep root's group privileges after the privilege drop when user is set without group.

When group is not set, post_bind defaults it to the current group list. In a server started as root that list is root's own, so the gid change is skipped and only the uid changes. The real, effective and saved gid stay 0, and the supplementary groups of the starting process are kept. The documentation says group defaults to nobody.

Code running in the server after the drop, such as a compromised request handler, keeps access to files open to group 0 and to root's supplementary groups.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124298

### CVE-2026-124299 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T00:17:58.563
- Description: Net::Server versions through 2.018 for Perl allow file access outside the chroot jail via relative paths when post_bind calls chroot without chdir.

The working directory stays wherever the server was started, outside the new root. Relative paths, and paths climbing from it with .., resolve against the real filesystem.

A request handler that opens a request-influenced relative path can read or write files outside the jail with the run-as user's permissions, which the chroot option exists to prevent.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124299

### CVE-2026-124300 — MEDIUM (CVSS: 6.5)

- Published: 2026-11-30T00:17:58.680
- Description: Net::Server::Thread versions through 2.018 for Perl terminate the whole server when a request timeout alarm fires in a handler thread.

Net::Server::HTTP and Net::Server::PSGI time each request with alarm() and a local ALRM handler. Under the Thread server type that code runs in a handler thread, but the alarm is process-wide and the main thread installs no ALRM handler, so SIGALRM ends the server process.

A remote client that connects and sends an incomplete request, or nothing, stops the server once the header timeout expires.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124300

### CVE-2026-124301 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:58.793
- Description: Net::Server::HTTP versions through 2.018 for Perl allow process exhaustion via a forked child that returns to the accept loop when a trusted script dies in exec_trusted_perl.

exec_trusted_perl forks and the child loads the script with require. When the script dies before any header is sent, the child re-throws the error instead of exiting. The error unwinds into the request handler the child inherited from the worker, which sends a 500 response and returns to the accept loop. The child is now an extra worker that the server never forked, counts or signals, and it keeps running after the server is stopped.

Under the PreFork and Single server types, every request the script rejects with die adds one such process, past max_servers. Each extra worker inherits the failed require, so it fails later requests for that script and spawns another.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124301

### CVE-2026-124302 — MEDIUM (CVSS: 6.5)

- Published: 2026-11-30T00:17:58.907
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl free the TLS session twice when a client socket is closed a second time, as a PSGI streaming response does.

close frees the session handle stored on the client socket but leaves the stale pointer in place, so a second close shuts down and frees it again. Net::Server::PSGI hands the client socket to the application as the streaming writer. Closing the writer, as the PSGI specification asks, is the first close, and the server closes the client again after the request.

A remote client that requests a streaming endpoint of a PSGI server on proto ssleay corrupts the heap of the server process, which then crashes. A Single server stops.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124302

### CVE-2026-124303 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:59.020
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl allow a remote client to kill the server process by ending a connection without a clean TLS session, via stale OpenSSL errors that close treats as fatal.

Read and write failures are classified with Net::SSLeay::get_error, which leaves the OpenSSL error queue as it is. When the connection is closed after the request, close dies if the queue holds any error, and the exception ends the process. A handshake that fails during post_accept dies the same way. Connections rejected by the allow and deny rules are closed through the same path.

A remote client that sends plaintext or a malformed handshake, or with OpenSSL 3 simply connects and closes, kills the PreFork worker handling it or stops a Single server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124303

### CVE-2026-124304 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:59.130
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl allow a remote client to hold a server process at full CPU by disconnecting, via a getline that returns an empty string instead of undef at end of stream.

getline ignores the failure status of the underlying read, so once the peer has closed the connection every call returns a defined empty string. STDIN is tied to the client, so a handler that reads with while (<STDIN>), as the default process_request does, never sees end of file and loops without blocking. The default handler re-arms its 30-second alarm on every pass, so the alarm never fires.

A client that completes a TLS handshake and disconnects keeps one server process busy indefinitely, and repeating this takes every process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124304

### CVE-2026-124305 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-30T00:17:59.243
- Description: Net::Server::PreFork versions through 2.018 for Perl let local users stop the server accepting connections by locking a lock_file that other users can read.

With lock_file set, each PreFork and PreForkSimple child opens the file for writing with default permissions, mode 0666 less the umask, which is usually readable by other users. Outside Windows the children serialize accept with an exclusive flock on that file, and flock needs only a read-only handle.

A local user who can open the file and hold the lock keeps every child from accepting connections for as long as they hold it. A server without lock_file uses a temporary lock file with mode 0600 and is not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124305

### CVE-2026-124306 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-30T00:17:59.357
- Description: Net::Server::HTTP versions through 2.018 for Perl allow a remote client to reach an app handler that a reverse proxy blocks, via dot segments that app dispatch does not remove.

The app setting maps path prefixes to CGI scripts or code references. Dispatch matches each prefix against the request path as received, without removing "." and ".." segments, so GET /admin/../pub runs the handler configured for /admin.

Where a reverse proxy enforces access rules on the normalised path and forwards the original request path, a remote client can run a handler the proxy was meant to block.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124306

### CVE-2026-132784 — HIGH (CVSS: 7.6)

- Published: 2026-11-30T00:17:59.480
- Description: Improper Certificate Validation (CWE-295) and Improper Authentication (CWE-287) in server TLS session resumption (ServerSessionContext and NativeSsl) in Google Conscrypt versions prior to 2.10.0 (Maven packages org.conscrypt:conscrypt-openjdk-uber, org.conscrypt:conscrypt-openjdk, and org.conscrypt:conscrypt-android) allow a remote client to bypass per-connection client certificate trust verification or mTLS client-authentication requirements via TLS 1.2 session resumption (session IDs or session tickets) or TLS 1.3 session tickets when a server shares a single SSLContext across SSLEngine or SSLSocket connections with distinct trust policies. Previously, all server connections created from the same SSLContext inherited a single static session ID context, permitting BoringSSL to resume sessions across connections with different SNI hostnames, client-authentication modes (NONE, WANT, NEED), or endpoint identification algorithms without re-invoking TrustManager verification. Conscrypt 2.10.0 resolves this by binding a SHA-256 digest of the connection's canonicalized SNI hostname, enforced client-authentication mode, and endpoint identification algorithm via SSL_set_session_id_context; servers whose client trust policy varies on other attributes (such as port, source IP, or ALPN) must use separate SSLContext instances.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132784

### CVE-2026-135843 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T00:17:59.663
- Description: Net::Server::PSGI versions through 2.018 for Perl allow a client that stops reading a response to hold a server process indefinitely, as the timeout_idle alarm cannot end a blocked write.

process_request bounds each request with an alarm whose handler dies, and print_psgi_body writes the response to the blocking client socket. When the alarm interrupts a write that has already sent part of its buffer, perl's I/O layer returns the partial count without running the handler and blocks again on the rest, so the handler runs only once the write ends.

A remote attacker who requests a response larger than the socket buffers and then stops reading holds one server process per connection. Enough such connections to reach max_servers stop the server from answering new requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135843

### CVE-2026-138333 — LOW (CVSS: 2.1)

- Published: 2026-11-30T00:17:59.790
- Description: A security vulnerability has been detected in dailydotdev daily up to d8fc89d978eb4a454992349adafa283700c52e31. This affects the function render of the file statusline/statusline.mjs of the component Statusline Handler. The manipulation leads to improper neutralization of escape, meta, or control sequences. Remote exploitation of the attack is possible. This product follows a rolling release approach for continuous delivery, so version details for affected or updated releases are not provided. The identifier of the patch is 5ec8dbe53359f5e322006d251a0cef280ccd3017. It is suggested to install a patch to address this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138333
