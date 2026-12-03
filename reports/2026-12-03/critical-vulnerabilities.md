# Critical Vulnerability Watch

Generated: 2026-12-03 04:05 UTC
Records included: 32

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-123689 — HIGH (CVSS: 8.6)

- Published: 2026-11-26T04:17:09.570
- Description: A SQL injection vulnerability exists in the Search Agents API of StellarOne due to improper sanitization of user-supplied input. An authenticated attacker with Viewer privileges can send crafted requests to manipulate backend SQL queries. This issue affects StellarOne: before 5.0.3232.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123689

### CVE-2017-20291 — HIGH (CVSS: 8.7)

- Published: 2026-11-26T07:16:36.103
- Description: An XML External Entity (XXE) injection vulnerability in the Federation Web Services component (/affwebservices/router/session and /affwebservices/router/notification) of Broadcom SiteMinder (CA Single Sign-On) Secure Proxy Server / Access Gateway R12.52 SP1 prior to R12.52 SP1 CR6 allows a remote attacker to submit crafted SOAP requests to the exposed Apache-SOAP RPC Router servlet (org.apache.soap.server.http.RPCRouterServlet). Successful exploitation could result in unauthorized disclosure of local files or sensitive data, server-side request forgery (SSRF), or denial of service. The issue is resolved in R12.52 SP1 CR6 (and does not affect R12.8 or R12.9) by removing the router servlet mapping so requests to the endpoint return HTTP 404
- Source: https://nvd.nist.gov/vuln/detail/CVE-2017-20291

### CVE-2026-103383 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-26T08:17:06.537
- Description: In Eclipse MWE <= 2.27.0 if you debug mwe workflows a remote attacker can cause arbitrary classes with an zero arg constructor from your mwe classpath to be instantiated in a timed attack
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103383

### CVE-2026-133336 — CRITICAL (CVSS: 9.5)

- Published: 2026-11-26T08:17:06.870
- Description: Joomla Extension - chronoengine.com - Unauthenticated arbitrary file upload in ChronoForms extension 8.0.0-8.0.53 - When the Filename Provider option of a file field is used, the file extension check is performed against the original client filename instead of the final stored filename, allowing unauthenticated users to upload files with dangerous extensions. Fixed in 8.0.54.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133336

### CVE-2026-133337 — HIGH (CVSS: 8.2)

- Published: 2026-11-26T08:17:07.013
- Description: Joomla Extension - chronoengine.com - Unauthenticated SQL injection in table sorting in ChronoForms extension 8.0.0-8.0.53 - The order_by request parameter used for sorting DB Table and Read Data listings is insufficiently sanitized before being added to the ORDER BY clause, allowing unauthenticated users to inject SQL expressions. Fixed in 8.0.54.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133337

### CVE-2026-133338 — HIGH (CVSS: 7.6)

- Published: 2026-11-26T08:17:07.133
- Description: Joomla Extension - chronoengine.com - Unauthenticated stored XSS in DB Table cells in ChronoForms extension 8.0.0-8.0.53 - Values rendered in the cells of the DB Table widget are not escaped, allowing unauthenticated users to store JavaScript through form submissions that is executed when the listing is viewed. Fixed in 8.0.54.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133338

### CVE-2026-133525 — HIGH (CVSS: 8.8)

- Published: 2026-11-26T08:17:07.253
- Description: Deserialization of Untrusted Data vulnerability in ThemeFusion Fusion Builder fusion-builder allows Object Injection.This issue affects Fusion Builder: from n/a before 3.17.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133525

### CVE-2026-135772 — HIGH (CVSS: 8.6)

- Published: 2026-11-26T08:17:07.410
- Description: RTL8762C MCU developed by Realtek Semiconductor Corporation has an Improper Protection Against Voltage and Clock Glitches vulnerability. Unauthenticated attackers with physical access can use specialized equipment to perform voltage fault injection and bypass SWD debug authentication, thereby accessing protected data and modifying the chip's execution flow.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135772

### CVE-2026-133339 — HIGH (CVSS: 8.6)

- Published: 2026-11-26T09:17:09.130
- Description: Joomla Extension - vi-solutions - SQL injection via form IDs in administrative form export in Visforms extension 1.0.0-5.6.5, 6.0.0-6.2.2 - Form IDs passed to the administrative form export were not cast to integers before being added to SQL queries, allowing SQL injection by backend users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133339

### CVE-2026-137389 — HIGH (CVSS: 8.7)

- Published: 2026-11-26T09:17:09.937
- Description: MailGates/MailAudit developed by Openfind has a Command Injection vulnerability.Authenticated remote attackers can inject commands and execute them on the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137389

### CVE-2026-137390 — HIGH (CVSS: 8.7)

- Published: 2026-11-26T09:17:10.090
- Description: Mail2000 developed by Openfind has an OS Command Injection vulnerability.Authenticated remote attackers can inject arbitrary OS commands and execute them on the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137390

### CVE-2026-124211 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T10:17:06.910
- Description: The Ninja Tables – Responsive Table Builder for Data, Pricing & Product Tables plugin for WordPress is vulnerable to SQL Injection via the 'dateFormat' column metadata parameter in versions up to, and including, 5.5.1 This is due to insufficient escaping on the stored 'dateFormat' value in DefaultProvider::orderByJsonQuery(); convertDateFormatToMysql() only performs str_replace on date-format tokens and leaves SQL metacharacters (including single quotes) intact, after which the value is concatenated directly into an orderByRaw() ORDER BY clause inside single quotes. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database; the payload is stored in the _ninja_table_columns post meta and executed on every unauthenticated request to the wp_ajax_ninja_tables_public_action AJAX endpoint when the table uses sorting_type='by_column' with a date column.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124211

### CVE-2026-127041 — HIGH (CVSS: 8.8)

- Published: 2026-11-26T10:17:07.447
- Description: Bizum Pay for Android incorporates static values within the APK to authenticate and sign requests to its API, including those for user registration. These values are common across different installations and can be extracted from the APK. An attacker who obtains the application could reuse them to generate requests that the server accepts as authenticated. The potential scope of these requests was limited to querying auxiliary information and certain configuration statuses. Under no circumstances could they generate unauthorised payments via Bizum Pay, nor could they carry out illegitimate activations of the app (which always require access to the customer’s banking channels, thereby protecting them from this type of potential vulnerability). Furthermore, requests are always limited to a set number of attempts and are closely monitored to prevent potential mass queries.



The correction implemented uses site-specific material and removes support for the previous format in the backend. Consequently, previous versions are no longer operational for the services affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127041

### CVE-2026-130805 — HIGH (CVSS: 8.1)

- Published: 2026-11-26T10:17:07.597
- Description: The Groundhogg plugin for WordPress is vulnerable to Cross-Site Request Forgery in versions up to, and including, 4.11 This is due to the Admin_Page::page() callback dispatching methods named directly by the $_REQUEST['action'] parameter via call_user_func([$this, $action]) without verifying a nonce: the only nonce check lives in process_action() (admin_init), which prefixes the action with 'process_' before dispatching, so an attacker who supplies action=process_delete causes process_action() to look up the nonexistent 'process_process_delete' method and bail without ever calling wp_verify_nonce(), while page() subsequently invokes the real process_delete() (and other process_* methods such as process_spam, process_status_change, process_edit) with no CSRF token of its own. This makes it possible for unauthenticated attackers to delete arbitrary contacts, change contact opt-in status (including marking contacts as spam, which also appends their IP to the site-wide disallowed_keys option), and perform other state-changing actions via a forged request granted they can trick a site administrator (or any user holding the relevant Groundhogg capability such as delete_contacts/edit_contacts) into performing an action such as clicking on a link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130805

### CVE-2026-131589 — HIGH (CVSS: 7.2)

- Published: 2026-11-26T10:17:07.770
- Description: The AI Engine – MCP Server & AI Chatbot for WordPress, with Claude, ChatGPT & Gemini plugin for WordPress is vulnerable to Limited Arbitrary File Upload in all versions up to, and including, 3.9.4 via the `url` parameter of the `/mwai/v1/helpers/create_image` REST API endpoint. The vulnerability exists because the `add_image_from_url()` function applies the `get_allowed_mime_types()` extension allow-list only on the custom-filename branch; when the request omits a `filename` value, the empty-filename branch derives the stored file's extension directly from the URL basename via `sanitize_file_name()` without any MIME or extension validation, then writes the downloaded response body verbatim to the WordPress uploads directory via `file_put_contents()`. This makes it possible for authenticated attackers with Editor-level access and above to place attacker-controlled HTML, SVG, or JavaScript files into `wp-content/uploads/YYYY/MM/` under an attacker-chosen extension, enabling stored cross-site scripting against any administrator who opens the resulting attachment URL. The download routine accepts any HTTP response whose `Content-Type` header begins with `image/`, a value freely controlled by the attacker-owned origin server, meaning the written content need not be a valid image.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131589

### CVE-2026-135151 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T10:17:08.653
- Description: The Download Manager plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.3.78 via the 'file[page_template]' parameter parameter. This makes it possible for authenticated attackers, with author-level access and above, to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. The malicious page_template value is stored when an Author creates or edits a package post, and the inclusion is triggered on any subsequent page view of the package permalink, meaning the include() can be fired by unauthenticated visitors after the payload is planted.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135151

### CVE-2026-135266 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T10:17:08.823
- Description: The Music Player for WooCommerce plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.9.4 via the '_downloadable_files' parameter parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information. Staging the attack requires storing a crafted downloadable file URL against a product, which requires the edit_products capability (Shop Manager or above); however, triggering the file read via the ?wcmp-action=play handler is fully unauthenticated once the crafted URL is saved to a published product.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135266

### CVE-2026-123903 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-26T11:17:00.283
- Description: VMware vCenter contains an authentication bypass vulnerability in the VMware Directory Service. Broadcom has evaluated the severity of this issue to be in the Critical severity range with a maximum CVSSv3 base score of 9.8.
Affected versions:
VMware vCenter Server 9.1.x.x: fixed in 9.1.2
VMware vCenter Server 9.0.x.x: fixed in 9.0.2.0300
VMware vCenter Server 8.0: fixed in 8.0 U3m
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 3.0: fixed in KB463501
VMware Telco Cloud Platform 4.x: fixed in KB463501
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
VMware Telco Cloud Platform 5.2: fixed in KB463501
VMware Telco Cloud Infrastructure 3.0: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123903

### CVE-2026-123904 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T11:17:00.617
- Description: VMware vCenter contains an arbitrary file write vulnerability while processing certain archives. Broadcom has evaluated the severity of this issue to be in the Important severity range with a maximum CVSSv3 base score of 7.5.
Affected versions:
VMware vCenter Server 9.1.x.x: fixed in 9.1.2
VMware vCenter Server 9.0.x.x: fixed in 9.0.2.0300
VMware vCenter Server 8.0: fixed in 8.0 U3m
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 3.0: fixed in KB463501
VMware Telco Cloud Platform 4.x: fixed in KB463501
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
VMware Telco Cloud Platform 5.2: fixed in KB463501
VMware Telco Cloud Infrastructure 3.0: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123904

### CVE-2026-123905 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T11:17:00.747
- Description: VMware vCenter contains multiple denial-of-service vulnerabilities in the VMware Directory Service. Broadcom has evaluated the severity of these issues to be in the Important severity range with a maximum CVSSv3 base score of 7.5.
Affected versions:
VMware vCenter Server 9.1.x.x: fixed in 9.1.2
VMware vCenter Server 9.0.x.x: fixed in 9.0.2.0300
VMware vCenter Server 8.0: fixed in 8.0 U3m
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 3.0: fixed in KB463501
VMware Telco Cloud Platform 4.x: fixed in KB463501
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
VMware Telco Cloud Platform 5.2: fixed in KB463501
VMware Telco Cloud Infrastructure 3.0: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123905

### CVE-2026-123906 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T11:17:00.873
- Description: VMware vCenter contains multiple denial-of-service vulnerabilities in the VMware Directory Service. Broadcom has evaluated the severity of these issues to be in the Important severity range with a maximum CVSSv3 base score of 7.5.
Affected versions:
VMware vCenter Server 9.1.x.x: fixed in 9.1.2
VMware vCenter Server 9.0.x.x: fixed in 9.0.2.0300
VMware vCenter Server 8.0: fixed in 8.0 U3m
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 3.0: fixed in KB463501
VMware Telco Cloud Platform 4.x: fixed in KB463501
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
VMware Telco Cloud Platform 5.2: fixed in KB463501
VMware Telco Cloud Infrastructure 3.0: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123906

### CVE-2026-123907 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T11:17:01.000
- Description: VMware vCenter contains multiple denial-of-service vulnerabilities in the VMware Directory Service. Broadcom has evaluated the severity of these issues to be in the Important severity range with a maximum CVSSv3 base score of 7.5.
Affected versions:
VMware vCenter Server 9.1.x.x: fixed in 9.1.2
VMware vCenter Server 9.0.x.x: fixed in 9.0.2.0300
VMware vCenter Server 8.0: fixed in 8.0 U3m
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 3.0: fixed in KB463501
VMware Telco Cloud Platform 4.x: fixed in KB463501
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
VMware Telco Cloud Platform 5.2: fixed in KB463501
VMware Telco Cloud Infrastructure 3.0: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123907

### CVE-2026-123910 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-26T11:17:01.373
- Description: ESX contains a heap out-of-bounds write vulnerability in the I/O filter service. Broadcom has evaluated the severity of this issue to be in the Critical severity range with a maximum CVSSv3 base score of 9.8.
Affected versions:
VMware ESX 9.1.x.x: fixed in ESXi-9.1.2.0-25946735
VMware ESX 9.0.x.x: fixed in ESXi-9.0.2.0200-25953133
VMware ESX 8.0: fixed in ESXi80U3m-25926933
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123910

### CVE-2026-123911 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-26T11:17:01.500
- Description: ESX contains a use-after-free vulnerability in the I/O filter service. Broadcom has evaluated the severity of this issue to be in the Critical severity range with a maximum CVSSv3 base score of 9.8.
Affected versions:
VMware ESX 9.1.x.x: fixed in ESXi-9.1.2.0-25946735
VMware ESX 9.0.x.x: fixed in ESXi-9.0.2.0200-25953133
VMware ESX 8.0: fixed in ESXi80U3m-25926933
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123911

### CVE-2026-123912 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-26T11:17:01.620
- Description: VMware ESXi, Workstation, and Fusion contain an out-of-bounds write vulnerability in the XHCI USB controller. Broadcom has evaluated the severity of this issue to be in the Critical severity range with a maximum CVSSv3 base score of 9.3.
Affected versions:
VMware ESX 9.1.x.x: fixed in ESXi-9.1.2.0-25946735
VMware ESX 9.0.x.x: fixed in ESXi-9.0.2.0200-25953133
VMware ESX 8.0: fixed in ESXi80U3m-25926933
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
VMware Workstation 25H2: fixed in 26H1u1
VMware Fusion 25H2: fixed in 26H1u1
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123912

### CVE-2026-123913 — HIGH (CVSS: 8.2)

- Published: 2026-11-26T11:17:01.743
- Description: VMware ESX contains a stack-based buffer-overflow vulnerability in the VMkernel. Broadcom has evaluated the severity of this issue to be in the Important severity range with a maximum CVSSv3 base score of 8.2.
Affected versions:
VMware ESX 9.1.x.x: fixed in ESXi-9.1.2.0-25946735
VMware ESX 9.0.x.x: fixed in ESXi-9.0.2.0200-25953133
VMware ESX 8.0: fixed in ESXi80U3m-25926933
VMware Cloud Foundation 5.x: fixed in 5.2.5
VMware Telco Cloud Platform 5.0.x: fixed in KB463501
VMware Telco Cloud Platform 5.1.x: fixed in KB463501
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123913

### CVE-2026-133342 — HIGH (CVSS: 8.7)

- Published: 2026-11-26T11:17:03.720
- Description: Joomla Extension - joomdonation.com - Unauthenticated SQL injection in event registration in Events Booking < 5.12.0 - The event_id submitted through the public registration form was not cast to an integer before being added to an SQL query for the registration's custom fields, allowing unauthenticated SQL injection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133342

### CVE-2026-135203 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-26T11:17:03.890
- Description: In Eclipse Ditto versions 0.3.0-M1 through 3.8.15 and 3.9.0 through 3.9.9, the JavaScript payload mapper of the connectivity service executes user-supplied mapping scripts in a Mozilla Rhino engine without a ClassShutter. A mapping script can catch an engine error and use the Java exception object exposed on it to reach arbitrary Java classes and methods via reflection, bypassing the documented sandbox restriction that mapping scripts cannot access Java packages or classes. This allows a user permitted to create or modify connections (by default the Ditto DevOps realm) to execute arbitrary code in the connectivity service, gaining access to its credentials and to the Ditto cluster.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135203

### CVE-2026-128111 — HIGH (CVSS: 7.2)

- Published: 2026-11-26T12:17:08.980
- Description: The Drag and Drop Multiple File Upload for Contact Form 7 plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'upload-file' parameter in all versions up to, and including, 1.4.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires that the targeted contact form be configured to accept a non-script extension such as .gpx (or any extension outside the HTML/XML/PHP blocklist), and the uploaded file is served without a Content-Type header, causing browsers to MIME-sniff and execute it as text/html.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128111

### CVE-2026-131613 — HIGH (CVSS: 7.2)

- Published: 2026-11-26T12:17:09.740
- Description: The Classified Listing – AI-Powered Business Directory & Classified Ads plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'formData[description]' parameter in all versions up to, and including, 6.3.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation by unauthenticated attackers requires that the admin option 'post-for-unregister' is enabled (Functions::is_enable_post_for_unregister() returns true). On a default installation, where that is not configured, the vulnerability requires attackers with subscriber-level access and above.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131613

### CVE-2026-131688 — HIGH (CVSS: 8.1)

- Published: 2026-11-26T12:17:09.903
- Description: The Secure MCP Server for Claude, ChatGPT, Gemini, Cursor and other AI Agents plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 1.5.8 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for attackers (with access to a valid MCP bearer token) to escalate privileges to the token owner's Administrator role — bypassing NHI ability allow-list and scope restrictions entirely — by submitting any valid MCP bearer token (including scope-restricted connection-test tokens) to arbitrary WordPress endpoints such as admin-ajax.php. This requires possession of a valid MCP bearer token, which is routinely issued to any administrator who connects an MCP client to the site. Successful exploitation causes the attacker's own account to receive the complete Administrator role.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131688

### CVE-2026-131806 — HIGH (CVSS: 7.2)

- Published: 2026-11-26T12:17:10.057
- Description: The CubeWP Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'cwp_custom_form[form_data_id]' parameter in all versions up to, and including, 1.1.13 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce required by the submission handler is publicly emitted in the inline script data of any page rendering the cwpCustomForm shortcode, making it trivially obtainable by unauthenticated visitors and rendering the nonce check ineffective as an authentication barrier.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131806
