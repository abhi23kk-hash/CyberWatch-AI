# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-28 23:54 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-102679 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-22T00:20:12.897
- Description: Kite is a Kubernetes dashboard. In versions from 0.6.9 through 0.14.0, Kite checks access to the pod or service named in a Kubernetes proxy request before normalizing the upstream path. An authenticated user with read permission on a pod or service can escape the authorized proxy path and read other Kubernetes API resources accessible to Kite's service account. Version 0.14.1 fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102679

### CVE-2026-156581 — HIGH (CVSS: 8.6)

- Published: 2026-12-22T00:20:13.233
- Description: A vulnerability was detected in TOTOLINK A3700R 9.1.2u.6322_20220609. This issue affects the function main of the file infostat.cgi. Performing a manipulation results in stack-based buffer overflow. The attack may be initiated remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156581

### CVE-2026-156583 — HIGH (CVSS: 8.5)

- Published: 2026-12-22T00:20:13.480
- Description: A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is the function setStaticDhcpRules of the file /www/cgi-bin/cstecgi.cgi. Executing a manipulation of the argument mac can lead to os command injection. The attack may be launched remotely. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156583

### CVE-2026-156584 — HIGH (CVSS: 8.6)

- Published: 2026-12-22T00:20:13.757
- Description: A vulnerability has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. The affected element is the function mac_del_split of the file /www/cgi-bin/cstecgi.cgi. The manipulation leads to out-of-bounds write. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156584

### CVE-2026-156585 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T00:20:14.167
- Description: A vulnerability was found in TOTOLINK A3700R 9.1.2u.6322_20220609. The impacted element is the function getCrpcConfig of the file /www/cgi-bin/cstecgi.cgi. The manipulation results in missing authentication. The attack can be executed remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156585

### CVE-2026-138610 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T01:18:07.603
- Description: An arbitrary file read vulnerability in the resource-serving servlets of openEQUELLA before 2026.2.0 allows unauthenticated remote attackers to read any file accessible to the openEQUELLA service account, including database credentials and filestore contents. The attack uses a request path containing an absolute URL, such as a file: URL, sent to the /p/r/ resource endpoint or the /icons/ endpoint.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138610

### CVE-2026-138611 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-22T01:18:07.743
- Description: A missing authorization vulnerability in the file and thumbnail serving endpoints of openEQUELLA before 2026.2.0 allows anyone who knows a staging area's identifier, including unauthenticated users, to retrieve files from another user's staging area. An authenticated user can upload an HTML file to their own staging area and get another user to open its URL, so that script runs in that user's browser in the context of the openEQUELLA site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138611

### CVE-2026-156586 — HIGH (CVSS: 8.6)

- Published: 2026-12-22T01:18:07.983
- Description: A vulnerability was determined in TOTOLINK A3700R 9.1.2u.6322_20220609. This affects the function setWiFiScheduleCfg of the file /www/cgi-bin/cstecgi.cgi. This manipulation causes stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156586

### CVE-2026-156587 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T01:18:08.230
- Description: A vulnerability was identified in TRENDnet TV-IP121W 1.1.1 Build 36. This impacts an unknown function. Such manipulation leads to hard-coded credentials. The attack may be performed from remote. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156587

### CVE-2026-156588 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T01:18:08.493
- Description: A security flaw has been discovered in TRENDnet TEW-751DR 1.03B03. Affected is the function genacgi_main of the file /htdocs/cgibin of the component UPnP Event Handler. Performing a manipulation of the argument service results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156588

### CVE-2026-156589 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T01:18:08.760
- Description: A weakness has been identified in TRENDnet TV-IP751WIC 1.03.03. Affected by this vulnerability is the function landap_authentication of the file /bin/lanconfig. Executing a manipulation can lead to stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156589

### CVE-2026-157019 — LOW (CVSS: 2.1)

- Published: 2026-12-22T01:18:09.163
- Description: On the pages of a comment and of a bundle, Vulnerability-Lookup links the vulnerability identifiers (CVE, GHSA, PYSEC) of the description in the browser. The function linkifySecurityIdentifiers() rewrote the already sanitized HTML as a string, attribute values included. An identifier placed in an attribute, such as the alt text of an image, made the inserted link close that attribute, and the rest of its value was then parsed as markup.

An authenticated user allowed to submit comments or bundles can store a description that runs JavaScript in the browser of the users who open the page, including moderators who review an unpublished comment. Exploitation requires a victim whose browser does not escape "<" and ">" when it serializes attribute values; browsers that escape them, such as Chromium 156, are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157019

### CVE-2026-157021 — LOW (CVSS: 2.3)

- Published: 2026-12-22T01:18:09.443
- Description: Vulnerability-Lookup renders the description of JVNDB records as HTML without sanitizing it. The JVNDB feeder stores the description decoded from the RSS feed, and the jvndb_view template macro outputs it with the Jinja "safe" filter, so markup contained in a description becomes part of the page.

An attacker able to place markup in the description of a JVNDB record can run JavaScript in the browser of the users who view that record, with the rights of their session on the instance. A legitimate advisory that quotes an XSS payload can have the same effect. Instances that do not import JVNDB are not exposed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157021

### CVE-2026-152589 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-22T02:19:13.050
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Jegstudio Gutenverse gutenverse allows Code Injection.This issue affects Gutenverse: from n/a before 4.2.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152589

### CVE-2026-156590 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T02:19:13.243
- Description: A security vulnerability has been detected in D-Link DIR-868L 2.03B01/2.05B02. Affected by this issue is some unknown functionality of the file IPV4.DSLITE.php of the component DS-Lite DHCPv6 AFTR Configuration Scripts. The manipulation leads to os command injection. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156590

### CVE-2026-156591 — HIGH (CVSS: 8.6)

- Published: 2026-12-22T02:19:13.507
- Description: A vulnerability was detected in D-Link DCS-1100 and DCS-1130L 1.08.8707. This affects the function doIt of the file /var/www/infMain.sh of the component Web Interface. The manipulation of the argument QUERY_STRING results in os command injection. The attack can be launched remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156591

### CVE-2026-156593 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T02:19:13.790
- Description: A flaw has been found in sgl-project SGLang up to 1.0.1. This vulnerability affects the function decode_reasoning_state of the file python/sglang/srt/entrypoints/openai/responses_adapters.py of the component OpenAI Responses API. This manipulation of the argument encrypted_content causes highly compressed data. The attack may be initiated remotely. The exploit has been published and may be used. The pull request to fix this issue awaits acceptance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156593

### CVE-2026-156594 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T02:19:14.053
- Description: A vulnerability has been found in sgl-project SGLang up to 1.0.0. This issue affects the function build_cosmos3_action_sampling_params of the file python/sglang/multimodal_gen/runtime/entrypoints/action/cosmos3.py. Such manipulation leads to allocation of resources. The attack may be launched remotely. The exploit has been disclosed to the public and may be used. The pull request to fix this issue awaits acceptance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156594

### CVE-2026-156595 — LOW (CVSS: 2.0)

- Published: 2026-12-22T03:18:00.473
- Description: A vulnerability was found in elunez eladmin. Impacted is the function updateMenu of the file eladmin/eladmin-system/src/main/java/vip/eladmin/modules/system/rest/MenuController.java of the component Menu Management REST API. Performing a manipulation of the argument permission results in improper privilege management. Remote exploitation of the attack is possible. The exploit has been made public and could be used. Upgrading to version 3.0 is recommended to address this issue. The patch is named e682e7318b5ea9703d16a75ede727a5c55b3dd17. You should upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156595

### CVE-2026-156596 — LOW (CVSS: 1.9)

- Published: 2026-12-22T03:18:00.750
- Description: A vulnerability was determined in Axiomatic Systems Bento4 up to 1.6.0-641. The affected element is the function AP4_BitReader::ReadCache of the file Source/C++/Core/Ap4Utils.cpp of the component HEVC Parser. Executing a manipulation can lead to out-of-bounds read. It is possible to launch the attack on the local host. The exploit has been publicly disclosed and may be utilized. This patch is called 1dc8093ef78e1f997b87661661ff9b99d5e6bc45. It is advisable to implement a patch to correct this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156596

### CVE-2026-156597 — LOW (CVSS: 1.9)

- Published: 2026-12-22T03:18:01.070
- Description: A vulnerability was identified in Axiomatic Systems Bento4 up to 1.6.0-641. The impacted element is the function AP4_Ac3Header::AP4_Ac3Header of the file Source/C++/Codecs/Ap4Ac3Parser.cpp of the component AC-3 Parser. The manipulation leads to out-of-bounds read. Local access is required to approach this attack. The exploit is publicly available and might be used. The identifier of the patch is af249d7d95fd6947fbb5ebd5a9d54ae1dcf0a7f6. Applying a patch is the recommended action to fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156597

### CVE-2026-156598 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T03:18:01.327
- Description: A security flaw has been discovered in Elias-Black Landing-CMS up to f036d8bfa3795e797ca4201f8ef7178fe9084568. This affects an unknown function of the component Bundled Responsive File Manager. The manipulation results in missing authentication. The attack may be performed from remote. The exploit has been released to the public and may be used for attacks. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156598

### CVE-2026-156967 — HIGH (CVSS: 7.1)

- Published: 2026-12-22T03:18:01.587
- Description: Open Zaak 1.11.0 before 1.32.0 contains an incorrect authorization vulnerability in ExpandAuthRequired that lets authenticated API clients bypass zaaktype and confidentiality restrictions via the expand parameter. Attackers can request expanded relations like deelzaken.rollen on list, detail or _zoek endpoints to read restricted zaken, documenten, besluiten and citizens' BSN numbers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156967

### CVE-2026-157026 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T03:18:01.790
- Description: ReportLab before 5.1.0 contains a sandbox bypass vulnerability in rl_safe_eval that allows attackers to access restricted attributes by calling str.format_map or format on the str type. Attackers controlling expressions evaluated by rl_safe_eval, rl_safe_exec, or colors.toColor can craft format string replacement fields to read __globals__, modules, and environment variables.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157026

### CVE-2026-157027 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T03:18:01.967
- Description: ViniPlay before 0.12.0 contains an OS command injection vulnerability in the GET /api/vod/duration route that allows authenticated non-admin users to execute commands by injecting shell syntax into the url parameter. Attackers can supply $(...) or backtick command substitution that is interpolated into an ffprobe command run via child_process.exec() to execute OS commands as the ViniPlay server process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157027

### CVE-2026-157028 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-22T03:18:02.150
- Description: Docspell 0.36.0 before 0.44.0 contains a server-side request forgery vulnerability in OAddons.registerAddon that downloads user-supplied addon URLs before checking the allowed-urls and denied-urls lists. Authenticated users can submit crafted addon URLs to POST /api/v1/sec/addon/archive to make the server send blind GET requests to internal hosts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157028

### CVE-2026-157029 — HIGH (CVSS: 7.1)

- Published: 2026-12-22T03:18:02.340
- Description: Part-DB before 2.22.2 contains an incorrect authorization vulnerability in UserSettingsController that lets READ_ONLY API token holders access 2FA and user settings actions. Attackers with a victim's READ_ONLY token can read backup codes, disable Google Authenticator, and enroll their own TOTP secret to take over 2FA.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157029

### CVE-2026-157030 — HIGH (CVSS: 7.2)

- Published: 2026-12-22T03:18:02.533
- Description: OrchardCore through 3.0.1 contains a path traversal vulnerability in ManageMediaFolderAuthorizationHandler that allows users with ManageOwnMedia to escape their own media folder by using unresolved dot segments. Attackers can send DeleteMedia, DeleteFolder, or Upload requests with paths traversing out of their _Users folder to delete other users' media, upload into the media root, or delete it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157030

### CVE-2026-157031 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T03:18:02.717
- Description: Redis-commander 0.7.0 before 1.0.2 contains a missing authentication vulnerability in createApp() that disables authentication when only SSO JWT sign-in is configured without static HTTP Basic credentials. Unauthenticated attackers can call API v3 and legacy routes directly or obtain session tokens via /api/v3/auth/sso or empty-credential signin to read, modify, delete keys and run Redis commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157031

### CVE-2026-157032 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T03:18:02.900
- Description: OpenSign before 3.3.1 contains an improper restriction of excessive authentication attempts vulnerability in the AuthLoginAsMail cloud function that allows unauthenticated attackers to obtain session tokens. Attackers who know a victim's email can request an OTP via SendOTPMailV1 and brute-force the 4-digit code to take over any account, including administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157032

### CVE-2026-157033 — HIGH (CVSS: 8.8)

- Published: 2026-12-22T03:18:03.103
- Description: OpenSign before 3.3.0 contains a missing authentication vulnerability in the addadmin cloud function that allows unauthenticated attackers to obtain session tokens and create administrator accounts. Attackers can supply an existing user's email to receive a master-key loginAs session token for accounts lacking a contracts_Users profile, or create new contracts_Admin users and organizations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157033

### CVE-2026-157034 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T03:18:03.313
- Description: MailEnable Standard, Professional, Enterprise and Enterprise Premium before 10.63 contain a path traversal vulnerability in the Mondo WebMail interface allowing arbitrary file writes. Authenticated mailbox users can write files outside the intended directory on the server, which can lead to remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157034

### CVE-2026-157035 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-22T03:18:03.523
- Description: The Zone Wallet App developed by ZONE Wallet has an Active Debug Code vulnerability. Local attackers with access to the device can enable a debug feature left in production builds to read sensitive credential information from communication logs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157035

### CVE-2026-157036 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T03:18:03.710
- Description: The Zone Wallet App developed by ZONE Wallet has an Allocation of Resources Without Limits or Throttling vulnerability. Unauthenticated remote attackers can send a large number of requests to a service endpoint that has no request limits, causing delayed responses or resource exhaustion.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157036

### CVE-2026-157037 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T03:18:03.877
- Description: The Zone Wallet App developed by ZONE Wallet has a Missing Authorization vulnerability. Unauthenticated remote attackers can forge identity credentials and invoke functions not intended for them to change account binding information and take over accounts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157037
