# Critical Vulnerability Watch

Generated: 2026-12-09 18:11 UTC
Records included: 41

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-141271 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-02T18:18:57.480
- Description: When updating a configuration that has no backing file yet, the Karaf config service used the felix.fileinstall.filename property supplied by the caller to choose the file to write. The fix for CVE-2026-91012 restricted that file to the ${karaf.etc} directory, but files reserved to administrators, such as etc/users.properties and the JMX and shell command ACLs, are located in that directory too. The configuration storage type could also be used to target such a file.


An authenticated user with the manager role, with access to the config shell commands or the config MBean, could overwrite these files and obtain the admin role.




This issue affects Apache Karaf from 4.2.7 before 4.4.13. Users who upgraded to 4.4.12 to address CVE-2026-91012 are still affected.




Users are recommended to upgrade to version 4.4.13 or 4.5.0, which fix the issue: a configuration can only be written to a configuration file named after its own PID or, for a factory configuration, its factory PID. An existing backing file must be a configuration file.

MitigationUsers who can't upgrade should only grant the manager role to users trusted as administrators, or require the admin role for:

  *  edit, property-set, property-append, property-delete and update in etc/org.apache.karaf.command.acl.config.cfg
  *  create, setProperty, appendProperty, deleteProperty and update in etc/jmx.acl.org.apache.karaf.config.cfg


Network access to SSH and JMX should also be restricted.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141271

### CVE-2026-142487 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-02T18:19:00.413
- Description: Joinly 0.3.2 before 0.5.4 contains an unsafe reflection vulnerability in the MCP server that allows unauthenticated network clients to execute code via the joinly-settings HTTP header. Attackers can supply dotted module.class paths such as subprocess.Popen with chosen *_args, which _resolve() imports and instantiates to run commands on the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142487

### CVE-2026-142488 — HIGH (CVSS: 8.8)

- Published: 2026-12-02T18:19:00.570
- Description: Weborf before 1.8 contains a missing authentication and path traversal vulnerability in the WebDAV copy_move() function that allows unauthenticated remote attackers to write files outside the share. Attackers can send COPY or MOVE requests with ../ sequences in the Destination header to overwrite or relocate files writable by the server, potentially enabling code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142488

### CVE-2026-142489 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-02T18:19:00.740
- Description: Weborf before 1.8 contains a CRLF injection vulnerability in auth_check_request() in auth.c that allows unauthenticated remote attackers to bypass the external authentication provider. Attackers can embed percent-encoded CRLF sequences in the request URI to forge the client IP, method, username and password fields, gaining WebDAV write access and potentially remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142489

### CVE-2026-142490 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T18:19:00.893
- Description: Bagpipes through 1.4.1 contains an eval injection vulnerability in bagpipes/fitting/fit.py and posterior.py that allows attackers to execute Python code by supplying a crafted posterior HDF5 file. Attackers can share a project folder containing a malicious .h5 file whose fit_instructions attribute is passed to eval(), executing code as the user running fitting or plotting scripts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142490

### CVE-2026-142491 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T18:19:01.047
- Description: eole through 0.6.8 contains an eval injection vulnerability in pydantic configuration validators that allows attackers to execute Python code by supplying a crafted model directory. Attackers can distribute a model or Hugging Face repository whose config.json contains malicious strings in fields like model.embeddings, executing code as the user loading the model.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142491

### CVE-2026-142492 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T18:19:01.193
- Description: FCEUX through 2.8.0 contains a heap buffer overflow vulnerability in ApplyIPS() in src/file.cpp that allows attackers to write out of bounds by supplying a crafted IPS patch file with a zero-length RLE record. Attackers can distribute a ROM with a malicious sidecar .ips file that is auto-applied on open, writing 65536 chosen bytes at a chosen offset to corrupt heap memory and potentially execute code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142492

### CVE-2026-142494 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:01.523
- Description: libheif 1.20.0 before 1.23.4 contains a memory leak vulnerability in Track::get_next_sample_raw_data() that allows attackers to exhaust process memory by supplying a crafted HEIF image sequence. Attackers can trigger error paths via 'saiz'/'saio' auxiliary data or TAI timestamps, or oversized 'stsz' samples, leaking sample copies or aborting the process through uncaught std::bad_alloc.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142494

### CVE-2026-142495 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:01.697
- Description: libheif 1.19.0 before 1.23.4 contains an allocation of resources without limits vulnerability in Box_iinf::parse() and Box::read_children() that allows attackers to cause denial of service via crafted HEIF files. Attackers can declare a huge number of 'infe' items to trigger quadratic CPU time and gigabytes of heap usage, or overflow the WebAssembly stack in Emscripten builds.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142495

### CVE-2026-142496 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:01.863
- Description: libheif 1.16.0 before 1.23.4 contains an uncontrolled recursion vulnerability in HeifFile::check_for_ref_cycle_recursion() that allows attackers to crash the process via crafted files. Attackers can supply a HEIF or AVIF file under 1 MB with a long linear chain of 'dimg' references to exhaust the stack during heif_context_read_from_file(), causing a segmentation fault.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142496

### CVE-2026-142497 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:02.030
- Description: libheif 1.22.0 before 1.23.4 contains a deadlock vulnerability in ImageItem::decode_image() that allows attackers to hang decoding by supplying a crafted HEIF grid file. Grid tiles referencing each other as alpha auxiliary images cause worker threads to acquire item mutexes in opposite order, blocking the process permanently.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142497

### CVE-2026-142499 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:02.360
- Description: libheif 1.20.0 before 1.23.6 contains a null pointer dereference vulnerability in Track_Visual::decode_next_image_sample() that allows attackers to crash the process via crafted HEIF image sequences. Attackers can map a later chunk in the 'stsc' box to a non-visual 'stsd' sample entry such as 'mp4a', causing heif_track_decode_next_image() to call through a null decoder pointer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142499

### CVE-2026-142500 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:02.533
- Description: libheif 1.22.0 before 1.23.6 contains a memory exhaustion vulnerability in the uncompressed (unci) codec that bypasses the max_total_memory limit for image_tile compressed units. Attackers can supply a crafted 22 KB HEIF file whose tiles are re-inflated per component, causing multi-gigabyte allocations that exhaust memory in the decoding application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142500

### CVE-2026-142501 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:02.697
- Description: libheif 1.19.0 before 1.23.6 contains a CPU exhaustion vulnerability in the uncompressed (unci) codec that re-decompresses and re-reads the entire item for every tile when a cmpC box lacks an icef box. Attackers can supply a crafted few-kilobyte HEIF file with a large tile grid and highly compressed payload to occupy a CPU core for minutes, causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142501

### CVE-2026-142502 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:02.870
- Description: libheif 1.16.0 before 1.23.6 contains an out-of-bounds read vulnerability in Op_Any_RGB_to_YCbCr_420_Sharp::convert_colorspace() that passes unchecked 10-bit or 12-bit RGB samples to SharpYuvConvert(). Attackers can supply a crafted HEIF file producing samples above the declared bit depth so libsharpyuv gamma table lookups read out of bounds, crashing the process or leaking memory into output pixels.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142502

### CVE-2026-142505 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T18:19:03.397
- Description: CyberPanel before 3.0.9 contains a missing authorization vulnerability in the SaveBackupSchedule and AddWPsiteforRemoteBackup handlers that allows authenticated panel users to access other tenants' objects by supplying raw primary keys. Attackers can bind another tenant's WordPress site to a schedule using an attacker-controlled S3 or SFTP destination to exfiltrate site files and database contents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142505

### CVE-2026-142506 — HIGH (CVSS: 7.0)

- Published: 2026-12-02T18:19:03.597
- Description: CyberPanel before 3.0.9 contains a path traversal vulnerability in the cancelRemoteBackup handler in backup/backupManager.py that allows users with the remoteBackups permission to delete arbitrary directories via the unvalidated dir parameter. Attackers can send traversal sequences or space-separated paths in dir to POST /backup/cancelRemoteBackup, causing root-executed rm -rf to delete arbitrary server directories.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142506

### CVE-2026-76811 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T18:19:05.047
- Description: CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, the sparql_query tool does not use the proper request path. querySparqlEndpoint uses the global fetch() and guards it with a single up-front check, assertHostnameResolvesSafe(url.hostname). As a result, a caller-supplied endpoint_url can be used to reach internal-only services and cloud metadata endpoints (e.g. http://169.254.169.254/), exfiltrating their responses back through the tool output. This issue has been patched in version 0.4.110.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-76811

### CVE-2026-76812 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-02T18:19:05.223
- Description: CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, on the project's shipped HTTP deployment, an unauthenticated remote attacker can make the server issue requests to internal-only addresses and read the responses. Pointing the sparql_query tool at an attacker-controlled endpoint that redirects to the cloud instance-metadata service (http://169.254.169.254/…) causes the server to follow the redirect (no re-validation), fetch the metadata, and return it — including, on IMDSv1, temporary IAM role credentials. This yields remote credential theft and lateral movement into the victim's cloud account. This issue has been patched in version 0.4.110.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-76812

### CVE-2026-76813 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T18:19:05.380
- Description: CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.111, makeCkanRequest fetches upstream responses into memory with no size limit and then decompresses them synchronously with no output-size limit. A server_url/endpoint_url (caller-controlled, or reached via a redirect from any portal) that returns an oversized or highly-compressed body forces the server to allocate an attacker-chosen amount of memory and to block its event loop inside a single synchronous gunzipSync/brotliDecompressSync/inflateSync call — crashing or stalling the server. This issue has been patched in version 0.4.111.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-76813

### CVE-2026-107163 — HIGH (CVSS: 7.6)

- Published: 2026-12-02T19:17:51.420
- Description: Apache NiFi 2.0.0 through 2.12.0 replicate authenticated user requests between cluster nodes and identify the user through the X-ProxiedEntitiesChain header. The framework builds that header from the authenticated user, but it does not remove a differently cased copy supplied by the client. Later header normalization can allow the client-supplied value to replace the authenticated user's identity. An authenticated user can therefore cause replicated requests to run as another identity. Apache NiFi installations that are not configured as a cluster are not subject to this vulnerability. Upgrading to Apache NiFi 2.13.0 is the recommended mitigation, which removes case-variant proxied-entity headers before setting the framework-generated value.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107163

### CVE-2026-141545 — HIGH (CVSS: 8.7)

- Published: 2026-12-02T19:18:01.243
- Description: Capminal Contracts are the open-source smart contracts powering the Capminal protocol. Prior to commit 3e26129, capminal-contracts calculates the amount of CAPU minted by ScapStaking.lockAndMintCapu using the mint rate at the pre-mint supply for the entire transaction. A user can therefore receive more CAPU than intended in a single large mint, because the calculation does not account for the increasing mint rate as supply grows. This issue is fixed in commit 3e26129.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141545

### CVE-2026-141547 — HIGH (CVSS: 7.0)

- Published: 2026-12-02T19:18:01.557
- Description: PDM is a Python package and dependency manager. From 2.27.0 until 2.29.8, a repository-controlled pdm.toml can override the global_only setting cache_dir because src/pdm/project/config.py enforces the restriction on writes but not when project configuration is read. In src/pdm/project/core.py, Project.config gives the project value precedence and project_plugins_dir is computed beneath the resulting cache directory. During Core.__init__ in src/pdm/core.py, load_plugins calls site.addsitedir on that directory's site-packages, processing executable .pth import lines before argument parsing. A malicious checkout can therefore execute Python code as the invoking user when PDM runs, including for pdm --version, if the prepared plugin directory matches the checkout path and Python version and PDM_CACHE_DIR is not set. This bypasses the earlier relocation of project plugins out of the checkout for CVE-2026-47781. This issue is fixed in version 2.29.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141547

### CVE-2026-142440 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T19:18:02.657
- Description: A flaw was found in netty-codec-dns. A remote attacker could exploit this vulnerability by sending specially crafted Domain Name System (DNS) messages with oversized record counts to an affected system. Due to missing record limits and excessive memory allocations during message parsing, processing these crafted messages consumes disproportionate system memory and processing time. This can lead to severe application responsiveness issues or a Denial of Service (DoS).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142440

### CVE-2026-142443 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T19:18:03.113
- Description: A flaw was found in netty-codec-http. A remote, unauthenticated attacker could cause a Denial of Service (DoS) by exhausting system memory. By opening a connection and continuously sending request header frames, an attacker forces the component to buffer incoming header data without enforcing size or count limits. This unbounded allocation causes memory usage to grow until the application encounters an out-of-memory error and crashes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142443

### CVE-2026-142444 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T19:18:03.360
- Description: A flaw was found in Netty's delimiter-based frame decoder. An unauthenticated remote attacker could exploit this vulnerability by sending a network data stream that lacks expected delimiters across multiple segments. Because the decoder rescans the accumulated data buffer from the start on each incoming fragment without saving scan progress, processing this input leads to quadratic CPU work, resulting in a Denial of Service (DoS) by exhausting server processing threads.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142444

### CVE-2026-142445 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T19:18:03.610
- Description: A flaw was found in the XmlFrameDecoder component of netty-codec-xml. An unauthenticated remote attacker can exploit this issue by sending incomplete XML data in small, slow transmissions. Because the application rescans the entire data buffer upon receiving each packet, processing time increases significantly with each read. This excessive resource consumption can result in a Denial of Service (DoS) by causing the application to become unresponsive to legitimate requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142445

### CVE-2026-142450 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T19:18:03.763
- Description: A flaw was found in Netty's HTTP/2 codec (netty-codec-http2). An unauthenticated remote attacker could exploit this vulnerability by sending numerous HTTP/2 settings frames with header table size updates while keeping connections open without sending requests. Because the internal buffer holding these updates lacks a size limit and is not drained until request headers are processed, memory usage grows continuously. This can lead to server heap exhaustion and cause a Denial of Service (DoS).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142450

### CVE-2026-142456 — HIGH (CVSS: 8.2)

- Published: 2026-12-02T19:18:05.180
- Description: A flaw was found in netty-codec-haproxy. When processing PROXY v2 header messages containing nested Secure Sockets Layer (SSL) Type-Length-Value (TLV) entries, the encoder incorrectly calculates message length fields. A remote attacker can exploit this issue by sending a specially crafted header, causing downstream decoders to misinterpret trailing application data as header metadata. This allows an attacker to inject unauthorized proxy metadata or cause a denial of service by disrupting downstream connection streams.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142456

### CVE-2026-18543 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-02T19:18:05.880
- Description: GoAnywhere MFT contains a stored cross-site scripting (XSS) vulnerability in the Recent Web User Logins dashboard gadget. An unauthenticated attacker can supply crafted input that is stored and later rendered to an administrator without proper neutralization, resulting in arbitrary JavaScript execution in the administrator's browser session.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-18543

### CVE-2026-5431 — HIGH (CVSS: 8.1)

- Published: 2026-12-02T19:18:06.213
- Description: The Honeywell Experion PKS contains an improper path sanitation. An
attacker could potentially exploit this vulnerability by manipulating writable configuration files, leading to remote code execution (RCE). 




Honeywell recommends updating to the most recent version of 

Honeywell Experion PKS.


The affected Experion PKS products are C300 PCNT05, CN100, C300H, C300PM, EIM, UOC, EHPMX, UEA, and UVA.  The Experion PKS versions affected are from 520.2 through 520.2 TCU11 and from 530 through 530 TCU6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-5431

### CVE-2026-5432 — HIGH (CVSS: 8.1)

- Published: 2026-12-02T19:18:06.420
- Description: The Honeywell Experion PKS contains an out-of-bounds read. An
attacker could potentially exploit this vulnerability by manipulating the data input, leading to system crash. 




Honeywell recommends updating to the most recent version of 

Honeywell Experion PKS.


The affected Experion PKS products are C300 PCNT05, CN100, C300H, C300PM, EIM, UOC, EHPMX, UEA, and UVA.  The Experion PKS versions affected are from 520.2 through 520.2 TCU7 and from 530 through 530 TCU1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-5432

### CVE-2026-141517 — HIGH (CVSS: 7.2)

- Published: 2026-12-02T20:20:39.690
- Description: Improper resolution of path equivalence in the private state protection of Strands Box before 0.2.0 on macOS might allow a local actor who controls a sandboxed workload to run code as the invoking user outside the sandbox via an operator filesystem grant that reaches the box's private state through an alternate path spelling, combined with replacement of the containment helper when a later launch rebuilds it.



To remediate this issue, users should upgrade to version 0.2.0 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141517

### CVE-2026-142441 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T20:20:45.677
- Description: A flaw was found in netty-handler. When processing IP (Internet Protocol) access control rules, the filter improperly de-duplicates nested network ranges without checking whether a rule permits or blocks connections. This flaw allows a remote attacker to bypass access controls and gain unauthorized network access to protected services.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142441

### CVE-2026-136612 — HIGH (CVSS: 8.8)

- Published: 2026-12-02T21:18:05.610
- Description: A flaw was found in Kiali. The /api/tracing/check endpoint accepts a caller-supplied tracing configuration, including the destination URL, and sends Kiali's own ServiceAccount token to that destination. The only authorization required is the ability to view the control-plane namespace. A user with that permission can direct Kiali's ServiceAccount credential, which holds cluster-wide permissions including patching deployments, to a host they control. Additionally, sending the literal obfuscation placeholder as the authentication token causes the endpoint to return the real operator-configured tracing credential to a caller-chosen URL.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136612

### CVE-2026-137601 — HIGH (CVSS: 8.1)

- Published: 2026-12-02T21:18:05.773
- Description: Improper authentication in the external identity provider (Microsoft Entra ID) sign-in flow in Devolutions Server 2026.3.15.0 and earlier allows an authenticated low-privileged user to access another user's account via a client-controlled user name that is not bound to the provider-validated identity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137601

### CVE-2026-138114 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-02T21:18:06.900
- Description: Improper authentication in the login feature in Devolutions Server 2026.3.15.0 and earlier allows an unauthenticated attacker to log in as a domain user via an invalid password.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138114

### CVE-2026-140045 — HIGH (CVSS: 8.7)

- Published: 2026-12-02T21:18:07.307
- Description: Binalyze AIR contains an endpoint that allows an unauthenticated, remote attacker to obtain an authorization token that can remove the agent from a protected endpoint while 'Uninstall Protection' is enabled. Fixed in 5.30.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140045

### CVE-2026-140047 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T21:18:07.637
- Description: Binalyze AIR inherits the permissions of the installation directory and stores active credentials in cleartext in 'config.yml', granting read access to BUILTIN\Users. A local attacker can read the SecurityToken, UninstallPublicKey, CA certificate and all agent/organization identifiers. Fixed in 5.30.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140047

### CVE-2026-140049 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T21:18:07.933
- Description: Binalyze AIR for Windows creates three log files (AIR.Log.txt, AIR.Process.Log.txt, TACTICAL-Legacy.Log.txt) with a NULL discretionary access control list. A local attacker can read, write, inject false entries, truncate, or delete the forensic agent's log files destroying or forging the audit trail of a DFIR platform. Fixed in 5.30.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140049

### CVE-2026-141353 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-02T21:18:08.280
- Description: NASA Trick Simulation Environment prior to version 25.1.0 enables the  "variable server" function by default with no authentication or IP allowlisting. A remote, unauthenticated attacker who can secure a connection to a simulation with variable server enabled can execute arbitrary python commands on the simulation host as the user that started the simulation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141353
