# Critical Vulnerability Watch

Generated: 2026-12-14 21:22 UTC
Records included: 48

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-100282 — HIGH (CVSS: 7.0)

- Published: 2026-12-07T22:18:55.983
- Description: A time-of-check time-of-use race condition in the installers (WDDriveUtilitiesSetup.exe and WDSecuritySetup.exe) of Western Digital WD Drive Utilities and WD Security for Windows before version 2.1.6.524 allows a local attacker with standard user privileges to execute arbitrary code with administrator privileges. When a standard user runs an affected installer, its setup engine copies itself to a folder under the user's temporary directory and starts that copy with elevated privileges through a User Account Control prompt. Code running as the same user can replace the copy while the prompt is displayed. The prompt still shows the genuine Western Digital publisher, and if an administrator approves it, the replacement runs with that administrator's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-100282

### CVE-2026-77475 — HIGH (CVSS: 7.5)

- Published: 2026-12-07T22:19:04.500
- Description: MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, several configuration endpoints in the MaxKey management API check only that the caller is an administrator and do not verify that the requested configuration belongs to the caller's tenant. Although the list endpoints filter results by the current tenant, the endpoints that get, update, or delete connectors, synchronizers, and third-party login providers by ID under /maxkey-mgt-api/config/connectors, /maxkey-mgt-api/config/synchronizers, and /maxkey-mgt-api/config/socialsprovider, together with the synchronizer mapping-list, mapping-delete, and synchr endpoints, operate on any record whose ID is supplied. An administrator of one tenant who knows or obtains another tenant's configuration ID can read that tenant's connector and synchronizer credentials and third-party login clientSecret values, change the configuration, for example to point a synchronizer at an attacker-controlled address or account, delete it, or trigger its synchronization. Some built-in configurations use default IDs that are easy to predict, while newly created configurations use long numeric IDs that an attacker must obtain from page requests, logs, export files, or error messages. This issue is fixed in version 4.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-77475

### CVE-2026-77476 — HIGH (CVSS: 8.4)

- Published: 2026-12-07T22:19:04.670
- Description: MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the CAS service tickets that MaxKey issues are not bound to the application service URL for which they were issued. MaxKey checks whether a user is authorized for the target CAS application when it issues a service ticket, but the CAS 1.0, CAS 2.0, and CAS 3.0 ticket validation endpoints only check that the ticket exists and has not been used, without comparing the service in the validation request with the service for which the ticket was issued. An authenticated user who is authorized for one CAS application can obtain a service ticket for that application and submit it in the validation flow of a different CAS application that the user is not authorized to access, which returns authentication success and logs the user in to the unauthorized application under the user's own identity. This bypasses the per-application access control that downstream applications rely on MaxKey to enforce, without requiring another user's password or administrator privileges. This issue is fixed in version 4.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-77476

### CVE-2026-96781 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-07T22:19:05.317
- Description: MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the OpenAPI password change endpoint POST /maxkey-open/api/idm/Users/changePassword only verifies that the caller presents valid OpenAPI credentials and does not check whether those credentials are authorized to manage the target user. The endpoint accepts username and password parameters, looks up the user by username, and changes that user's password without restricting the change to accounts belonging to the calling application, the current tenant, or another allowed scope. An attacker holding valid OpenAPI credentials, such as the OAuth client credentials included in the official initialization data, can set an attacker-chosen password for any known username, including the built-in admin account, and then log in to the MaxKey management console and authentication service as that user. Takeover of an administrator account allows management of users, applications, and authentication configuration and can affect downstream systems integrated with MaxKey. This issue is fixed in version 4.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96781

### CVE-2026-96782 — HIGH (CVSS: 8.4)

- Published: 2026-12-07T22:19:05.473
- Description: MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the user management endpoints of the MaxKey management API check only that the caller is an administrator and do not verify that the target user belongs to the caller's tenant. While the user list endpoint filters by the current tenant, GET /maxkey-mgt-api/users/getByUsername/{username} returns another tenant user's ID, tenant ownership, account status, and authentication method, and PUT /maxkey-mgt-api/users/updateAuthnType and GET /maxkey-mgt-api/users/updateStatus accept that user ID without a tenant ownership check. An administrator of one tenant who knows a username in another tenant can therefore read that user's account security state, change the user's login authentication method to force an unexpected second-factor flow, and set the account to inactive so that the user can no longer log in. The issue does not allow direct impersonation of the victim user. This issue is fixed in version 4.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96782

### CVE-2026-96783 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-07T22:19:05.657
- Description: MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. In 4.1.12 and earlier, the official MaxKey images ship a fixed loginjwkkeystore.jwks key store that contains the full default maxkey_rsa RSA private key rather than only the public key, and the key is not regenerated during deployment. The /sign/login/jwt endpoint verifies externally supplied JWTs with this built-in key, so an unauthenticated attacker who extracts the private key from the image can sign a JWT offline with the sub claim set to any existing and enabled username, such as admin, and obtain that user's session, ticket, and privileges. The same private key also signs some default application credentials, and the public JWKS published for the default application matches it. An attacker who impersonates an administrator can read and modify protected users, applications, and authentication configuration and can affect downstream systems integrated with MaxKey. No fixed version is available as of this review.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96783

### CVE-2026-96784 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-07T22:19:05.820
- Description: MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the passkey registration interface, which is enabled by default, does not verify that the requester is logged in or is the owner of the target account. The registration start request accepts userId, username, and displayName from the request and generates a registration challenge from those values, and the registration finish request again accepts userId from the request and saves the submitted passkey under that user without binding the challenge to a logged-in session. An unauthenticated attacker who knows a target user ID can register an attacker-controlled passkey to that account and then log in with the passkey as the target user. Because the administrator account has user ID 1 in the official default initialization data, a deployment that keeps the default data and has not reached the passkey count limit allows pre-authentication takeover of the administrator account, which grants control over MaxKey users, applications, and authentication configuration and can affect integrated downstream systems. This issue is fixed in version 4.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96784

### CVE-2026-144465 — HIGH (CVSS: 8.7)

- Published: 2026-12-08T01:17:32.930
- Description: Payload 3.0.0 before 3.89.0 and 4.0.0-canary.0 before 4.0.0-canary.29 contains a missing authorization vulnerability in the internal payload-jobs collection built by getDefaultJobsCollection() in packages/payload/src/queues/config/collection.ts, which defined no access rules and so inherited Payload's default access, letting any logged-in user create, read, update and delete job documents through the REST and GraphQL APIs. Authenticated users of an application that uses Payload Jobs can read and tamper with queued jobs and their input, for example by setting the userID and userCollection inputs of @payloadcms/plugin-import-export import or export jobs to another user such as an administrator, so that the job writes to or exports collections the attacker cannot access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144465

### CVE-2026-146728 — HIGH (CVSS: 8.6)

- Published: 2026-12-08T01:17:34.220
- Description: A security flaw has been discovered in D-Link DCS-931L 1.12.02/1.12.03. This impacts the function setSystemNetwork of the component alphapd. Performing a manipulation of the argument BonjourName results in os command injection. Remote exploitation of the attack is possible. The exploit has been released to the public and may be used for attacks. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146728

### CVE-2026-146836 — HIGH (CVSS: 8.5)

- Published: 2026-12-08T01:17:35.270
- Description: GitKraken Desktop before 12.7.1 contains a code execution vulnerability that allows attackers to run commands by setting core.fsmonitor in a repository's .git/config. Attackers can deliver a crafted repository via zip archive or USB drive that executes their command with user privileges when opened.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146836

### CVE-2026-109792 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:35.543
- Description: SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted request that triggers an arithmetic error, causing the affected work process to terminate unexpectedly. Repeated exploitation could deny service to the application server, resulting in a high impact on availability. There is no impact on confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109792

### CVE-2026-120161 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-08T02:18:36.890
- Description: A memory corruption vulnerability in the Extended Passport Protocol (EPP) processing library also exists in SAP Web Dispatcher. With a specific undocumented configuration, under specific conditions, an unauthenticated attacker could exploit a crafted network request containing a malformed EPP header, potentially resulting in undefined behavior and abnormal program termination. Successful exploitation may have a high impact on the confidentiality, integrity, and availability of the application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120161

### CVE-2026-120162 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:37.070
- Description: SAP Gateway does not properly initialize memory before including it in certain responses. An unauthenticated attacker could send a specially crafted request to receive a response containing sensitive memory contents. This results in a high impact on confidentiality. There is no impact on integrity and availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120162

### CVE-2026-120166 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-08T02:18:37.567
- Description: The SAP Cloud SDK for JavaScript OpenAPI Generator contains a code injection vulnerability when processing specially crafted OpenAPI specifications. The operation.pathPattern value is interpolated directly into a generated JavaScript string without escaping, allowing arbitrary JavaScript injection. This vulnerability can lead to OS command execution, access to environment variables and credentials, and modification of accessible files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120166

### CVE-2026-120171 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-08T02:18:38.223
- Description: A configuration issue in affected SAP Commerce Cloud deployments resulted in unintended external access to a component within the environment. An unauthenticated attacker could use this access to perform unauthorized operations, including modifications to content, potentially resulting in a high impact on the Confidentiality, Integrity, and Availability of the application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120171

### CVE-2026-120172 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-08T02:18:38.383
- Description: SAP HANA allows an unauthenticated attacker with access to the SQL port(s) to leverage logical errors in memory management to cause a memory corruption. An unauthenticated attacker could exploit a crafted network request, resulting in an indexserver crash and could disclose up to 256 bytes from the network receive buffer causing high impact on confidentiality and availability. Integrity is not impacted.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120172

### CVE-2026-120174 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:38.713
- Description: The SAP Extended Passport library did not properly validate certain incoming requests. An unauthenticated attacker could send specially crafted requests to crash the affected process. Repeated exploitation could sustain a denial-of-service condition, resulting in a high impact on availability. There was no impact on confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120174

### CVE-2026-120179 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:39.350
- Description: SAP NetWeaver (Message Server) does not perform authentication checks for certain functionality. An unauthenticated attacker could invoke the affected functionality to retrieve sensitive information. This results in a high impact on confidentiality. There is no impact on integrity and availability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120179

### CVE-2026-135833 — HIGH (CVSS: 7.4)

- Published: 2026-12-08T02:18:40.170
- Description: SAP NetWeaver Application Server ABAP (CCMS Monitoring) does not perform sufficient authorization checks in certain monitoring functions, allowing a low-privileged user to send specially crafted requests that could invoke restricted functionality. Successful exploitation could result in a low impact on the confidentiality, integrity, and availability of the application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135833

### CVE-2026-146462 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-08T02:18:42.050
- Description: The Electronic Bulletin Board System developed by Excellent Infotek has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146462

### CVE-2026-146729 — HIGH (CVSS: 8.6)

- Published: 2026-12-08T02:18:42.660
- Description: A weakness has been identified in D-Link DCS931L and DCS932L 1.12.03/1.12.02. Affected is the function setSystemWireless of the component Wireless Configuration. Executing a manipulation of the argument APKey1 can lead to os command injection. The attack can be executed remotely. The exploit has been made available to the public and could be used for attacks. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146729

### CVE-2026-146730 — HIGH (CVSS: 8.6)

- Published: 2026-12-08T02:18:43.113
- Description: A security vulnerability has been detected in D-Link DCS-931L 1.12.03. Affected by this vulnerability is the function WEPKeyLen of the component alphapd. The manipulation of the argument TxKey leads to stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146730

### CVE-2026-146731 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-08T02:18:51.130
- Description: A vulnerability was detected in D-Link DCS-931L 1.12.03. Affected by this issue is the function setSystemWizard of the file alphapd of the component Web interface. The manipulation of the argument BonjourName results in os command injection. The attack may be performed from remote. The exploit is now public and may be used. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146731

### CVE-2026-146732 — HIGH (CVSS: 8.6)

- Published: 2026-12-08T02:18:51.697
- Description: A flaw has been found in D-Link DCS-931L up to 1.13.0. This affects the function setSystemCIFS of the file alphapd of the component CIFS Handler. This manipulation of the argument CifsServerFolder causes command injection. It is possible to initiate the attack remotely. The exploit has been published and may be used. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146732

### CVE-2026-146839 — HIGH (CVSS: 7.0)

- Published: 2026-12-08T02:18:51.980
- Description: coturn before 4.19.0 contains a use-after-free in the admin telnet CLI. run_cli_input() in src/apps/relay/turn_admin_server.c runs inside libtelnet's _process() loop as the TELNET_EV_DATA event handler, and on the fifth failed password attempt (and on the quit, bye, exit, q and drain commands) it called close_cli_session(), which frees the telnet_t parser that _process() is still using. If the command is followed by a telnet IAC byte in the same read, the command is dispatched mid-buffer and _process() then writes to the freed parser (telnet->state = TELNET_STATE_IAC in src/apps/relay/libtelnet.c) and keeps reading from it. A client that can connect to the CLI port (127.0.0.1:5766 by default) can trigger this without authenticating when the CLI is enabled, crashing turnserver or corrupting heap memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146839

### CVE-2026-66769 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:52.200
- Description: SAP CommonCryptoLib does not properly validate specially crafted input during the handling of certain cryptographic handshake requests. An unauthenticated attacker could send such input to trigger an out-of-bounds write, causing the affected application to crash and restart. By repeating the request, the attacker could render the application completely unavailable, resulting in a high impact on availability. There is no impact on confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-66769

### CVE-2026-89109 — HIGH (CVSS: 8.1)

- Published: 2026-12-08T02:18:52.370
- Description: SAP NetWeaver Application Server ABAP and ABAP Platform do not perform sufficient authorization checks within certain internal components. An attacker with low privileges and specific remote-enabled authorizations could invoke an insufficiently protected function to inject attacker-controlled content into cached responses served to other users. Successful exploitation could affect content delivered across the system, resulting in a high impact on integrity and availability. There is no impact on confidentiality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-89109

### CVE-2026-89123 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:52.547
- Description: SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted request that triggers an arithmetic error, causing the affected work process to terminate unexpectedly. Repeated exploitation could deny service to the application server, resulting in a high impact on availability. There is no impact on confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-89123

### CVE-2026-89132 — HIGH (CVSS: 7.5)

- Published: 2026-12-08T02:18:52.717
- Description: SAP SNC does not sufficiently validate incoming requests. An unauthenticated attacker could send a specially crafted request to the affected component, triggering an error condition that causes the component to crash and become unavailable. Successful exploitation results in a high impact on availability. There is no impact on confidentiality and integrity.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-89132

### CVE-2026-142372 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-08T03:17:58.710
- Description: Authentication Bypass by Primary Weakness vulnerability in team-alembic ash_authentication allows an attacker who controls an identity provider account to be signed in as another local user.

AshAuthentication.Strategy.OAuth2.UserResolver.resolve/3 decides which account an OAuth2 or OIDC sign-in belongs to before the register action's upsert runs. When one of its lookups returns no record, it lets the upsert proceed, and the upsert matches an existing account by the action's upsert_identity (usually the email) without the resolver's email_verified and on_untrusted_email_match checks. This happens for a known sub whose identity points at a user that can no longer be read, for example after a soft delete. It also happens for every lookup when the user resource's primary read requires pagination, because read_one/3 takes the page that Ash.read/2 returns to mean no match. An unverified email is enough, and the attacker receives a session token for the matched account.

This issue affects ash_authentication: from 4.14.0 before 4.15.3 and from 5.0.0-rc.10 before 5.0.0-rc.20.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142372

### CVE-2026-146733 — HIGH (CVSS: 8.5)

- Published: 2026-12-08T03:17:59.413
- Description: A vulnerability has been found in D-Link DCS-931L up to 1.13.0. This vulnerability affects the function setSystemUserModify of the component alphapd. Such manipulation of the argument AdminID leads to os command injection. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146733

### CVE-2026-145737 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-08T04:17:44.727
- Description: In Solace Event Brokers before 10.26.11.15216, a stack-based buffer overflow in the SMF XA transaction control request parser in the message engine allows remote attackers to execute arbitrary code within the message engine or cause a denial of service (broker shutdown) because of mishandling of a signed length value. This affects Solace Event Broker (software broker, appliance, and Solace Cloud) before 10.8.1.638, 10.25.0.435, 10.26.0.9280, and 10.26.11.15216.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145737

### CVE-2026-129558 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-08T05:18:46.263
- Description: Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129558

### CVE-2026-129559 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-08T05:18:46.740
- Description: Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129559

### CVE-2026-129560 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-08T05:18:47.030
- Description: External Control of File Name or Path Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129560

### CVE-2026-129561 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-08T05:18:47.260
- Description: SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129561

### CVE-2026-129562 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-08T05:18:47.507
- Description: Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129562

### CVE-2026-129563 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-08T05:18:47.727
- Description: Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 11-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129563

### CVE-2026-129564 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-08T05:18:47.950
- Description: Missing Authentication Vulnerability in JP1/IT Desktop Management 2.


This issue affects JP1/IT Desktop Management 2 - Manager: from 12-10 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-10 before 13-50-07.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129564

### CVE-2026-129566 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-08T05:18:48.170
- Description: SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129566

### CVE-2026-129567 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-08T05:18:48.663
- Description: SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129567

### CVE-2026-129568 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-08T05:18:48.950
- Description: Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129568

### CVE-2026-129569 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-08T05:18:49.190
- Description: Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129569

### CVE-2026-129570 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-08T05:18:49.410
- Description: Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129570

### CVE-2026-129571 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-08T05:18:49.630
- Description: Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129571

### CVE-2026-129593 — HIGH (CVSS: 8.1)

- Published: 2026-12-08T05:18:49.847
- Description: Race Condition Vulnerability in JP1/IT Desktop Management 2.


This issue affects JP1/IT Desktop Management 2 - Manager: from 12-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-00 before 13-50-07.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129593

### CVE-2026-129595 — HIGH (CVSS: 8.1)

- Published: 2026-12-08T05:18:50.080
- Description: Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.


This issue affects JP1/IT Desktop Management 2 - Manager: from 12-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-00 before 13-50-07.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129595

### CVE-2026-106636 — HIGH (CVSS: 8.1)

- Published: 2026-12-08T06:17:39.887
- Description: Heap-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Developer's Suite Version 10: from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10(64): from 10-00 before 10-12-01; HiRDB/Run Time Version 10(64): from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10: from 10-00 before 10-12-01; HiRDB/Run Time Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Server Version 9(32): from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9(32): from 09-00 through 09-66-/V; HiRDB Developer's Suite Version 9: from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9(64): from 09-00 through 09-66-22; HiRDB/Run Time Version 9(64): from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9: from 09-00 through 09-66-22; HiRDB/Run Time Version 9: from 09-00 through 09-66-22.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-106636
