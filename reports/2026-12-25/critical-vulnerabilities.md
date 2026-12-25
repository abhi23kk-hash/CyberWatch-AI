# Critical Vulnerability Watch

Generated: 2026-12-25 11:42 UTC
Records included: 53

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-137925 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-18T12:18:42.210
- Description: An Execution with Unnecessary Privileges vulnerability in custom training jobs in Google Cloud Vertex AI prior to 2026-11-09 on Google Cloud allows an authenticated attacker permitted to create custom jobs to obtain the project's Vertex AI Service Agent credentials and act with elevated service agent permissions using misconfigured Google-provided training container images.


This vulnerability was patched on 09 November 2026, and no customer action is needed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137925

### CVE-2026-138673 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-18T12:18:43.007
- Description: Missing authentication for critical function vulnerability in EticSoft Bilgi Teknolojileri Anonim Şirketi SanalPosPRO PrestaShop Payment Module allows Authentication Bypass.

This issue affects SanalPosPRO PrestaShop Payment Module: from 10.1.0 before 10.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138673

### CVE-2026-149350 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-18T12:18:47.063
- Description: Joomla Extension - digital-peak.com - Remote files stored in the web root with arbitrary extension, leading to code execution in DPMedia extension 1.0.0-1.22.0 - With the local media option enabled, files of remote filesystem adapters were copied into a public folder of the site without checking the file extension, allowing anyone with write access to the connected remote storage to place executable or active files such as PHP, HTML or SVG on the site. Fixed in 1.22.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149350

### CVE-2026-149365 — HIGH (CVSS: 7.7)

- Published: 2026-12-18T12:18:47.187
- Description: Joomla Extension - digital-peak.com - Session id exposed in temporary folder names of the Restricted filesystem plugin in DPMedia extension 1.0.0-1.22.0 - The Restricted filesystem plugin used the session id of the user as the name of the temporary media folder of unsaved items, exposing it in form markup, request URLs and file paths and allowing the takeover of that session. Fixed in 1.22.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149365

### CVE-2026-149366 — HIGH (CVSS: 8.6)

- Published: 2026-12-18T12:18:47.303
- Description: Joomla Extension - digital-peak.com - Reflected XSS and parameter injection in the Microsoft OAuth endpoint in DPMedia extension 1.0.0-1.22.0 - The public OAuth redirect endpoint of the Microsoft filesystem plugin printed a request parameter without escaping and built the redirect to the administrator from unencoded request values and the Host header. Fixed in 1.22.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149366

### CVE-2026-150112 — HIGH (CVSS: 7.8)

- Published: 2026-12-18T12:18:47.420
- Description: Rapid7 Insight Agent is vulnerable to an uncontrolled search path element vulnerability (CWE-427). To detect the installed version of the axios npm package, the Agent runs npm list -g as NT AUTHORITY\SYSTEM. It finds npm.cmd through machine-level PATH resolution and does not validate the resolved file's location, ownership, or signature before executing it. A local, low-privileged user can place a malicious npm.cmd in a user-writable directory that PATH resolves first. The Agent then executes that file as SYSTEM, which gives the user arbitrary code execution with SYSTEM privileges on the host.

The version range above refers to InsightVM assessment content versions, not Insight Agent versions. All Insight Agent versions were affected while running assessment content below 0.0.313.0. Assessment content is delivered to all Insight Agents via the Rapid7 Insight Platform independently of the Insight Agent version and is not customer-managed.

This issue was resolved in assessment content version 0.0.313.0, which was made generally available on December 16, 2026. Remediation was deployed automatically and no customer action is required.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150112

### CVE-2026-151477 — HIGH (CVSS: 8.4)

- Published: 2026-12-18T12:18:47.583
- Description: Joomla Extension - digital-peak.com - Stored XSS in media manager modals in DPMedia extension 1.0.0-1.22.0 - Dialogs of the media manager built HTML from file and folder names, user group names, titles of referencing content items and server messages without escaping. Fixed in 1.22.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151477

### CVE-2026-154209 — HIGH (CVSS: 7.6)

- Published: 2026-12-18T12:18:48.197
- Description: SiBionics GS3 CGM is vulnerable to Authentication Bypass in its Bluetooth Low Energy pairing path. The pairing handshake uses static, extractable keys, so an attacker can complete it without the official SiBionics app. An unauthenticated attacker within Bluetooth range who knows the sensor MAC address and obtains the user ID can force pairing or impersonate the sensor to read or alter glucose data and cause denial of service.


This vulnerability affects all versions up to the date of publication, the patch is unavailable but the vendor is actively working on it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154209

### CVE-2026-154210 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T12:18:48.330
- Description: SIBIONICS GS3 Android application stores a Hard-coded cryptographic key in its native library libdata-handle-lib2.so. The app embeds a static RC4 key used to encrypt and decrypt Bluetooth Low Energy glucose data. This key can later be used by a nearby attacker who intercepts BLE traffic to decrypt glucose measurements, exposing patient data. Critically, this key is the same on all devices.


This vulnerability was confirmed to affect versions up to 01.13.01.00 but may affect other versions, the vendor is actively working on the fix.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154210

### CVE-2026-154244 — HIGH (CVSS: 7.6)

- Published: 2026-12-18T12:18:48.710
- Description: Sinocare iCan i3 CGM sensor stores Hard-coded AES keys used for encrypting the Bluetooth LE communication. These keys are static across all devices. An unauthenticated attacker within BLE range who obtains the User ID (CVE-2026-154243) can decrypt it and then replay the authentication handshake against the CGM service to impersonate the application and pair with the sensor. This allows for reading real-time and historical glucose data, injecting calibration commands that alter stored readings as well as modifying device's firmware.


The vendor contact attempts were unsuccessful, the vulnerability is presumed to affect all versions up to the date of publication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154244

### CVE-2026-101931 — HIGH (CVSS: 7.3)

- Published: 2026-12-18T13:17:47.687
- Description: LibreOffice can verify the digital signatures of documents and macros, and shows who signed them. Macros signed by an author the user has chosen to trust can run without asking. The certificate shown as the signer was not checked to be the one that made the signature, so a document could be shown as signed by someone who did not sign it, and its macros could be treated as coming from a trusted author. In fixed versions the signer shown is the one whose certificate made the signature.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101931

### CVE-2026-128971 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-18T13:17:48.740
- Description: The archive-file-system microservice of TrustLynx SignBox (DMSS) (Java package ee.digitalmind.dmssarchivefilesystem, artifact dmss-archive-file-system-services, default port 8096) exposes file upload (POST /api), download (GET /api/download), delete (DELETE /api) and lookup (GET /api/find) endpoints that do not require authentication. The service is an internal component intended to be reachable only by other SignBox services; in standard deployments it runs within the customer's internal network and is not exposed to untrusted networks. The service builds file paths by concatenating the storage base directory with client-supplied directory, path and filename values without rejecting '..' segments (including backslash and double URL-encoded forms) or verifying that the resolved path remains inside the storage directory. An unauthenticated remote attacker with network access to the service can read, write and delete any file accessible to the service account. Because the application files were writable by the service account, arbitrary file write can lead to code execution with the privileges of the service. This issue affects SignBox archive-file-system versions before 26.4.0.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128971

### CVE-2026-144039 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-18T13:17:49.407
- Description: Incorrect Privilege Assignment vulnerability in Marco van Wieren WPO365 wpo365-login allows Privilege Escalation.This issue affects WPO365: from n/a through 45.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144039

### CVE-2026-149418 — HIGH (CVSS: 8.4)

- Published: 2026-12-18T13:17:50.497
- Description: In Eclipse Ankaios version 1.0.0 to 1.1.0, the Control Interface



authorizer's path pattern comparison treats a wildcard ("*") in an



allow/deny rule as matching any value, but does not apply the same



treatment when the wildcard appears in the request's own field or



update mask. This allows a workload to bypass a more specific



denyRules entry using a wildcarded request mask, granting it



unauthorized read or write access to cluster state it should have been



denied.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149418

### CVE-2026-150890 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:51.967
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CRM Perks Contact Form Entries contact-form-entries allows Stored XSS.This issue affects Contact Form Entries: from n/a before 1.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150890

### CVE-2026-150930 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:52.303
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPDeveloper EmbedPress embedpress allows Reflected XSS.This issue affects EmbedPress: from n/a through 4.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150930

### CVE-2026-150967 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:52.833
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Wp Directory Kit WP Directory Kit wpdirectorykit allows Reflected XSS.This issue affects WP Directory Kit: from n/a before 1.6.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150967

### CVE-2026-150998 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:53.470
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in AsanaPlugins Product Badge, Label, Countdown Timer for WooCommerce easy-sale-badges-for-woocommerce allows Stored XSS.This issue affects Product Badge, Label, Countdown Timer for WooCommerce: from n/a before 7.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150998

### CVE-2026-150999 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:53.657
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Syed Balkhi Universally – AI Translation &amp; Multilingual SEO: Translate Your Site into 110+ Languages universally-language-translation-multilingual-tool allows Reflected XSS.This issue affects Universally – AI Translation &amp; Multilingual SEO: Translate Your Site into 110+ Languages: from n/a before 1.0.12.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150999

### CVE-2026-152365 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:54.670
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ashok Dudhat WP Event Manager wp-event-manager allows Stored XSS.This issue affects WP Event Manager: from n/a through 3.4.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152365

### CVE-2026-152387 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:54.870
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ashok Dudhat WP Event Manager wp-event-manager allows Stored XSS.This issue affects WP Event Manager: from n/a through 3.4.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152387

### CVE-2026-155592 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-18T13:17:59.207
- Description: ZITADEL from 4.15.2 before 4.22.1 contains an authorization bypass vulnerability that allows organization administrators to take over other organizations' projects by creating a project with an existing project ID. Attackers can supply a known project ID through the Project API v2 or v2beta to modify OIDC application redirect URIs, grant roles to their users, or delete the project.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155592

### CVE-2026-155593 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:17:59.390
- Description: ZITADEL from 4.0.0 before 4.20.8 contains an unauthenticated information disclosure vulnerability in the /saml/v2/attribute endpoint that answers SAML attribute queries without checking the requester. Attackers knowing a login name and any SAML application identifier can read user profiles, enumerate administrator accounts, and obtain signed user statements across organizations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155593

### CVE-2026-155594 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-18T13:17:59.580
- Description: ZITADEL 4.2.0 before 4.20.8 does not validate that admins[].roles values supplied to the Management API V1 project-creation endpoint (POST /management/v1/projects) are project-scoped roles. An authenticated user holding the ORG_PROJECT_CREATOR or organization owner role can assign themselves IAM_OWNER or SYSTEM_OWNER, gaining control of all organizations and the instance, including deleting it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155594

### CVE-2026-155595 — HIGH (CVSS: 8.5)

- Published: 2026-12-18T13:17:59.780
- Description: ZITADEL 4.0.0 before 4.20.8 contains an authorization bypass vulnerability in the User Service v2 password_reset endpoint that returns reset codes without the user.write permission. Malicious application operators holding a victim token with the ZITADEL API audience can request the code via returnCode and set a new password for persistent account access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155595

### CVE-2026-155596 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T13:17:59.997
- Description: ZITADEL 4.0.0 before 4.20.8 contains an authorization bypass in the Management API UpdateUserGrant endpoint, which checks user.grant.write in the caller's organization but locates the target user grant by ID alone. Attackers holding user.grant.write in any organization can change or strip roles on other organizations' grants within the instance, escalate their own delegated roles, and, with IMPROVED_PERFORMANCE_USER_GRANT enabled, create grants on undelegated projects via AddUserGrant or CreateAuthorization.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155596

### CVE-2026-155597 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-18T13:18:00.193
- Description: ZITADEL from 4.15.2 before 4.20.8 contains a privilege escalation vulnerability that allows organization administrators to impersonate users in other organizations by creating service users with a chosen existing user ID. Attackers can supply a victim's userId via the Management API or User API v2, then issue personal access tokens, keys, or IdP links to gain the victim's roles, including IAM_OWNER.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155597

### CVE-2026-155598 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:00.383
- Description: Dropwizard through 5.0.2 contains an uncontrolled resource consumption vulnerability that allows unauthenticated remote attackers to exhaust memory because GzipHandlerFactory enables unbounded request inflation by default. Attackers can send small gzip-compressed request bodies with Content-Encoding: gzip that expand to gigabytes, exhausting heap and CPU to cause OutOfMemoryError and denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155598

### CVE-2026-155599 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-18T13:18:00.597
- Description: VoidAuth through 1.19.4 contains an authentication bypass vulnerability that allows attackers to skip TOTP multi-factor authentication by enrolling passkeys through password-reset endpoints. Attackers holding a victim's password-reset link can call /api/public/reset_password/passkey/start and /end to register a passkey and log in without the TOTP code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155599

### CVE-2026-155626 — HIGH (CVSS: 8.6)

- Published: 2026-12-18T13:18:01.027
- Description: GoTrue through 1.0.1 contains an account pre-hijacking vulnerability in internalExternalProviderCallback that confirms unconfirmed accounts on external provider login without clearing the existing encrypted_password. Unauthenticated attackers can register a victim's email via POST /signup with their own password, then log in with grant_type=password after the victim signs in through OAuth or SAML to obtain the victim's tokens.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155626

### CVE-2026-155627 — HIGH (CVSS: 8.6)

- Published: 2026-12-18T13:18:01.210
- Description: GoTrue through 1.0.1 contains an authorization bypass vulnerability that allows role-based admins of one audience to manage users of another audience because loadUser never checks the target's audience. Attackers can send GET, PUT or DELETE requests to /admin/users/{user_id} to read, delete, or change another audience user's password, email, or role and log in as them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155627

### CVE-2026-155648 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:02.017
- Description: large_image through 1.37.0 contains an insecure deserialization vulnerability in the girder-large-image plugin that allows authenticated users with item write access to execute code via pickle.loads. Attackers can attach a crafted pickle as a data record under the histogram cache key through POST /item/{itemId}/tiles/thumbnails, then request GET /item/{itemId}/tiles/histogram to run code in the Girder server process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155648

### CVE-2026-155649 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:02.267
- Description: pdf-reader through 2.16.0 contains a denial of service vulnerability in XRef#load_xref_stream in lib/pdf/reader/xref.rb that loops over every object ID claimed by /Size or /Index. Attackers can supply a tiny PDF whose xref stream claims a huge /Size or /Index count to hang PDF::Reader.new at full CPU.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155649

### CVE-2026-155650 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:02.497
- Description: pdf-reader through 2.16.0 contains an infinite loop vulnerability in ObjectStream#offsets that allows attackers to hang processing by declaring a huge /N count in an object stream. Attackers can supply a small crafted PDF that pins the CPU during the first object lookup, such as page_count, denying service to applications parsing untrusted PDFs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155650

### CVE-2026-155651 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:02.733
- Description: pdf-reader through 2.16.0 contains an infinite loop vulnerability in PDF::Reader::Filter::Depredict#tiff_depredict that allows attackers to hang parsing by supplying non-positive /Columns or /Colors values. Attackers can craft a small PDF whose xref stream uses /Predictor 2 with /Columns 0 or /Colors 0, hanging PDF::Reader.new and causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155651

### CVE-2026-155652 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:02.983
- Description: pdf-reader through 2.16.0 contains a memory allocation without limits vulnerability in PDF::Reader::CidWidths#parse_second_form that expands CID font /W ranges without bounds. Attackers can supply a tiny PDF declaring a huge /W first-final-width range to exhaust memory during text extraction, causing denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155652

### CVE-2026-155655 — HIGH (CVSS: 8.6)

- Published: 2026-12-18T13:18:03.673
- Description: RaspAP raspap-webgui through 3.6.0 contains an OS command injection vulnerability in saveDHCPConfig that allows authenticated administrators to execute commands via the interface POST parameter. Attackers can save a DHCP configuration for an interface name containing shell metacharacters, then disable DHCP so DnsmasqManager::remove runs injected commands as the web server user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155655

### CVE-2026-155660 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:04.970
- Description: Robusta before 0.55.0 contains a missing authentication vulnerability that allows network-adjacent attackers to invoke playbook actions via the runner's POST /api/trigger endpoint. Attackers with network access, such as a compromised pod, can supply action_name and action_params to drain nodes or restart workloads using the runner's Kubernetes service account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155660

### CVE-2026-155664 — HIGH (CVSS: 8.8)

- Published: 2026-12-18T13:18:05.897
- Description: AstronRPA through 1.1.7 contains a missing authentication vulnerability in the astronverse-scheduler service, which binds to 0.0.0.0 and exempts /terminal/ and /executor/ routes from local-only checks. Unauthenticated remote attackers reaching the scheduler port can call GET /terminal/ping to capture desktop screenshots, toggle terminal mode, and run or stop automation projects.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155664

### CVE-2026-155665 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T13:18:06.120
- Description: DeepWiki-Open through commit 327da97 contains an improper link resolution vulnerability in the repository indexer that allows unauthenticated attackers to read files outside the checkout via symlinks. Attackers can submit a repository with symlinks followed by iterate_files and read_all_documents to embed files like API key configurations into wiki and chat output.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155665

### CVE-2026-155668 — HIGH (CVSS: 8.4)

- Published: 2026-12-18T13:18:06.923
- Description: Pangolin 1.25.0-rc.0 before 1.27.2 contains an incorrect authorization vulnerability in createRedirect and updateRedirect that allows organization admins to claim hostnames belonging to other organizations or the dashboard. Attackers administering any organization can create a redirect on the shared wildcard domain, which is evaluated before resource authentication, to send victims' visitors to attacker-controlled URLs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155668

### CVE-2026-155669 — HIGH (CVSS: 7.6)

- Published: 2026-12-18T13:18:07.347
- Description: Plane before 1.5.2 contains an information exposure vulnerability in WorkspaceInvitationsViewset that allows workspace members to read raw tokens and invite links of pending invitations. Attackers can take the token of a pending Admin invitation to an unregistered address, register that address, and redeem it at WorkspaceJoinEndpoint to become workspace administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155669

### CVE-2026-155670 — HIGH (CVSS: 8.6)

- Published: 2026-12-18T13:18:07.570
- Description: Sharkey through 2025.4.8 contains an incorrect authorization vulnerability in the admin/reset-password endpoint that allows moderators to reset passwords of non-root administrator accounts. Attackers with the moderator role can reset an administrator's password, receive the plaintext password in the response, and log in to take over that administrator account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155670

### CVE-2026-155673 — HIGH (CVSS: 8.2)

- Published: 2026-12-18T13:18:08.190
- Description: pdfmake 0.3.8 through 0.3.16 contains an information disclosure vulnerability in fetchUrl() in src/URLResolver.js that resends caller-supplied headers to cross-origin redirect targets. Attackers who control or induce a redirect from a credential-bearing resource can capture Authorization or Cookie headers intended for the original origin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155673

### CVE-2026-78297 — HIGH (CVSS: 7.2)

- Published: 2026-12-18T13:18:09.640
- Description: Authorization bypass through User-Controlled key vulnerability in Secomea GateManager allows Privilege Abuse.

This issue affects GateManager: 11.8;0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-78297

### CVE-2026-110515 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-18T14:17:59.057
- Description: Authorization bypass through User-Controlled key vulnerability in Secomea GateManager allows Accessing Functionality Not Properly Constrained by ACLs and Exploiting Incorrectly Configured Access Control Security Levels.

This issue affects GateManager: 11.9.626364010;0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110515

### CVE-2026-128897 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-18T14:18:01.980
- Description: Server-Side request forgery (SSRF) vulnerability in Secomea GateManager allows Server Side Request Forgery.

This issue affects GateManager: 11.9.626463021;0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128897

### CVE-2026-128898 — HIGH (CVSS: 7.5)

- Published: 2026-12-18T14:18:02.150
- Description: Missing authentication for critical function vulnerability in Secomea GateManager allows Authentication Bypass.

This issue affects GateManager: 11.9.626463021;0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128898

### CVE-2026-128899 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-18T14:18:02.317
- Description: External control of file name or path vulnerability in Secomea GateManager allows File Manipulation.

This issue affects GateManager: 11.9.626463021;0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128899

### CVE-2026-129697 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-18T14:18:02.487
- Description: Missing authentication for critical function vulnerability in Myddleware allows unauthenticated attackers with network access to create users with role ROLE_SUPER_ADMIN, thereby take over the Myddleware instance.

This issue affects Myddleware: from 4.2.0 through 4.3.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129697

### CVE-2026-150850 — HIGH (CVSS: 8.8)

- Published: 2026-12-18T14:18:03.833
- Description: Cross-Site Request Forgery (CSRF) vulnerability in DevItems HashBar – WordPress Notification Bar hashbar-wp-notification-bar allows Cross Site Request Forgery.This issue affects HashBar – WordPress Notification Bar: from n/a before 2.0.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150850

### CVE-2026-152326 — HIGH (CVSS: 8.8)

- Published: 2026-12-18T14:18:04.823
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Syed Balkhi WPChat – Live Chat &amp; Messaging Widget for Customer Support smashballoon-wpchat-livechat-customer-support allows Cross Site Request Forgery.This issue affects WPChat – Live Chat &amp; Messaging Widget for Customer Support: from n/a before 1.4.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152326

### CVE-2026-155631 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T14:18:09.540
- Description: olsrd 0.5.6 through 0.9.8 contains an out-of-bounds write vulnerability in olsr_calculate_tc_border() that uses unchecked TC message border flags as byte indexes. Unauthenticated adjacent attackers acting as symmetric neighbours can send crafted TC messages with invalid border flags to corrupt stack memory and crash the routing daemon.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155631
