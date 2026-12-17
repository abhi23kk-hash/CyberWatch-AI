# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-17 19:11 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-100284 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-10T19:19:51.913
- Description: Multiple OS command injection vulnerabilities in the SNMP management CGI (/cgi-bin/snmp_mgr.cgi) of Western Digital My Cloud OS 3 firmware allow a remote, unauthenticated attacker to execute arbitrary commands with root privileges through crafted HTTP requests to the uid parameter of the cgi_SNMPv3_delete_one_record and cgi_get_SNMPv3_one_record commands, the ip parameter of the cgi_set_SNMP_v2 command, and the data parameter of the cgi_SNMPv3_modify_one_record and cgi_set_SNMPv3_one_record commands. My Cloud OS 3 is no longer supported.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-100284

### CVE-2026-100285 — HIGH (CVSS: 8.6)

- Published: 2026-12-10T19:19:52.727
- Description: Multiple OS command injection vulnerabilities in the USB backup page (/web/backups/usb_backup.php) of the Western Digital My Cloud OS 3 web interface allow a remote attacker with administrator access to execute arbitrary commands with root privileges through crafted HTTP POST requests to the taskname parameter of the create, modify, del, stop_jobs, go_jobs and go_restore actions, the category, backup_type and auto_start parameters of the create and modify actions, the old_taskname parameter of the modify action, and the restore_source parameter of the go_restore action. Where a separate authentication bypass is present, an unauthenticated attacker can exploit these vulnerabilities. My Cloud OS 3 is no longer supported.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-100285

### CVE-2026-103945 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-10T19:19:53.190
- Description: A flaw was found in the TCP implementation of GNU GRUB2 (grub-core/net/tcp.c). Incoming TCP segments with sequence numbers beyond the next expected byte are stored in a per-socket priority queue with no limit on segment count or retained bytes, and without duplicate detection. A malicious or compromised server, or an attacker able to inject packets into the TCP connection, can send large numbers of out-of-order or duplicate segments while withholding the segment needed to advance reassembly. This causes unbounded growth of the bootloader heap and 'out of memory' errors. When GRUB2 fetches files over TCP, for example during HTTP network boot, the fetch and the boot fail. Confidentiality and integrity are not affected. Systems that boot only from local storage are not affected.

The fix drops segments beyond the advertised receive window, bounds queued out-of-order data to the receive window and 256 segments per socket, and makes TCP sequence comparisons wrap-aware (RFC 1982).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103945

### CVE-2026-117672 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-10T19:19:57.367
- Description: Malcolm contains an information exposure vulnerability in the dashboard export API. When an error occurs during OpenSearch Dashboard export, the endpoint returns the raw exception type and message directly to authenticated users, potentially disclosing implementation details such as operator-configured hostnames, service URLs, certificate information, or other internal configuration data. The affected functionality is accessible to users with dashboard read-access permissions. Malcolm v26.11.0 removes detailed exception information from client responses and restricts it to server-side debugging output.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-117672

### CVE-2026-126961 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-10T19:20:09.607
- Description: Devman OpenCart Google Marketing Tools Extension product_id_key Deserialization of Untrusted Data Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of Devman OpenCart Google Marketing Tools. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of the product_id_key parameter. The issue results from the lack of proper validation of user-supplied data, which can result in deserialization of untrusted data. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-31724.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126961

### CVE-2026-127238 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-10T19:20:10.243
- Description: SolarWinds Web Help Desk was found to be affected by a broken access control vulnerability that may allow an authenticated user to escalate privileges to that of an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127238

### CVE-2026-127267 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T19:20:10.853
- Description: In Progress® Kendo® UI for jQuery versions prior to 2026.4.1111, Editable installs its own unencoded errorTemplate over the Validator's template, so the CVE-2026-106151 fix does not reach components that use Editable, including Grid, ListView, Scheduler, and Form. An attacker who can influence a model field's validation message, for example through a remotely loaded schema, tenant configuration, or a title attribute that carries user-supplied text, can cause attacker-controlled markup to execute as JavaScript when validation errors are rendered. Successful exploitation may compromise the confidentiality and integrity of data available in the user's browser context. The issue was reported in version 2026.3.1015; the first affected release has not been established.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127267

### CVE-2026-127268 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T19:20:11.450
- Description: In Progress® Kendo® UI for jQuery versions prior to 2026.4.1111, the TabStrip, Menu, and PanelBar components interpolate items[].spriteCssClass into single-quoted class attributes without HTML encoding. This is the unfixed half of CVE-2026-106148, in the adjacent interpolation line to the one fixed in that release. An attacker who can control a sprite CSS class value can close the attribute and inject additional HTML, including event handlers, that executes JavaScript when the component renders. Successful exploitation can compromise the confidentiality and integrity of data accessible to the affected application. The issue was reported in version 2026.3.1015; the first affected release has not been established.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127268

### CVE-2026-127269 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T19:20:11.900
- Description: In Progress® Kendo® UI for jQuery versions prior to 2026.4.1111, the Form component's _errorTemplate interpolates the validation message and field name into rendered markup without HTML encoding. An attacker who can influence either value, for example through a remotely loaded schema, tenant configuration, or form builder, can cause attacker-controlled markup to execute as JavaScript when the form is validated. Successful exploitation may compromise the confidentiality and integrity of data available in the user's browser context. The issue was reported in version 2026.3.1015; the first affected release has not been established.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127269

### CVE-2026-129519 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-10T19:20:13.570
- Description: An authenticated attacker with access to the /extracted-files endpoint and the required role can exploit an improper NGINX regex match to redirect proxied requests to an attacker-controlled host and port. The vulnerable location configuration incorrectly treats dotted suffixes appended to /extracted-files as part of the proxied upstream hostname, enabling server-side request forgery (SSRF). Because authentication headers, cookies, and user identity headers are forwarded without being stripped, the attacker can cause sensitive credentials and user context information to be transmitted to the attacker-controlled destination. The issue stems from improper regex anchoring in the NGINX configuration and could allow credential exposure and unauthorized access to downstream services. Fixed in Malcolm v26.11.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129519

### CVE-2026-130431 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-10T19:20:15.453
- Description: Malcolm ships with TLS certificate verification disabled by default for Zeek threat-intelligence feed retrieval. When threat feeds are configured, requests to MISP, TAXII, Google Threat Intelligence, and other external feed sources are made without validating server certificates, while transmitting authentication credentials such as API keys and access tokens. An attacker able to intercept, redirect, or impersonate a feed server could obtain these credentials and manipulate threat-intelligence data by injecting, modifying, or suppressing indicators consumed by Malcolm. The issue was addressed in Malcolm v26.11.0 by exposing SSL verification as a configurable installation option and adding warnings when certificate verification is disabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130431

### CVE-2026-130825 — HIGH (CVSS: 7.7)

- Published: 2026-12-10T19:20:17.953
- Description: The Mindray TE5, TE7, and TE7 Max includes a legacy insecure update mechanism. During startup, the TE5, TE7, TE7 Max automatically checks for and downloads available updates for certain software components. This communication occurs over an unencrypted channel, with no cryptographic validation to ensure the binary originates from Mindray. If an attacker is able to control the network path, the attacker may supply malicious binary that could execute on the affected device.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130825

### CVE-2026-130826 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-10T19:20:18.497
- Description: The Mindray TE5, TE7, and TE7 Max transmits operational device data over unencrypted communications channel. An actor who gains control of the network path may be able intercept the communications and gain access to operational data regarding the TE5, TE7, and TE7 Max device, status and configuration, no patient data is communicated or exposed using this communication path.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130826

### CVE-2026-130827 — HIGH (CVSS: 7.0)

- Published: 2026-12-10T19:20:18.973
- Description: The Mindray TE5, TE7, and TE7 Max application has several management accounts which utilize hardcoded credentials as well as preconfigured server addresses for servers no longer deployed. An actor who gains physical control of the device can access the management accounts which can allow device reconfiguration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130827

### CVE-2026-131823 — HIGH (CVSS: 8.8)

- Published: 2026-12-10T19:20:21.480
- Description: AOMEI Cyber Backup Hardcoded Cryptographic Key Privilege Escalation Vulnerability. This vulnerability allows remote attackers to escalate privileges on affected installations of AOMEI Cyber Backup. Authentication is required to exploit this vulnerability.

The specific flaw exists within the handling of JWT tokens. The issue results from the use of a hardcoded cryptographic key. An attacker can leverage this vulnerability to escalate privileges to an administrator account. Was ZDI-CAN-27906.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131823

### CVE-2026-131824 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T19:20:22.007
- Description: AOMEI Cyber Backup AOMEIApiGateway Directory Traversal Information Disclosure Vulnerability. This vulnerability allows remote attackers to disclose sensitive information on affected installations of AOMEI Cyber Backup. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the AOMEIApiGateway service. The issue results from the lack of proper validation of a user-supplied path prior to using it in file operations. An attacker can leverage this vulnerability to disclose information in the context of SYSTEM. Was ZDI-CAN-28568.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131824

### CVE-2026-131825 — MEDIUM (CVSS: 4.9)

- Published: 2026-12-10T19:20:22.420
- Description: AOMEI Cyber Backup explorer Directory Traversal Information Disclosure Vulnerability. This vulnerability allows remote attackers to disclose sensitive information on affected installations of AOMEI Cyber Backup. Although authentication is required to exploit this vulnerability, the existing authentication mechanism can be bypassed.

The specific flaw exists within the explorer endpoint. The issue results from the lack of proper validation of a user-supplied path prior to using it in file operations. An attacker can leverage this vulnerability to disclose information in the context of SYSTEM. Was ZDI-CAN-28931.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131825

### CVE-2026-131826 — HIGH (CVSS: 8.6)

- Published: 2026-12-10T19:20:22.807
- Description: AOMEI Cyber Backup username SQL Injection Authentication Bypass Vulnerability. This vulnerability allows remote attackers to bypass authentication on affected installations of AOMEI Cyber Backup. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of the username parameter provided to the login endpoint. The issue results from the lack of proper validation of a user-supplied string before using it to construct SQL queries. An attacker can leverage this vulnerability to bypass authentication on the system. Was ZDI-CAN-28930.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131826

### CVE-2026-131828 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:23.227
- Description: llama.cpp GGUF File Parsing Integer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the parsing of GGUF files. The issue results from the lack of proper validation of user-supplied data, which can result in an integer overflow before allocating a buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-30203.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131828

### CVE-2026-131830 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-10T19:20:23.713
- Description: llama.cpp  GGUF File Parsing Integer Overflow Denial-of-Service Vulnerability. This vulnerability allows remote attackers to create a denial-of-service condition on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the processing of multimodal projector GGUF files. The issue results from the lack of proper validation of user-supplied data, which can result in an integer overflow before allocating a buffer. An attacker can leverage this vulnerability to create a denial-of-service condition on the system. Was ZDI-CAN-30911.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131830

### CVE-2026-131831 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-10T19:20:24.190
- Description: llama.cpp MTMD Multimodal GGUF File Parsing Out-Of-Bounds Read Denial-of-Service Vulnerability. This vulnerability allows remote attackers to cause a denial of service on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the parsing of multimodal projector GGUF files. The issue results from the lack of proper validation of user-supplied data, which can result in a read past the end of an allocated buffer. An attacker can leverage this vulnerability to create a denial-of-service condition on the system. Was ZDI-CAN-30979.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131831

### CVE-2026-131832 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:24.760
- Description: llama.cpp GGUF File Parsing GEMMA4A Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must load a malicious model file.

The specific flaw exists within the handling of GEMMA4A audio projector models. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31124.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131832

### CVE-2026-131833 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:25.227
- Description: llama.cpp GGUF File Parsing set_swa_pattern Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the parsing of GGUF files. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a fixed-length, heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31784.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131833

### CVE-2026-131834 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:25.660
- Description: llama.cpp Multimodal  GGUF File Parsing Out-Of-Bounds Write Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the processing of multimodal projector GGUF files. The issue results from the lack of proper validation of user-supplied data, which can result in a write past the end of an allocated object. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-30900.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131834

### CVE-2026-131835 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:26.107
- Description: llama.cpp GGUF File Parsing HunyuanVL Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must load a malicious model file.

The specific flaw exists within the handling of HunyuanVL vision projector models. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31127.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131835

### CVE-2026-131836 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:26.513
- Description: llama.cpp GGUF File Parsing MINICPM-V Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must load a malicious model file.

The specific flaw exists within the handling of MiniCPM-V vision projector models. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31125.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131836

### CVE-2026-131837 — HIGH (CVSS: 8.1)

- Published: 2026-12-10T19:20:27.010
- Description: llama.cpp server_context_impl destroy vocab Use-After-Free Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of HTTP requests during the server's sleep transition. The issue results from the lack of validating the existence of an object prior to performing operations on the object. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-30902.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131837

### CVE-2026-131908 — HIGH (CVSS: 8.4)

- Published: 2026-12-10T19:20:27.553
- Description: Malcolm contains a stored cross-site scripting (XSS) vulnerability in its extracted-file viewing functionality. When configured to serve extracted files directly, HTML or SVG content recovered by Zeek can be rendered in a user's browser with active content enabled. Because the extracted-file server serves these files inline and the associated Content Security Policy does not restrict script execution, attacker-controlled JavaScript embedded in uploaded or captured content can execute in the Malcolm web application's origin. Successful exploitation could allow session hijacking, unauthorized actions via authenticated user sessions, or access to sensitive application data. The issue was addressed in Malcolm v26.11.0 by forcing extracted files to download rather than render and by adding restrictive security headers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131908

### CVE-2026-131921 — HIGH (CVSS: 8.3)

- Published: 2026-12-10T19:20:28.030
- Description: In OpenStack skyline-apiserver before 9.0.1, the Prometheus query API performs its project isolation check by filtering query results on a project_id label that the caller can rewrite inside the PromQL expression. By submitting a query that relabels any series with the caller's own project_id (for example, via label_replace), any authenticated user may read every series stored in the Prometheus server configured for Skyline, including other projects' metrics and platform infrastructure metrics such as host inventory, service versions and capacity data. Only deployments where skyline-apiserver is configured with a Prometheus endpoint are affected, which Kolla-Ansible does by default when Prometheus is enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131921

### CVE-2026-132172 — HIGH (CVSS: 7.4)

- Published: 2026-12-10T19:20:28.567
- Description: In Apache Camel Kamelets, the spring-rabbitmq-source and spring-rabbitmq-sink Kamelets support TLS through the protocol option (amqp or amqps). Both build a Spring CachingConnectionFactory from the URI {{protocol}}://{{host}}:{{port}}, and for an amqps:// URI the RabbitMQ client enables TLS with a configuration that does not validate the broker certificate against any trust store and does not verify the broker host name. The Kamelets also expose no option to supply a trust store. A user who selects amqps therefore obtains an encrypted connection with no server authentication, which an attacker on the network path between the integration and the broker can man-in-the-middle to read and modify messages and to capture the broker credentials sent at connection time.




The vulnerable template has been present since the spring-rabbitmq Kamelets were introduced in 4.4.0 and affects all releases before 4.24.0, as well as the 4.22.x and 4.18.x maintenance lines.




The issue is fixed in Apache Camel Kamelets 4.24.0 only. The 4.22.x and 4.18.x maintenance lines are not fixed; on those lines, use the camel-spring-rabbitmq component directly with an explicit trust store (SSLContextParameters) instead of the spring-rabbitmq Kamelets with amqps.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132172

### CVE-2026-133559 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-10T19:20:30.913
- Description: When configured to use a remote NetBox instance, Malcolm fails to validate TLS certificates for certain NetBox API communications, causing authentication tokens to be transmitted over unverified HTTPS connections. A man-in-the-middle attacker could intercept or manipulate these connections to obtain NetBox API credentials. Additionally, the site-list functionality follows server-supplied pagination URLs while retaining the authentication token, allowing a malicious NetBox response to redirect requests and disclose credentials to an attacker-controlled host. This issue affects deployments using NETBOX_MODE=remote and was addressed in Malcolm v26.11.0 through the introduction of configurable SSL certificate verification.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133559

### CVE-2026-133567 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-10T19:20:31.423
- Description: Malcolm contains an authentication bypass vulnerability affecting multiple NGINX redirect locations. Authentication checks were added to the affected locations, but due to NGINX request-processing order, redirect directives execute before the authentication mechanisms are evaluated. As a result, requests are redirected regardless of whether valid credentials are supplied, allowing unauthenticated users to access functionality intended to be protected by authentication controls. The issue affects multiple dashboard and pivot-link locations and was addressed in Malcolm v26.11.0 by moving redirect handling to a post-authentication processing phase.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133567

### CVE-2026-133966 — HIGH (CVSS: 8.1)

- Published: 2026-12-10T19:20:33.530
- Description: The Elessi - WooCommerce AJAX WordPress Theme - RTL support theme for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.6.4.2 via the 'ns_image_upload' parameter parameter. This is due to the 'elessi_check_ico_ext' filter reclassifying any filename containing the substring '.ico' as a valid image, so files with executable extensions pass validation in the review upload handler. This makes it possible for unauthenticated attackers to execute code on the server. This is only exploitable when the theme's 'Support Upload ICO medias' option is enabled, which is off by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133966

### CVE-2026-133996 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:33.727
- Description: MLflow Statsmodels _load_model Deserialization of Untrusted Data Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the _load_model function. The issue results from the lack of proper validation of user-supplied data, which can result in deserialization of untrusted data. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-30302.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133996

### CVE-2026-133997 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T19:20:33.920
- Description: MLflow PyFunc Model loader_module Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the parsing of configuration files. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-29521.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133997
