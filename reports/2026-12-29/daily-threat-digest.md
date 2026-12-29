# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-29 21:25 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-102743 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T22:19:42.867
- Description: Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, the Fragroute-enabled tcprewrite, trules parser copies a diagnostic string into a smaller caller-provided stack buffer without checking its length. Processing an oversized untrusted rules file can corrupt stack memory and crash the program during initialization. The overflow happens before packet processing begins. Versions 4.5.5 and 4.6.0-beta2 fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102743

### CVE-2026-102745 — MEDIUM (CVSS: 4.6)

- Published: 2026-12-22T22:19:43.053
- Description: Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, when tcprewrite processes TCP traffic with the tcp_chaff Fragroute module enabled, the module fills one byte beyond the duplicated packet's heap buffer. The resulting heap corruption can crash the process. The issue requires Fragroute support and the affected module, not a specially crafted TCP capture. Versions 4.5.5 and 4.6.0-beta2 fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102745

### CVE-2026-102746 — HIGH (CVSS: 8.4)

- Published: 2026-12-22T22:19:43.187
- Description: Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, the Fragroute TCP segmentation and IP fragmentation modules accept negative sizes from a rules file and later use them as unsigned copy lengths. An attacker who can influence the rules supplied to a Fragroute-enabled build can cause heap corruption and a process crash when it processes applicable traffic. The fault results from the signed-to-unsigned conversion, not from malicious packet contents. Versions 4.5.5 and 4.6.0-beta2 fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102746

### CVE-2026-102747 — MEDIUM (CVSS: 4.6)

- Published: 2026-12-22T22:19:43.380
- Description: Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, the Fragroute-enabled tcprewrite rules parser subtracts a separator length from an empty diagnostic string when an input file yields no rules. The unsigned underflow causes an out-of-bounds write during startup, corrupting process memory. The parser reaches this state after a successful parse that produces no directives. Versions 4.5.5 and 4.6.0-beta2 fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102747

### CVE-2026-113805 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T22:19:44.340
- Description: Deserialization of untrusted data in the LabelArchive handler (AXInterface.LabelArchive.StringToObject) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to execute arbitrary code in the context of the ScanWorkX service account via a crafted length-prefixed XML request to TCP port 20001 containing a base64-encoded .NET BinaryFormatter payload in the LabelArchive element, which is deserialized with no type restriction.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113805

### CVE-2026-113806 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T22:19:44.473
- Description: Improper restriction of the destination file path in the DropLabel handler (NetworkListener.Listener.DropLabelFile) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to create or overwrite arbitrary text files at any location writable by the ScanWorkX service account via a crafted length-prefixed XML request to TCP port 20001 specifying the path in the DropLabel element and the file contents in the Contents element. The written content is text only, not byte-exact binary.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113806

### CVE-2026-113807 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-22T22:19:44.587
- Description: Improper limitation of a pathname in the GetIconFiles handler (NetworkListener.Listener.GetIconFiles) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to list the file names in any directory readable by the ScanWorkX service account, and to determine whether a given directory exists, via a crafted length-prefixed XML request to TCP port 20001 specifying the target directory in the GetIconFiles element. Only top-level file names are returned, with no subdirectories, recursion or file contents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113807

### CVE-2026-146670 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T22:19:49.590
- Description: Missing authentication in the WebAuthn/FIDO2 REST API of Evidian Web Access Manager (WAM) in both on-premise and SaaS deployments. A remote attacker could register an attacker-controlled FIDO2 authenticator on an arbitrary existing account and then successfully authenticate as that user, leading to account takeover. This vulnerability has been exploited in the wild.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146670

### CVE-2026-155827 — HIGH (CVSS: 8.6)

- Published: 2026-12-22T22:19:49.867
- Description: Dolibarr ERP/CRM 23.0.2 prior to 24.0.5 contains an authenticated remote code execution vulnerability in the dol_eval_standard() function in htdocs/core/lib/functions.lib.php, which fails to forbid function calls made through an array access. The function-detection regex captures only the string key of an expression such as ['new User' => 'exec']['new User']('command'), which is treated as an allowed new User instantiation, so the exec() call reaches eval(). Attackers with administrator privileges can place such an expression in the computed field of an extrafield to execute arbitrary operating system commands as the web server user. This issue is a bypass of the hardening added for CVE-2026-22666.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155827

### CVE-2026-157110 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T22:19:50.047
- Description: A vulnerability was identified in Ausland Consultoria & Informática GoldWay ERP 1.0.0. This affects an unknown part of the file /API/api/profissional/RecuperaSenhaUsuario. The manipulation leads to weak password recovery. Remote exploitation of the attack is possible. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157110

### CVE-2026-157111 — LOW (CVSS: 2.1)

- Published: 2026-12-22T22:19:50.317
- Description: A security flaw has been discovered in Ausland Consultoria & Informática GoldWay ERP 1.0.0. This vulnerability affects unknown code of the file /APICore/api/AutomacaoLog/GetLogFile. The manipulation of the argument valor results in path traversal. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157111

### CVE-2026-157112 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T22:19:50.570
- Description: A weakness has been identified in Engetron WBRC-III 7.1.13/7.1.14. This issue affects some unknown processing of the file /passwd_atua.htm. This manipulation causes direct request. The attack is possible to be carried out remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157112

### CVE-2026-157113 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T22:19:50.820
- Description: A security vulnerability has been detected in Itaú Unibanco Itaú Mailbox up to 1.6.1. Impacted is an unknown function of the file /keys?op=download of the component Local Web Interface. Such manipulation of the argument ID leads to path traversal. The attack may be performed from remote. The exploit has been disclosed publicly and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157113

### CVE-2026-158326 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-22T22:19:51.070
- Description: Nobs / Juiz Social Post Sharer (juiz-social-post-sharer) before 2.3.8 contains a mail-header injection vulnerability that allows unauthenticated attackers to inject arbitrary BCC recipients by submitting a colon-containing value in the 'name' parameter of the jsps-email-friend AJAX endpoint, which sanitize_text_field() fails to strip before it is placed into the wp_mail() headers array. Attackers can send requests to admin-ajax.php with a crafted name value like 'Bcc: attacker@example.com' to turn the site's mail server into an open mailer that sends attacker-controlled messages to mass BCC recipients, improving phishing and spam deliverability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158326

### CVE-2026-111325 — Unknown (CVSS: N/A)

- Published: 2026-12-22T23:18:22.753
- Description: Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111325

### CVE-2026-148138 — Unknown (CVSS: N/A)

- Published: 2026-12-22T23:18:24.040
- Description: Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148138

### CVE-2026-150776 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-22T23:18:24.113
- Description: A missing authorization vulnerability was identified in Kibana. An authenticated user with certain non-administrative feature privileges could access a specific internal product API endpoint to delete arbitrary Fleet package policies. This bypasses the intended access controls, allowing the user to force the deletion of integration policies without possessing the required Fleet management privileges. Because Fleet applies the deletion to enrolled agents, a successful attack could stop data collection for the affected integrations and remove protections such as Elastic Defend, including its tamper protection, or the Fleet Server integration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150776

### CVE-2026-151014 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-22T23:18:24.310
- Description: A vulnerability was discovered in Kibana where processing a specially crafted payload can lead to asymmetric resource consumption. An authenticated user can submit a specially crafted ES|QL query that causes excessive CPU consumption, making the product unresponsive to other requests and resulting in a denial of service. Depending on the payload, the instance may remain unresponsive indefinitely, requiring a manual restart to recover.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151014

### CVE-2026-151015 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-22T23:18:24.497
- Description: An improper input validation issue was discovered in Kibana Fleet. An attacker with privileges to manage Fleet agent policies can supply a specially crafted agent policy configuration that bypasses policy validation. When Elastic Agents apply this configuration, it could allow the attacker to read and write arbitrary files on the host running the agent.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151015

### CVE-2026-151016 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-22T23:18:24.847
- Description: An authorization bypass issue was discovered in the Workflows feature of Kibana. An authenticated user with the privilege to execute workflows in one Kibana Space could send a specially crafted request that starts an enabled workflow in another Space where they hold no privileges. The workflow runs with the user's own privileges, so it cannot access data or connectors that the user cannot already access, and the user cannot read the execution results. This could allow the user to trigger unauthorized workflow executions and create execution records in that Space.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151016

### CVE-2026-151690 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-22T23:18:25.037
- Description: A missing authorization vulnerability was discovered in Kibana. An authenticated user without Task Manager management or cluster monitoring privileges could access internal Task Manager operational telemetry and metadata through product API endpoints. Additionally, in Kibana 8.10.0 and later, the user could reset Task Manager metrics, tampering with observability data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151690

### CVE-2026-151694 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-22T23:18:25.240
- Description: An authentication bypass vulnerability exists in Elastic APM Server. Under certain conditions, an attacker who knows the ID of a valid API key, but not its secret, could authenticate to APM Server. This could allow the attacker to inject APM data with the privileges of that API key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151694

### CVE-2026-156609 — HIGH (CVSS: 8.8)

- Published: 2026-12-22T23:18:25.457
- Description: A missing authorization issue was discovered in Elastic Cloud Enterprise that could lead to privilege escalation. An attacker with a valid Elastic Cloud Enterprise API key could gain privileges beyond the key's scope, up to those of the user who created the key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156609

### CVE-2026-156665 — HIGH (CVSS: 7.4)

- Published: 2026-12-22T23:18:25.623
- Description: An improper neutralization of input vulnerability was discovered in Kibana Agent Builder. An attacker who can place specially crafted content in data that the deployment ingests could cause the AI agent to perform unauthorized actions when a user asks the agent to process that data. This could allow the attacker to read or modify data with the privileges of that user. If the Alert analysis workflow is enabled and attached to detection rules, this issue can be triggered without user interaction.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156665

### CVE-2026-156666 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-22T23:18:26.073
- Description: An issue was identified in Kibana Agent Builder where it does not place limits on the resources it allocates when handling requests. If an AI connector is configured, an authenticated attacker with viewer privileges could issue specially crafted requests to consume excessive memory, leading to an out-of-memory condition and a denial of service for all users of the Kibana instance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156666

### CVE-2026-156814 — HIGH (CVSS: 7.1)

- Published: 2026-12-22T23:18:26.283
- Description: An issue was discovered in Kibana where a product API endpoint does not consistently apply validation rules when updating Fleet package policies. An attacker with Fleet management permissions can bypass intended restrictions by supplying a specially crafted payload to this API endpoint. Consequently, the attacker could escalate privileges and obtain read and limited write access to certain internal product indices.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156814

### CVE-2026-157162 — LOW (CVSS: 2.1)

- Published: 2026-12-22T23:18:26.477
- Description: A flaw has been found in pkp pkp-lib up to 3.5.0-5. Affected is the function signOutAsUser of the file pages/login/LoginHandler.php of the component Login Handler. Executing a manipulation of the argument redirectUrl can lead to open redirect. The attack can be executed remotely. The exploit has been published and may be used. Upgrading to version 3.3.0-25, 3.4.0-13 and 3.5.0-7 is able to address this issue. This patch is called b02a51381dba9f91898eacc563b4b7bca82f0775. You should upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157162

### CVE-2026-157163 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T23:18:26.730
- Description: A vulnerability has been found in gunicorn up to 27.0.1. Affected by this vulnerability is the function DirtyStreamIterator._read_next_chunk of the file gunicorn/dirty/client.py of the component Dirty Arbiters Streaming Subsystem. The manipulation leads to information disclosure. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157163

### CVE-2026-157164 — HIGH (CVSS: 8.5)

- Published: 2026-12-22T23:18:27.043
- Description: A vulnerability was found in usmannasir cyberpanel up to 1.9.1. Affected by this issue is the function leaveSwarm of the file highAvailability/haManager.py of the component Cloud API. The manipulation of the argument commands results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157164

### CVE-2026-157165 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-22T23:18:27.310
- Description: A vulnerability was determined in CodehubX Gas Connection Booking up to 4a8339bd5dae8427cbb159424ce593f7ec3ba2b7. This affects an unknown part of the file admin_log.php. This manipulation of the argument aid causes sql injection. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157165

### CVE-2026-158232 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T23:18:27.580
- Description: Dawarich before 1.26.0 contains an insecure deserialization vulnerability that allows authenticated users to instantiate arbitrary Ruby classes by uploading import files parsed with bare Oj.load in object mode. Attackers can upload user archives or OwnTracks .rec files containing Oj ^o or ^c tagged JSON lines to achieve remote code execution through gadget chains in the background import worker.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158232

### CVE-2026-158233 — HIGH (CVSS: 8.2)

- Published: 2026-12-22T23:18:29.057
- Description: Dify before 1.17.0 contains a missing authentication vulnerability in BedrockRetrievalApi.post() that allows unauthenticated attackers to access the POST /console/api/test/retrieval endpoint without login checks. Attackers can supply a Bedrock knowledge base ID and query to retrieve knowledge base content using the server's configured AWS credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158233

### CVE-2026-158234 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T23:18:29.257
- Description: Flowise 3.1.0 through 3.1.4 contains an information disclosure vulnerability in sanitizeFlowDataForPublicEndpoint() that allows unauthenticated attackers to read secrets by requesting public chatflow data. Attackers can request GET /api/v1/public-chatflows/:id or the public chatbot configuration endpoint to retrieve MCP bearer tokens, CustomMCP configurations, and unstripped authentication headers from flowData.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158234

### CVE-2026-158235 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-22T23:18:29.480
- Description: Editable with ContentTools plugin for Grav through 1.6.3 contains a missing authorization vulnerability in onPagesInitialized() that allows unauthenticated attackers to overwrite editable page regions via POST requests with action=save. Attackers can fetch a valid ct-nonce from the editor.js route and inject unsanitized HTML and JavaScript into page markdown, executing stored XSS in every visitor's browser.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158235

### CVE-2026-158236 — HIGH (CVSS: 7.1)

- Published: 2026-12-22T23:18:29.673
- Description: Dolibarr before 24.0.5 contains a missing authorization vulnerability in htdocs/core/actions_massactions.inc.php that allows authenticated users to modify objects by supplying arbitrary IDs in the toselect[] array. Restricted users can trigger action=assignsalerepresentative or action=affectuser with confirm=yes to assign themselves to any third party or private project, gaining persistent read access to their documents and tasks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158236
