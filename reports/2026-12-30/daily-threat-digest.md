# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-30 20:50 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-102836 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-23T21:18:35.550
- Description: Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.8 and earlier, Pheditor's file manager checks containment using a path string prefix rather than a directory boundary. An authenticated user can read or modify files outside the configured root if an accessible sibling directory shares that prefix; code execution is possible if such a directory also serves executable content. The affected file operations include reading, creating, modifying, renaming, and deleting files. Version 2.0.9 fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102836

### CVE-2026-102838 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T21:18:36.270
- Description: mediasoup is a WebRTC video conferencing system. In the npm package mediasoup before 3.23.0, the Rust crate mediasoup before 0.24.0, and the Rust crate mediasoup-sys before 0.14.0, a Producer publishing AV1 scalable video can cause an out-of-bounds write when mediasoup updates an RTP dependency descriptor. Rewriting a delta frame's descriptor can make it larger than the one received, and the worker copies it into the original extension slot without checking its capacity. This can corrupt forwarded packet data or crash the worker, interrupting other sessions on it. Versions 3.23.0 of the npm package, 0.24.0 of the mediasoup crate, and 0.14.0 of the mediasoup-sys crate fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102838

### CVE-2026-102839 — HIGH (CVSS: 8.3)

- Published: 2026-12-23T21:18:36.427
- Description: vutuv is a social network featuring profiles of individuals and organizations. In versions before 7.141.2, when link screenshots are enabled, a member who controls a linked site can cause the screenshot browser to reach internal HTTP services. The application validates only the initial link, not the browser's subsequent navigation or address resolution, and can publish captured internal content on the member's profile or post. Profile links and single-link posts share the screenshot path. Version 7.141.2 fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102839

### CVE-2026-107344 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T21:18:36.570
- Description: IBM Power Systems Firmware FW1120.00 through FW1120.02, and FW1110.00 through FW1110.32 is affected by a vulnerability in the IBMi partition boot loader. An attacker who can supply or modify a partition boot image can bypass secure boot verification, allowing arbitrary code execution within the affected partition, resulting in a confidentiality, integrity, and availability impact. Other partitions and system firmware are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107344

### CVE-2026-107367 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-23T21:18:36.767
- Description: An authenticated attacker can cause excessive memory allocation via Openwire compressed message body encodings that when inflated cause excessive memory allocations.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 1.0.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107367

### CVE-2026-107673 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-23T21:18:36.893
- Description: IBM Power Systems Firmware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, FW1060.00 through FW1060.82, and FW950.00 through FW950.H4 is affected by a vulnerability in the IBMi partition boot loader. An unauthenticated attacker who can supply or modify partition boot content can, under specific conditions, corrupt the partition boot process, causing the affected partition to become unavailable, resulting in an integrity and availability impact. Other partitions and system firmware are not affected. Recovery depends on the restart configuration of the affected partition; however, repeated exploitation could result in a sustained availability impact.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107673

### CVE-2026-110722 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-23T21:18:37.127
- Description: When an unauthenticated attacker sends an MQTT CONNECT packet with a known subscriber's client ID and fails authentication, the broker inadvertently removes the subscriber's persistent subscription state, forcing the subscriber to re-subscribe when it reconnects.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 2.24.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110722

### CVE-2026-111599 — HIGH (CVSS: 8.8)

- Published: 2026-12-23T21:18:37.267
- Description: A low-privilege, authenticated client can escalate their privileges by using the Core protocol to capture cluster administrative credentials during the initial cluster connection handshake.

This issue affects Apache Artemis: from 2.54.0 through 2.57.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111599

### CVE-2026-115500 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T21:18:37.390
- Description: Improper restriction of XML external entity reference in XPATH selectors allows SSRF and local file disclosure.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 2.28.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115500

### CVE-2026-118033 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-23T21:18:37.523
- Description: An unauthenticated MQTT client can cause the broker to buffer up to 256 MB of heap per connection before authentication occurs.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 1.1.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118033

### CVE-2026-118361 — HIGH (CVSS: 8.0)

- Published: 2026-12-23T21:18:37.647
- Description: IBM Power Systems Firemware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, and FW1060.00 through FW1060.82  is affected by a vulnerability in the partition firmware's Linux image verification. Under specific conditions, an attacker who can influence an administrator to load an attacker chosen OS image can bypass partition secure boot, allowing the image to boot and compromising everything subsequently loaded by that partition. This vulnerability only affects partitions where Linux dynamic key secure boot has been explicitly enabled; partitions using the default configuration are not affected. Other partitions running on the system are not affected. Successful exploitation results in a confidentiality, integrity, and availability impact to the affected partition.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118361

### CVE-2026-119698 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-23T21:18:37.860
- Description: The broker does not redact password field values when returning the results of the following management operations: getAcceptors, getAcceptorsAsJSON, getConnectors, getConnectorsAsJSON. This would allow an authenticated management user to discover, for example, the password for a TLS store used by an acceptor or connector defined in broker.xml.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 1.0.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119698

### CVE-2026-119815 — HIGH (CVSS: 8.1)

- Published: 2026-12-23T21:18:37.990
- Description: An authenticated user with no management permissions can create and invoke a javax.management.loading.MLet MBean via a direct JMX connection (not enabled by default) to load attacker-controlled classes into the broker JVM, bypassing management RBAC.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 1.0.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119815

### CVE-2026-120748 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-23T21:18:38.110
- Description: The broker decodes TypedProperties and Core SessionContinuationMessage packet fields using attacker-controlled length and count values without checking them against the available buffer size, letting an authenticated client crash the broker with a small malicious message.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 1.0.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120748

### CVE-2026-120750 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-23T21:18:38.230
- Description: An authenticated client with no permissions on a target address can cause catastrophic backtracking in the address/security-settings wildcard matcher by supplying a crafted address name, resulting in a denial of service.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 2.4.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120750

### CVE-2026-120751 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T21:18:38.360
- Description: A race between an authorization check and a concurrent security-settings change can leave a revoked permission cached as granted until the cache entry expires.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 2.16.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120751

### CVE-2026-120760 — HIGH (CVSS: 8.5)

- Published: 2026-12-23T21:18:38.483
- Description: An integer overflow in the virtual dataset (VDS) layout decoder of HDF5 1.10.0 through 2.3.0 lets an attacker cause a heap buffer overflow, and possibly execute arbitrary code, via a crafted HDF5 file. The affected function is H5D__virtual_load_layout() in src/H5Dvirtual.c (H5O__layout_decode() in src/H5Olayout.c in 1.14.x and earlier). The mapping count read from the VDS global heap block is multiplied by sizeof(H5O_storage_virtual_ent_t) without an overflow check, so the entry list is allocated too small while the loop bound keeps the full count. The decode loop then writes entries past the end of the buffer. On error, the cleanup in H5D__virtual_free_layout_mappings() walks the same count and calls free() and H5D_close() on pointers read from adjacent heap memory. Opening the dataset with H5Dopen2() is enough to trigger it; no data read is needed. This includes running h5dump or h5ls on the file. The global heap checksum is verified only after decoding, so it does not stop the attack.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120760

### CVE-2026-125305 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-23T21:18:38.660
- Description: An authenticated client with permission to send a message via any supported protocol to an address consumed by an MQTT 5 subscriber can carry a forged internal mqtt.user.property.exists integer property, causing the broker to attempt an oversized array allocation when delivering the message.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0; Apache ActiveMQ Artemis: from 2.21.0 through 2.44.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125305

### CVE-2026-126038 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T21:18:38.900
- Description: An unauthenticated client that sends only the beginning of an HTTP request can hold the connection open indefinitely, because no timeout governs the HTTP decoding and aggregation that follow.

This issue affects Apache Artemis: from 2.50.0 through 2.57.0.

Users are recommended to upgrade to version 2.58.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126038

### CVE-2026-127068 — HIGH (CVSS: 8.5)

- Published: 2026-12-23T21:18:39.033
- Description: IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to bypass security restrictions due to missing authorization.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127068

### CVE-2026-128883 — HIGH (CVSS: 8.1)

- Published: 2026-12-23T21:18:39.410
- Description: IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to obtain sensitive information due to improper authorization.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128883

### CVE-2026-130564 — HIGH (CVSS: 7.4)

- Published: 2026-12-23T21:18:39.643
- Description: IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote attacker to take over an existing user account due to improper authentication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130564

### CVE-2026-146708 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-23T21:18:40.160
- Description: Function Call with Incorrectly Specified Arguments in DPExhaustiveReportHistogram (formerly DPClosedDomainHistogram) in cc/core/impl/aggregation/core/ in Google TensorFlow Federated (google-parfait/tensorflow-federated) from commit 3d8fa0d before commit 24ac024 allows an observer of released histogram outputs to distinguish private aggregate values in violation of the (epsilon, delta) differential privacy guarantee. Before the fix at commit 24ac024, DPExhaustiveReportHistogram could draw Gaussian noise with AddNoise(0) and then add the private aggregate in its own double arithmetic, causing the set of binary64 output values to depend on the aggregate; at epsilon = 1 and delta = 10^-5, approximately 15% of values released at sum 0 cannot be produced at sum 1, revealing with certainty that the sum is not 1. Fixed in commit 24ac024d80b5c3d433dc6a01d1e4d42365778ae8 by calling AddNoise on the private aggregate directly.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146708

### CVE-2026-146782 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-23T21:18:40.303
- Description: Improper neutralization of CRLF sequences ('CRLF injection') vulnerability in Apache Beam Java SDK ElasticsearchIO (org.apache.beam:beam-sdks-java-io-elasticsearch).


This issue affects Apache Beam Java SDK ElasticsearchIO: from 0.5.0 before 2.79.0.


In affected versions, `ElasticsearchIO.write()` and `ElasticsearchIO.docToBulk()` interpolate input elements directly into Elasticsearch newline-delimited `_bulk` API requests and JSON action wrappers without validating that each element is a single JSON object or neutralizing raw line breaks. In pipelines that forward untrusted, unvalidated strings (for example, from messaging queues or external inputs) and without compact JSON re-serialization or line splitting to `ElasticsearchIO`, an attacker who controls input elements can inject arbitrary `_bulk` actions (such as cross-index `delete`, `index`, or `update` requests, including inline Painless scripts if enabled on the cluster) or break out of JSON wrappers on partial-update and scripted-upsert paths, within the permissions of the Elasticsearch credentials configured for the pipeline.


This vulnerability affects only the write transforms (`ElasticsearchIO.write()` and `ElasticsearchIO.docToBulk()`) in the Java SDK ElasticsearchIO connector artifact (`org.apache.beam:beam-sdks-java-io-elasticsearch`). Pipelines that only use `ElasticsearchIO.read()` are not affected. Apache Beam pipelines and deployments that do not use `org.apache.beam:beam-sdks-java-io-elasticsearch` — including other Beam Java SDK modules and I/O connectors, as well as the other SDKs — are not affected.


Users are recommended to upgrade `org.apache.beam:beam-sdks-java-io-elasticsearch` to Apache Beam version 2.79.0, which validates every input element as a single JSON object with no trailing tokens, compacts valid multi-line JSON objects onto a single line, and adds `ErrorHandler` support via `withErrorHandler(...)`.


Mitigation:


Upgrade `org.apache.beam:beam-sdks-java-io-elasticsearch` to version 2.79.0 or later.


If an immediate upgrade is not possible, validate and serialize each input element as a compact (single-line) RFC 8259 JSON object with no trailing tokens before passing it to `ElasticsearchIO.write()` or `ElasticsearchIO.docToBulk()`, and restrict the Elasticsearch credentials used by the pipeline to least-privilege index permissions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146782

### CVE-2026-155831 — HIGH (CVSS: 8.3)

- Published: 2026-12-23T21:18:40.777
- Description: WebP Convert prior to 2.10.3 contains an improper certificate validation vulnerability in the Wpc and Ewww converters, where Wpc::doActualConvert in src/Convert/Converters/Wpc.php and two requests in src/Convert/Converters/Ewww.php set CURLOPT_SSL_VERIFYPEER to false. Attackers with an on-path network position between a site using either converter and its conversion API can present any certificate to read the API key, which is sent in plaintext by default, and every image submitted for conversion, and return forged conversion results. Exploitation requires that the Wpc or Ewww converter is configured, which is not part of the default converter stack.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155831

### CVE-2026-155832 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-23T21:18:40.977
- Description: NocoBase @nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in the blockTemplates:link action, which any signed-in user may call because the plugin grants every blockTemplates action to the loggedIn role and passes the request values unfiltered to repository.create() on the blockTemplateLinks collection. Attackers with an account holding the default member role, which open sign-up grants by default, can send nested association values through uiSchemas to roles and users to create a role with permission on rolesUsers and assign their own account the built-in admin role.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155832

### CVE-2026-155833 — HIGH (CVSS: 8.6)

- Published: 2026-12-23T21:18:41.200
- Description: NocoBase @nocobase/plugin-collection-fdw 2.0.3 through 2.2.64 contains a code execution vulnerability in the databaseServers:testConnection action, which spreads the request values unfiltered into the Database constructor, where Sequelize loads the dialectModulePath option with require(). Attackers whose role holds the pm.data-source-manager.collection-fdw snippet can upload a file containing JavaScript through attachments:create and point dialectModulePath at its stored path to execute arbitrary code in the NocoBase server process. Exploitation requires that the collection-fdw plugin is enabled, which is not the default. NocoBase deprecated the plugin in 2.2 and will not release a fix; users should migrate to the Sync from database data source.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155833

### CVE-2026-156869 — HIGH (CVSS: 8.4)

- Published: 2026-12-23T21:18:41.640
- Description: Chainguard melange through version 0.59.0 allows an attacker to execute arbitrary commands on the host when a user or automated job runs melange license-check on a crafted .melange.yaml file or an APK containing one. During source extraction, melange inserts unescaped values from fetch and git-checkout steps into a shell script and executes it outside the build sandbox. The commands run with the privileges of the account invoking melange. Version 0.59.1 fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156869

### CVE-2026-156983 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-23T21:18:41.783
- Description: Lemonldap::NG::Common versions from 2.0.0 before 2.16.11, from 2.17.0 before 2.21.7, from 2.22.0 before 2.24.0 for Perl allow cross-site scripting because sendError does not escape error messages in HTML error pages.

sendError writes the error message into the HTML error page unescaped, and the page is sent without a Content-Security-Policy header. The SAML logout relay pages of the portal include the value of the relay parameter in their error message.

Example:

  /saml/relaySingleLogoutPOST?relay=<script>...</script>

An attacker can run scripts on the origin of the portal with a crafted link when the SAML issuer is enabled, which it is not by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156983

### CVE-2026-158188 — HIGH (CVSS: 7.6)

- Published: 2026-12-23T21:18:41.907
- Description: Improper Authentication and issuer confusion vulnerability in the Generic Toolbox Auth provider (internal/auth/generic, AuthService.GetClaimsFromHeader) in Google MCP Toolbox for Databases (googleapis/mcp-toolbox) versions 0.31.0 through 1.14.0 (fixed in 1.15.0). When a generic authService is configured in standard tool-level mode (mcpEnabled: false), AuthService.GetClaimsFromHeader verifies the JWT signature against the configured JWKS and validates the aud (audience) claim, but fails to validate the iss (issuer) claim against the configured OIDC discovery issuer (unlike the mcpEnabled: true path in validateJwtToken). In deployments where the configured JWKS trusts signing keys shared across multiple issuers or tenants, an attacker with a valid JWT from a different issuer that shares the same audience can bypass authentication on both /mcp (tools/call) and /api endpoints to invoke tools protected by authRequired. Fixed in v1.15.0 (PR #4296, commit e0d655a223cb6d3334ccf00012ef66675634b552).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158188

### CVE-2026-158226 — HIGH (CVSS: 8.6)

- Published: 2026-12-23T21:18:42.047
- Description: Authentication Bypass by Spoofing and Reliance on Untrusted Inputs in Envoy ext_authz and ext_proc policy enforcement points (internal/envoy/server.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). If a request includes a non-empty X-Mesh-Mcp-Tool HTTP header, the node skips inspecting the JSON-RPC request body and evaluates allowed_tools against the header value. Because the node did not strip or authenticate this header on Envoy endpoints, a caller holding a task-attenuated Biscuit restricted by allowed_tools can set X-Mesh-Mcp-Tool to an allowed tool while invoking a disallowed tool in the JSON-RPC body. An ext_authz check without a request body also bypassed allowed_tools enforcement. Fixed in v0.3.0 by ignoring X-Mesh-Mcp-Tool, reading the MCP tool exclusively from the request body, and denying POST requests to MCP services when no body is provided under an allowed_tools task rule.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158226

### CVE-2026-158227 — HIGH (CVSS: 7.6)

- Published: 2026-12-23T21:18:42.190
- Description: Interpretation Conflict in InspectJSONRPCMCPBody (api/mcp.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). Agent Mesh parsed MCP JSON-RPC request bodies with Go's encoding/json (which matches object keys case-insensitively and lets the last duplicate key win) and forwarded the raw unmodified bytes to the backend MCP server. Case-sensitive backends (such as Python or TypeScript MCP servers) can parse the forwarded payload differently from the policy enforcement point. A caller holding a task-attenuated Biscuit restricted by allowed_tools can send duplicate or differently cased method, params, or name keys so the policy enforcement point authorizes a session handshake or allowed tool while the backend executes a disallowed tool. Fixed in v0.3.0 by enforcing strict, case-sensitive JSON-RPC parsing that rejects duplicate or ambiguously cased keys and drops non-notification requests without an id.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158227

### CVE-2026-158228 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T21:18:42.357
- Description: Missing Authentication for Critical Function and Insufficiently Protected Credentials in the agentmesh-node sidecar in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). The sidecar exposed HTTP /ext_authz, gRPC Envoy Authorization.Check / ext_proc, and /oauth/token endpoints without authenticating the caller as a trusted gateway. For an egress destination, these endpoints returned the brokered upstream credential (a static secret from the node secrets directory or a minted cloud/border token) in the Authorization response header (or token response) to any caller presenting a Biscuit authorized for that egress destination. Any reachable local process or in-cluster peer could call these endpoints directly to extract raw upstream credentials and bypass node-side egress constraints and inspection. Fixed in v0.3.0 by returning upstream credentials and border JWTs only over the Unix domain socket (--socket-path) or to a verified mTLS client certificate (--tls-ca), and returning HTTP 403 on all other transports.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158228

### CVE-2026-158229 — HIGH (CVSS: 8.6)

- Published: 2026-12-23T21:18:42.513
- Description: Incorrect Authorization in the control plane POST /sts/token handler (HandleSTSToken and resolveEgressAudience in internal/controlplane/sts.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). When an egress destination pinned no audience, resolveEgressAudience accepted the caller-supplied audience verbatim, including an audience pinned for a different brokered destination (such as a GCP Workload Identity Pool provider or sts.amazonaws.com). An enrolled node authorized for a broker-less destination could mint a signed border JWT accepted by another destination's cloud IAM trust policy, bypassing served_by, task attenuation, and standing policy for that destination. Fixed in v0.3.0 by deriving the border JWT audience exclusively from egress policy and rejecting any request whose requested or default audience conflicts with another destination's pinned audience.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158229

### CVE-2026-158230 — HIGH (CVSS: 7.6)

- Published: 2026-12-23T21:18:42.653
- Description: Not Failing Securely ('Failing Open') in the control plane POST /sts/token handler (HandleSTSToken and resolveEgressAudience in internal/controlplane/sts.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). Both the served_by check and the audience lookup ignored storage errors when reading egress destinations, failing open and skipping both checks on transient store read errors. Fixed in v0.3.0 by reading the egress policy once and failing closed with HTTP 500 on any storage error other than ErrNotFound.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158230
