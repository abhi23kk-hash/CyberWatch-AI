# Critical Vulnerability Watch

Generated: 2026-12-01 22:57 UTC
Records included: 17

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-123626 — HIGH (CVSS: 7.0)

- Published: 2026-11-24T23:17:20.347
- Description: Akaunting 3.3.0 contains a stored cross-site scripting vulnerability in the company localisation date format. An authenticated Manager can store an arbitrary date format. When another authenticated user opens a recurring invoice, Akaunting formats dates with that value and sends the result to a raw HTML schedule description, causing attacker-controlled markup to execute in the victim's Akaunting origin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123626

### CVE-2026-132669 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-24T23:17:21.517
- Description: Improper Access Control vulnerability in Wikimedia Foundation MediaWiki - EditAccount Extension.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132669

### CVE-2026-132670 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T23:17:21.650
- Description: Improper Access Control vulnerability in Wikimedia Foundation MediaWiki. This vulnerability is associated with program files includes/Api/ApiQueryRevisionsBase.php. This issue affects MediaWiki: from 1.43.0 before 1.43.12, from 1.45.0 before 1.45.7, from 1.46.0 before 1.46.3, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132670

### CVE-2026-132694 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-24T23:17:24.687
- Description: Vulnerability in Wikimedia Foundation MediaWiki - OATHAuth Extension. This vulnerability is associated with program files src/Key/WebAuthnKey.php. This issue affects MediaWiki - OATHAuth Extension: from 1.46.0 before 1.46.3, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132694

### CVE-2026-132697 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-24T23:17:25.073
- Description: Missing Authorization vulnerability in Wikimedia Foundation MediaWiki - EmailAuth Extension. This vulnerability is associated with program files includes/EmailAuthSecondaryAuthenticationProvider.php. This issue affects MediaWiki - EmailAuth Extension: 1.43, 1.45, 1.46, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132697

### CVE-2026-132710 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T23:17:26.637
- Description: Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Wikimedia Foundation MediaWiki. This vulnerability is associated with program files includes/Rest/Handler/ParsoidHandler.php. This issue affects MediaWiki: from 1.46.0 before 1.46.3, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132710

### CVE-2026-132724 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T23:17:28.520
- Description: Vulnerability in Wikimedia Foundation MediaWiki - EasyTimeline Extension. This vulnerability is associated with program files scripts/EasyTimeline.pl. This issue affects MediaWiki - EasyTimeline Extension: 1.43, 1.45, 1.46, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132724

### CVE-2026-132726 — CRITICAL (CVSS: 9.2)

- Published: 2026-11-24T23:17:28.767
- Description: Deserialization of Untrusted Data vulnerability in Wikimedia Foundation MediaWiki - Echo Extension. This vulnerability is associated with program files includes/Model/Event.php. This issue affects MediaWiki - Echo Extension: from 1.43.0 before 1.43.12, from 1.45.0 before 1.45.7, from 1.46.0 before 1.46.3, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132726

### CVE-2026-132734 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T23:17:29.790
- Description: Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files includes/connectors/EDConnectorDb.php, includes/connectors/EDConnectorLdap.php, includes/presets/Test.php, includes/presets/docker-compose.yml. This issue affects MediaWiki - ExternalData Extension: 1.43, 1.45, 1.46, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132734

### CVE-2026-132735 — HIGH (CVSS: 7.6)

- Published: 2026-11-24T23:17:29.910
- Description: Improper Access Control vulnerability in Wikimedia Foundation MediaWiki - OATHAuth Extension. This vulnerability is associated with program files src/Auth/ReauthPrimaryAuthenticationProvider.php, src/Auth/SecondaryAuthenticationProvider.php. This issue affects MediaWiki - OATHAuth Extension: 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132735

### CVE-2026-132736 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T23:17:30.037
- Description: Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Wikimedia Foundation MediaWiki. This vulnerability is associated with program files includes/Rest/Handler.php, includes/Rest/Handler/ParsoidHandler.php, includes/Rest/Module/Module.php, includes/Rest/Validator/UnsupportedContentTypeBodyValidator.php. This issue affects MediaWiki: from 1.43.0 before 1.43.12, from 1.45.0 before 1.45.7, from 1.46.0 before 1.46.3, 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132736

### CVE-2026-133438 — HIGH (CVSS: 8.3)

- Published: 2026-11-24T23:17:31.110
- Description: Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Wikimedia Foundation MediaWiki. This vulnerability is associated with program files includes/libs/Http/MultiHttpClient.php, includes/libs/Mime/MimeAnalyzer.php. This issue affects MediaWiki: 1.47.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133438

### CVE-2026-133460 — HIGH (CVSS: 8.7)

- Published: 2026-11-24T23:17:31.360
- Description: AutoGPT is a workflow automation platform for creating, deploying, and managing continuous artificial intelligence agents. Prior to 0.11.0, public webhook endpoints woould buffer request bodies in full before verifying them. Anyone with network access to the API ccould exhaust the memory of platform API workers without an account or a valid signature. The chat-bot webhook routes were reachable only where that chat platform was configured. This issue is fixed in version 0.11.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133460

### CVE-2026-136613 — HIGH (CVSS: 7.5)

- Published: 2026-11-24T23:17:32.180
- Description: GNU Inetutils FTP Client File Retrieval Command Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of GNU Inetutils FTP Client. User interaction is required to exploit this vulnerability in that the target must interact with a malicious FTP server.

The specific flaw exists within the processing of filenames. The issue results from the lack of proper validation of a user-supplied string before using it to execute a system call. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-29119.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136613

### CVE-2026-133462 — HIGH (CVSS: 8.7)

- Published: 2026-11-25T00:17:10.413
- Description: AutoGPT is a workflow automation platform for creating, deploying, and managing continuous artificial intelligence agents. From 0.6.49 before 0.11.0, the MCPToolBlock auto-lookup allows a shared agent's author to use the MCP credentials of the user who runs it. Anyone who ran a shared agent containing an MCPToolBlock node, and had already connected the MCP server URL that the node names, had that connection used for any read, write, or delete the server exposes, with the result sent to a host chosen by the author. This issue is fixed in version 0.11.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133462

### CVE-2026-136136 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-25T00:17:10.560
- Description: A vulnerability was identified in Netis WF2409E up to 20261026. Affected by this issue is some unknown functionality of the file /cgi-bin/skk_set.cgi of the component CGI Interface. The manipulation of the argument app/password/new_pwd_confirm/passwd_set/mode_name/wl_link leads to improper authentication. The attack may be initiated remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136136

### CVE-2026-122093 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-25T01:16:48.210
- Description: Strong::Random versions through 0.96 for Perl allow every later rand output to be predicted from three earlier ones.

The generator keeps its state in a single number. Each call multiplies the state by a factor derived from it, and the returned digits encode that factor, so three consecutive outputs determine the state however the generator was seeded. Outputs are also biased: the first digit after the decimal point is never zero, so rand(256) never returns 1 to 24.

An attacker who sees three consecutive outputs can predict the tokens, passwords or key bytes that the same object later issues to other users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-122093
