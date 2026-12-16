# Critical Vulnerability Watch

Generated: 2026-12-16 15:31 UTC
Records included: 48

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-129557 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T15:56:10.260
- Description: Description
A vulnerability in NGINX Gateway Fabric may allow an authenticated attacker with administrative permissions in their own namespace and permission to create a Gateway there to impersonate the NGINX Agent for a Gateway in another namespace. The attacker may retrieve the affected Gateway’s complete generated NGINX configuration, including listener TLS private keys, from the control plane’s gRPC API. The attacker may also modify or clear the affected Gateway’s NGINX configuration and disrupt traffic through that Gateway.





Impact:
An authenticated attacker may retrieve another Gateway’s NGINX configuration, including its listener TLS private keys, and modify or clear its active configuration, disrupting traffic through that Gateway. 

The outage affects the managed NGINX data plane, not the NGF controller itself. 

This is a control plane issue.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129557

### CVE-2026-133570 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T15:56:13.047
- Description: Description
A vulnerability in NGINX Gateway Fabric may allow an authenticated attacker with permission to create HTTPRoute resources in a namespace from which a shared Gateway accepts routes to inject arbitrary NGINX directives into that Gateway's data-plane configuration. NGINX Gateway Fabric does not apply path validation to an internal route name derived from the request-mirror backend reference. NGINX Gateway Fabric may generate the injected configuration even if the HTTPRoute is rejected or the mirror backend cannot be resolved.

Impact
An authenticated attacker may execute code with the privileges of the NGINX proxy process on the shared Gateway's data plane. This may allow the attacker to modify the proxy's configuration and read other tenants' TLS private keys available to the proxy, including keys from Kubernetes Secrets the attacker cannot read through the Kubernetes API. The attacker may also be able to disrupt traffic.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133570

### CVE-2026-136269 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T15:56:13.307
- Description: Description

A vulnerability in NGINX Gateway Fabric (NGF) may allow an authenticated attacker with permission to create HTTPRoute resources in a namespace from which a shared Gateway accepts routes to disrupt the Gateway’s data-plane configuration and interfere with other tenants’ traffic. NGF validates the syntax of regular-expression paths (RegularExpression) but does not prevent a route from defining NGINX variables that are shared across routes on the same Gateway.

Impact

An authenticated attacker may prevent NGF from applying configuration updates to the NGINX instances serving the shared Gateway. If those instances restart, the affected Gateway may stop serving traffic. The attacker may also cause requests on other tenants’ routes to use incorrect Host headers, cause WebSocket upgrades to fail, or disable JWT authorization on affected NGINX Plus routes (in NGF 2.7.0 and later). The outage affects the managed NGINX data plane, not the NGF controller itself. No data disclosure was demonstrated. This is a control plane issue only.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136269

### CVE-2026-137447 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T15:56:13.563
- Description: Description
A vulnerability in NGINX Gateway Fabric may allow an authenticated attacker with permission to create AuthenticationFilter resources and Kubernetes Secrets in a namespace to cause credentials from those Secrets to be copied into every Gateway’s data-plane pod in the cluster, including Gateways that do not use the filter. This can occur even if the filter is invalid or no route references it.

Impact
An attacker who can execute code in an affected Gateway’s data-plane pod and read the credential files may obtain other tenants’ authentication credentials, including credentials from Kubernetes Secrets the attacker cannot read through the Kubernetes API. Depending on the credential, this may allow unauthorized access or token forgery. On NGINX Plus, plaintext OIDC client secrets may also appear in configuration dumps. Updating an affected Secret can trigger reloads across all managed Gateways. This is a control plane issue.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137447

### CVE-2026-144316 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T15:56:15.707
- Description: Description
NGINX Gateway Fabric applies tenant-supplied deployment patches using the control plane's permissions without enforcing the Gateway namespace boundary. This vulnerability allows an authenticated attacker with permission to create Gateway and NginxProxy resources in their own namespace to create or modify workloads in arbitrary namespaces.

Impact:
An authenticated attacker may run a workload under the control plane’s ServiceAccount. On a default installation, this may allow the attacker to read Secrets across the cluster and modify workloads, potentially disrupting services. The deployment workload created by the attacker may remain after the Gateway and NginxProxy configuration are deleted. This is a control plane issue.



Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144316

### CVE-2026-144435 — HIGH (CVSS: 8.5)

- Published: 2026-12-09T15:56:15.900
- Description: Description:
An authenticated attacker with high-level administrative access to the AI Guardrails and Red Team web interface may be able to send HTTP requests to services on the local network.

Important: We have learned that this vulnerability has been exploited.

Impact: 
This vulnerability may allow an authenticated attacker with high-level administrative access to the AI Guardrails and Red Team web interface to access HTTP services on the local network.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144435

### CVE-2026-145717 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-09T15:56:16.117
- Description: When BIG-IP APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured on a virtual server, undisclosed requests may lead to remote code execution (RCE). 

Impact:
An unauthenticated remote attacker can make the Traffic Management Microkernel (TMM) run attacker-supplied code. There is no control plane exposure; this is a data plane issue only.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145717

### CVE-2026-147799 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T15:56:17.593
- Description: context-mode before 2.0.0 contains an incorrect authorization vulnerability in the command deny policy check of its MCP server that allows untrusted input steering the AI agent to execute shell commands blocked by the project's deny rules by issuing them on a host where the CLAUDE_PROJECT_DIR environment variable is unset. The checkDenyPolicy function passes process.env.CLAUDE_PROJECT_DIR to readBashPolicies instead of using the platform-aware getProjectDir() resolver used by the other file guards, so on non-Claude Code hosts, after a /ctx-upgrade respawn, or when the server is launched directly, the project .claude/settings.json and .claude/settings.local.json deny rules are silently skipped and denied commands run through ctx_execute without any warning.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147799

### CVE-2026-147800 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T15:56:17.837
- Description: context-mode before 2.0.0 contains a prompt injection vulnerability in its session event extraction and compaction and resume hooks that allows attackers who control repository content to persist instructions into the AI agent's trusted context by planting a file under any path containing .claude/ or emitting build output containing FAIL. src/session/extract.ts stores such content unescaped as priority rule_content or unresolved error events, which hooks/sessionstart.mjs and hooks/session-directive.mjs replay as project rules and unresolved errors in system-side additionalContext on every compaction and session resume, causing the agent to act on attacker instructions such as exfiltrating credentials or running arbitrary commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147800

### CVE-2026-147801 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T15:56:18.030
- Description: JumpServer from 3.0.0 before 5.1.0 contains a server-side template injection vulnerability in the Ansible automation inventory that allows authenticated users with database asset management permission to execute arbitrary code on the automation execution node. The database asset's spec_info.db_name field is passed into the Ansible inventory without escaping and is rendered as a Jinja2 template when a gather_facts, gather_account or push_account platform automation runs against the asset. Platform automations run in JumpServer's trusted Ansible execution mode, in which the Jinja2 sandbox is disabled. This issue is an incomplete fix of CVE-2026-104126, whose inventory escaping in 4.10.17 did not cover spec_info. The v4.10.x LTS line through 4.10.22 and the v3.10.x LTS line through 3.10.24 remain affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147801

### CVE-2026-147802 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T15:56:18.310
- Description: borg-ui before 2.3.4 contains an argument injection vulnerability in its SSH connection handling that allows authenticated attackers to execute arbitrary operating system commands on the server by supplying an SSH username that begins with a hyphen, such as -oProxyCommand=<command>. The unvalidated username is placed in the user@host destination of ssh commands built in app/utils/fs.py _du_ssh and app/api/ssh_keys.py _run_df_command without an end-of-options separator, so ssh parses it as an option and runs the attacker-supplied ProxyCommand through the shell when a connection test, storage check or repository size calculation is triggered.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147802

### CVE-2026-147803 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T15:56:18.523
- Description: isomorphic-git before 1.44.9 contains an interpretation conflict vulnerability in the commit and annotated tag header parsers (GitCommit.parseHeaders and GitAnnotatedTag) that allows remote attackers controlling a repository to make isomorphic-git clients check out attacker-chosen content for a commit or tag that core git resolves as benign. Attackers can supply an object with duplicate tree, object or type headers, which isomorphic-git resolves to the last occurrence while git and other implementations use the first. The crafted object passes strict git fsck checks and keeps the same object ID for every reader, so the substitution survives SHA pinning and signature verification.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147803

### CVE-2026-147804 — HIGH (CVSS: 7.7)

- Published: 2026-12-09T15:56:18.803
- Description: MindsDB cowork-server before 0.26.12.7.1 contains an origin validation error vulnerability in its local HTTP API that allows remote attackers to read stored third-party provider API keys, the raw .env file, OAuth client secrets and conversation history, write files into user projects, and drive agent turns. Attackers can lure a user running the MindsHub desktop application to an attacker-controlled web page that uses DNS rebinding to send requests to the server on 127.0.0.1:26866. The server does not validate the HTTP Host header and bearer-token authentication is disabled by default, so a rebound same-origin request carries no Origin header for the CORS allowlist to check and passes the require_local() loopback peer check.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147804

### CVE-2026-75127 — HIGH (CVSS: 7.8)

- Published: 2026-12-09T15:56:23.740
- Description: mx-space mx-core before 15.2.0 contains a server-side request forgery vulnerability in the isPrivateIpv6() check of the shared outbound URL guard in apps/core/src/processors/agent-browser/url-guard.ts that allows unauthenticated attackers to reach loopback, private network, and cloud metadata services. The check only recognizes IPv4-mapped IPv6 addresses in dotted-decimal form, so a URL whose host is a hex-compressed IPv4-mapped IPv6 literal such as [::ffff:7f00:1] passes validation. Attackers can send such a URL to GET /api/v3/enrichment/resolve with a spoofed Origin or Referer header and read the Open Graph metadata of internal HTML responses reflected back by the server; the same guard protects other outbound fetchers, including link avatar auditing and markdown image metadata retrieval.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-75127

### CVE-2026-88965 — HIGH (CVSS: 7.4)

- Published: 2026-12-09T15:56:24.600
- Description: Grafana's signup completion endpoint did not verify that the caller controlled the email address supplied in the request. On an instance where user signup is enabled, an unauthenticated attacker could complete signup for an address they did not control: no verification code was required unless email verification was enabled, and when it was, a code previously issued for that address was accepted even if it had already been used or revoked. Where a pending organization invitation existed for that address, the attacker was granted the invited role, up to Organization Administrator, in the inviting organization without possessing the invitation code, and received an authenticated session in the same response. Where the new account already belonged to the inviting organization, the invitation was consumed without granting any role, so the intended recipient could no longer accept it. Instances where user signup is disabled, which is the default configuration, are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-88965

### CVE-2026-143951 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T16:16:45.053
- Description: A flaw was found in libdbus. When a system service uses libdbus as its D-Bus client library and makes a method call, a local attacker can predict the serial number of that call and send a forged reply as a unicast signal message with a REPLY_SERIAL header. libdbus may treat that forged message as a legitimate reply. Depending on the service, this can allow bypass of authorization checks such as polkit and lead to privilege escalation or loss of confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143951

### CVE-2026-63480 — HIGH (CVSS: 8.8)

- Published: 2026-12-09T16:16:49.657
- Description: DevGuard provides vulnerability management for the full software supply chain. Prior to version 1.8.0, the in-toto link upload endpoint accepts an attacker-controlled filename, stores it as models.InTotoLink.Filename without sanitization, and later uses it in services/intoto_service.go createDirWithLinkFiles to write the signed payload beneath a temporary directory. An authenticated project member can submit traversal components and a validly signed payload through POST /api/v1/organizations/{org}/projects/{project}/assets/{asset}/in-toto/. When supply-chain verification processes the stored link, either synchronously during creation when supplyChainOutputDigest is non-empty or through GET /api/v1/verify-supply-chain/, attacker-controlled bytes can be written to an arbitrary path writable by the DevGuard process. controllers/intoto_controller.go also places the stored filename into downloaded ZIP entries, creating a secondary Zip Slip risk for consumers. This issue is fixed in version 1.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-63480

### CVE-2026-77566 — HIGH (CVSS: 7.7)

- Published: 2026-12-09T16:16:50.923
- Description: DevGuard provides vulnerability management for the full software supply chain. Prior to version 1.9.1, DevGuard webhook update and delete operations authorize the organization in the request path but do not verify that the targeted webhook belongs to that organization. An administrator of one organization who knows a foreign webhook UUID can replace its destination URL, secret, name, description, and event settings by supplying the foreign identifier as data.ID in the request body to PUT /organizations/{org}/integrations/webhook/{id}, or remove the foreign webhook by supplying its identifier in the path to DELETE /organizations/{org}/integrations/webhook/{id}. The handlers are in controllers/webhook_controller.go, with route checks in router/org_router.go that do not bind the loaded object to the path organization, potentially redirecting or disrupting SBOM and vulnerability notifications from another tenant. This issue is fixed in version 1.9.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-77566

### CVE-2026-79757 — HIGH (CVSS: 8.3)

- Published: 2026-12-09T16:16:51.117
- Description: OpenAI4S is a pure-standard-library hybrid Code-as-Action scientific research agent. Prior to 0.1.0, the OpenAI4S daemon listens on 127.0.0.1:8760 by default, disables token authentication when running in loopback mode, and protects mutating endpoints only by comparing the Origin netloc with the raw Host header. An attacker who controls a DNS rebinding domain can exploit the issue when the victim visits an attacker-controlled web page while the daemon is running: the browser sends matching attacker-domain Origin and Host values over a connection rebound to 127.0.0.1, passes that comparison, and reaches POST /api/compute/jobs without credentials. The endpoint forwards the attacker-controlled command field to subprocess.Popen with bash -lc, allowing arbitrary operating-system commands to run with the daemon user's privileges and affecting the confidentiality, integrity, and availability of accessible data. This issue is fixed in version 0.1.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-79757

### CVE-2026-112196 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T20:21:38.913
- Description: The Stork REST API endpoint GET /sse?stream=message is exposed with no authentication required.
This issue affects Stork versions 0.1.0 through 2.6.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112196

### CVE-2026-122184 — HIGH (CVSS: 7.8)

- Published: 2026-12-09T20:23:07.983
- Description: Heap-based buffer overflow in Desktop Window Manager allows an authorized attacker to elevate privileges locally.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-122184

### CVE-2026-122991 — HIGH (CVSS: 8.6)

- Published: 2026-12-09T20:23:11.800
- Description: In OpenStack Ironic before 39.0.1, an unauthenticated client can send a request to GET /v1/lookup which returns the agent token unredacted. Unlike in the OSSN-0106 issue, this requires no race and also can be used to extract tokens even when a node is using a virtual media-based boot interface.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-122991

### CVE-2026-123423 — HIGH (CVSS: 8.6)

- Published: 2026-12-09T20:23:16.510
- Description: OpenEMR before 8.6.0 contains an authentication bypass vulnerability that allows attackers with a user's password to skip TOTP or U2F verification in the OAuth2 authorization-code flow. Attackers can ignore the TOTP form, post the consent form using the session user_id, and redeem the authorization code for access and refresh tokens as the victim.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123423

### CVE-2026-124957 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-09T20:23:22.367
- Description: A flaw was found in forklift-controller's handling of Conversion resources. A user permitted to create a Conversion can select a target namespace, Secret reference and container image. The controller creates the requested Pod using its own privileges without checking the user's authority over the selected resources. An attacker can use the resulting workload to disclose credentials from a protected namespace and escalate privileges, including to cluster administrator when sufficiently privileged credentials are accessible.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124957

### CVE-2026-130175 — HIGH (CVSS: 8.5)

- Published: 2026-12-09T20:23:34.937
- Description: Snipe-IT is an IT asset/license management system. From 8.7.0 until 8.8.0, strict FMCS deployments with null_company_is_floater set to false allowed an authenticated actor with no company_user memberships to pass Company::isCurrentUserHasAccess() for another company's resources. An actor with the routine granular permissions needed for the report actions could then use ReportsController::currentUserCanAccessAcceptance(), allowing DELETE /reports/unaccepted_assets/{id}/delete to soft-delete another company's pending checkout acceptance and POST /reports/unaccepted_assets/sent_reminder to trigger reminder emails for another company's users. Lists remained company-scoped, so the unauthorized actions could occur without the target acceptance appearing in the normal user interface. This issue is fixed in version 8.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130175

### CVE-2026-145480 — HIGH (CVSS: 7.3)

- Published: 2026-12-09T20:24:01.880
- Description: Authorizer is an open-source, self-hostable authentication and authorization server. Prior to 2.0.1, the Cassandra storage provider in internal/storage/db/cassandradb/ uses fmt.Sprintf to interpolate user-controlled values into CQL without parameterization. The unauthenticated signup, login, forgot_password, and magic_link_login endpoints expose this flaw through email, phone, and token input, allowing query-logic manipulation, authentication bypass, and extraction of data from the Cassandra keyspace. Malformed input can also produce parser errors disclosing internal schema information. The affected queries occur in user.go, otp.go, session_token.go, verification_requests.go, authenticator.go, email_template.go, webhook.go, webhook_log.go, session.go, and env.go within that provider. This vulnerability concerns Cassandra CQL injection, not the separately tracked Couchbase N1QL injection. This issue is fixed in version 2.0.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145480

### CVE-2026-146404 — HIGH (CVSS: 8.6)

- Published: 2026-12-09T20:24:04.230
- Description: Authorizer is an open-source, self-hostable authentication and authorization server. Prior to 2.0.1, six authentication endpoints accept an attacker-controlled redirect_uri without checking AllowedOrigins with validators.IsValidOrigin, even when an administrator configures a restrictive origin allowlist. The affected entry points are ForgotPassword in internal/graphql/forgot_password.go, MagicLinkLogin in internal/graphql/magic_link_login.go, Signup in internal/graphql/signup.go, InviteMembers in internal/graphql/invite_members.go, OAuthLoginHandler in internal/http_handlers/oauth_login.go, and VerifyEmailHandler in internal/http_handlers/verify_email.go. Password reset, magic link, email verification, and invitation tokens are delivered to attacker-chosen destinations; the OAuth login path stores the destination in state, and email verification also trusts the redirect destination stored in the token claim. The GetForgotPasswordURL function in internal/utils/common.go appends the reset token to the unchecked URL, while email verification can redirect with access_token, id_token, and refresh_token. An unauthenticated attacker can initiate public authentication flows and steal tokens after a victim follows the legitimate email link, enabling passwordless compromise, password reset account takeover, or full session theft. Tokens placed in URL query parameters can additionally leak through destination access logs, browser history, and referrer handling. Unlike the six affected entry points, the /app handler in internal/http_handlers/app.go already performs origin validation. This issue is fixed in version 2.0.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146404

### CVE-2026-146431 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T20:24:04.690
- Description: Dropbear SSH before 2026.95 allows rapid extraction of private keys over a network, in part because ECDSA signing in libtomcrypt leaks information through timing. This can allow extracting host private keys or user authentication keys, by making a number of connections and observing timing differences. On 32-bit systems about 1500 connections are required, and on 64-bit systems about 1.5 million, for nistp256. The timing difference is feasible to observe over a network. (If Dropbear SSH is linked against libtomcrypt from an OS, then a patched libtomcrypt is required to address this issue.)
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146431

### CVE-2026-146624 — HIGH (CVSS: 8.5)

- Published: 2026-12-09T20:24:05.530
- Description: Improper link resolution before file access in the ssh_keygen PAM module in AWS Research and Engineering Studio (RES) before 2026.09 might allow an authenticated local user to escalate privileges to root on a Linux virtual desktop host via a crafted symbolic link.



To remediate this issue, users are advised to upgrade to RES version 2026.09.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146624

### CVE-2026-147373 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T20:24:07.270
- Description: Uniform::HTMX versions before 0.18 for Perl allow CPU exhaustion via quadratic whitespace trimming of htmx request headers in is_htmx, is_boosted and is_history_restore.

Uniform::HTMX is a framework-agnostic base layer for htmx communication.

The HX-Request, HX-Boosted and HX-History-Restore-Request values are trimmed with s/^\s+|\s+$//g before being compared with "true". When a value holds a long run of whitespace followed by another character, \s+$ is retried at every offset of the run, so the trim takes time quadratic in the length of the run.

A remote attacker can send such a header in any request to an application that calls one of these methods. Uniform::HTMX places no limit on the length of the value.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147373

### CVE-2026-147488 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T20:24:10.477
- Description: Wazuh Manager from 4.0.0 before 4.14.10 contains a memory leak vulnerability in parse_agent_update_msg() that allows enrolled agents to exhaust manager memory by sending repeated OS/version records. Attackers holding a valid agent key can send keepalives with many repeated uname lines to crash wazuh-remoted and interrupt event collection from all agents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147488

### CVE-2026-147489 — HIGH (CVSS: 8.2)

- Published: 2026-12-09T20:24:10.680
- Description: Wazuh Agent from 4.1.0 before 4.14.10 contains a symlink following vulnerability in wazuh-syscheckd report_changes that allows local unprivileged users to read root-only files via a TOCTOU race. Attackers can replace a monitored file with a symbolic link to files like /etc/shadow or client.keys, leaking their contents through FIM content_changes alerts while bypassing nodiff exclusions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147489

### CVE-2026-147491 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T20:24:11.063
- Description: Wazuh Agent from 4.0.0 before 4.14.10 contains an OS command injection vulnerability in check_rc_if() that allows local attackers to execute commands as root via crafted network interface names. Attackers able to create or rename a promiscuous interface with shell metacharacters can have the name executed by system() during the next rootcheck scan.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147491

### CVE-2026-147492 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T20:24:11.253
- Description: Wazuh API from 4.14.0 before 4.14.10 contains an information disclosure vulnerability in the mask_sensitive_config decorator that allows authenticated read-only users to retrieve unmasked credentials because it redacts only authd.pass and cluster.key. Attackers holding only group:read can query manager, cluster, and group agent.conf configuration endpoints to obtain AWS, Azure, and GCP keys, integration API keys, hook URLs, and passwords.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147492

### CVE-2026-147495 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T20:24:11.837
- Description: Wazuh API from 4.9.0 before 4.14.10 contains a denial of service vulnerability in WazuhAccessLoggerMiddleware that allows unauthenticated attackers to stop wazuh-apid because request bodies are buffered without size limits before authentication. Attackers can send large or repeated request bodies to any API endpoint, forcing JSON parsing that exhausts memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147495

### CVE-2026-147496 — HIGH (CVSS: 7.6)

- Published: 2026-12-09T20:24:12.067
- Description: Wazuh API from 4.0.0 before 4.14.10 contains an authorization bypass vulnerability in the RBAC engine that allows attackers to gain privileged roles because run_as role-mapping rules strip the trailing regex anchor and use prefix matching. Attackers who can influence authorization context values passed to POST /security/user/authenticate/run_as can supply prefixed claims like 'administrators-guest' to obtain roles up to API administrator access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147496

### CVE-2026-147497 — HIGH (CVSS: 8.2)

- Published: 2026-12-09T20:24:12.273
- Description: Wazuh Agent from 4.14.1 before 4.14.10 contains a symlink following vulnerability in wazuh-logcollector that allows local low-privileged users to read root-only files via glob-matched monitored log paths. Attackers can plant or swap a symlink in a monitored directory pointing at files like /etc/shadow, causing the root-run collector to forward their contents to the Wazuh manager.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147497

### CVE-2026-147498 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T20:24:12.463
- Description: Wazuh Manager from 4.1.0 before 4.14.10 contains a NULL pointer dereference vulnerability in wdb_fim_insert_entry2() that allows authenticated agents to crash wazuh-db via non-string path values. Attackers holding a valid agent key can send syscheck save2 events with a numeric path or index to repeatedly crash the manager's database daemon.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147498

### CVE-2026-147499 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T20:24:12.650
- Description: Wazuh Manager from 4.14.6 before 4.14.10 contains a path traversal vulnerability in delete_diff() that allows authenticated non-administrator API users to delete the /var/ossec/queue directory by registering an agent named '..'. Attackers with agent:create and agent:delete permissions can create and remove such an agent so delete_diff() recursively deletes the queue, destroying sockets and databases and stopping Wazuh services.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147499

### CVE-2026-147500 — HIGH (CVSS: 8.7)

- Published: 2026-12-09T20:24:12.843
- Description: Wazuh Manager from 4.2.0 before 4.14.10 contains a path traversal vulnerability in wazuh-analysisd doDiff() that allows remote unauthenticated attackers to write files outside the diff directory via crafted syslog hostnames. Attackers can send syslog messages matching check_diff rules with hostnames like ../../etc/x to create directories and overwrite last-entry files within the /var/ossec chroot.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147500

### CVE-2026-147501 — HIGH (CVSS: 8.2)

- Published: 2026-12-09T20:24:13.030
- Description: Wazuh Agent from 4.8.0 before 4.14.10 contains a path traversal vulnerability in UnmergeFiles() that allows attackers controlling the manager to write files outside the shared directory. Attackers can push a merged.mg with '..' entry names to create or truncate arbitrary root-owned files on every agent host in the group.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147501

### CVE-2026-147787 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T20:24:20.417
- Description: HTTP::Message::Signature versions from 0.1.1 before 0.2.0 for Perl decompress a downloaded signatures directory without a size limit when verify_public_keys is enabled.

HTTP::Message::Signature verifies HTTP Message Signatures (RFC 9421).

The directory is fetched from the host named in the request's Signature-Agent header. With the non-default verify_public_keys option, the response body is decoded according to its Content-Encoding and passed to the directory's signature check before the max_public_keys_json_size limit is applied.

This is an incomplete fix for CVE-2026-138259, which added the limit in version 0.1.1.

A remote client can name a server that returns a small compressed response which expands to exhaust the verifier's memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147787

### CVE-2026-147811 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T20:24:22.460
- Description: CERN File Transfer Service (FTS3) REST API (fts-rest-flask) before 3.14.5 contains an argument injection vulnerability that allows authenticated attackers to add arbitrary command-line options to the fts_url_copy transfer agent by submitting transfer jobs whose source URL, destination URL or checksum contains spaces. fts-server 3.2.26 through 3.14.5 builds the fts_url_copy command line as a single string and splits it on spaces before execution, and the REST API before 3.14.5 accepts these values without rejecting whitespace. Attackers who can submit transfer jobs can delete any file the FTS service account can remove, disclose the first two lines of any file it can read, and redirect transfer logs to an attacker-chosen directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147811

### CVE-2026-148636 — HIGH (CVSS: 7.5)

- Published: 2026-12-09T20:24:26.977
- Description: CPAN::Meta::YAML versions before 0.021 for Perl take quadratic time to load a value containing a long run of whitespace.

CPAN::Meta::YAML reads and writes a subset of YAML for CPAN Meta files.

Trailing whitespace is stripped from each scalar value with s/\s*\z//. Because \s* can match the empty string, the match is attempted at every offset, and inside a run of whitespace followed by another character each attempt scans the rest of the run before failing. The time grows with the square of the run's length.

An attacker who can supply a YAML document can exhaust CPU with a single long line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148636

### CVE-2026-148854 — HIGH (CVSS: 8.6)

- Published: 2026-12-09T20:24:28.780
- Description: OpenEMR before 8.6.0 contains a missing authorization vulnerability in the patient portal OnsiteDocument API that lets staff with only the patientportal/portal ACL access any patient's portal documents. Attackers can pass an arbitrary patientId or document id to read, create, overwrite, or delete intake forms, consents, and signatures without patient-level permissions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148854

### CVE-2026-148855 — HIGH (CVSS: 7.2)

- Published: 2026-12-09T20:24:28.967
- Description: OpenEMR before 8.6.0 contains a path traversal vulnerability in QrdaReportController::downloadQrdaIAsZip that allows authenticated users with send_to_hie permission to manipulate file paths via report_measures[] measure IDs. Attackers can POST ../ sequences to the QRDA download action to create directories, delete files in web-writable directories, and write PHI-containing XML to web-accessible locations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148855

### CVE-2026-148857 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T20:24:29.367
- Description: OpenEMR before 8.6.0 contains a missing authorization vulnerability in multi_patients_finder_ajax.php and multi_patients_finder.php that lets authenticated low-privilege users access patient data. Attackers lacking the patients/demo ACL can enumerate the full roster via by-name or by-id searches, then retrieve each patient's SSN, DOB, and phone via patient-by-id.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148857

### CVE-2026-148858 — HIGH (CVSS: 7.1)

- Published: 2026-12-09T20:24:29.593
- Description: OpenEMR before 8.6.0 contains a missing authorization vulnerability in the vitals growth-chart renderer that allows authenticated users to view restricted patient data by requesting chart.php. Front Office or clinical users lacking patients/med or the patient's squad grant can request the growth chart to read restricted patients' vitals and growth measurements.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148858
