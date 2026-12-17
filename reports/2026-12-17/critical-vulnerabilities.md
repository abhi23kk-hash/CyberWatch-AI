# Critical Vulnerability Watch

Generated: 2026-12-17 11:09 UTC
Records included: 37

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-137800 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-10T11:17:52.120
- Description: An unauthenticated remote attacker in a man-in-the-middle position is able to read and modify OPC UA PubSub communication between the affected devices.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137800

### CVE-2026-141202 — HIGH (CVSS: 8.9)

- Published: 2026-12-10T11:17:54.110
- Description: Joomla Extension - aimy-extensions.com - Update server over unencrypted HTTP allows code execution via man-in-the-middle in Aimy extensions - The extensions registered their Joomla update server with an http:// URL, allowing an attacker in a man-in-the-middle position to replace the update information, including download URL and checksum, and have a malicious package installed when an administrator applies an update.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141202

### CVE-2026-144044 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T11:17:56.090
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in annastaa annasta Woocommerce Product Filters annasta-woocommerce-product-filters allows DOM-Based XSS.This issue affects annasta Woocommerce Product Filters: from n/a through 1.8.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144044

### CVE-2026-144065 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T11:17:56.410
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Saiful Islam Product Table for WooCommerce woo-product-table allows Stored XSS.This issue affects Product Table for WooCommerce: from n/a through 6.1.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144065

### CVE-2026-144113 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T11:17:56.623
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid ShopBuilder – Elementor WooCommerce Builder Addons shopbuilder allows Stored XSS.This issue affects ShopBuilder – Elementor WooCommerce Builder Addons: from n/a before 3.4.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144113

### CVE-2026-144156 — HIGH (CVSS: 8.8)

- Published: 2026-12-10T11:17:56.830
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Arraytics WP Event Solution wp-event-solution allows Cross Site Request Forgery.This issue affects WP Event Solution: from n/a before 4.1.32.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144156

### CVE-2026-147166 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T11:17:57.783
- Description: In lwIP, tcp_receive() (src/core/tcp_in.c) queues an out-of-order TCP segment on the ooseq queue without trimming it to the right edge of the receive window when TCP_QUEUE_OOSEQ is enabled (the default). A remote, unauthenticated attacker on an established connection can send one out-of-order segment whose payload ends one byte past the window edge, followed by in-order data. When the queued segment is merged, the code subtracts more than the remaining rcv_wnd. Builds with asserts abort ('tcp_receive: ooseq tcplen > rcv_wnd'); release builds wrap rcv_wnd to about 65535 and advertise that window, so the attacker can push data past the real receive window and exhaust packet buffers. On a Raspberry Pi Pico 2 W running stock MicroPython 1.29 (lwIP 2.2.1, default TCP settings) with a listening socket that reads slowly or does not read, this took the whole network stack down until a hardware reset: no ICMP replies and no SYN-ACK to new connections.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147166

### CVE-2026-149241 — HIGH (CVSS: 7.8)

- Published: 2026-12-10T11:17:58.227
- Description: A ZIP archive containing a symbolic-link entry followed by a regular-file entry with the same name causes zip4j to write a file outside the directory it is extracting into. The path-traversal check is bypassed because it does not resolve a symlink whose target does not yet exist. The attacker controls the file's location, content, permissions and modification time, which can lead to code execution when an application extracts an untrusted archive. This issue affects versions 2.4.0 through 2.11.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149241

### CVE-2026-149243 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-10T11:17:58.563
- Description: When extracting an entry marked as a symbolic link, zip4j allocates a buffer sized from the entry's declared uncompressed size without any upper limit. A 117-byte archive declaring a link target of about 2 GiB causes an out-of-memory error during extraction, regardless of the configured Java heap size. This issue affects versions 2.4.0 through 2.11.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149243

### CVE-2026-104685 — HIGH (CVSS: 8.4)

- Published: 2026-12-10T12:18:23.043
- Description: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü Pardus USB Formatter allows Path Traversal.

This issue affects Pardus USB Formatter: from 0.7.0 before 0.7.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104685

### CVE-2026-109192 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:23.700
- Description: The Ninja Forms Views – Display & Edit Ninja Forms Submissions on your site frontend plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'formData[settings][decimal_point]' parameter in all versions up to, and including, 3.3.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The malicious payload is stored in the submission's extra.calculations post meta via the publicly accessible wp_ajax_nopriv_nf_ajax_submit endpoint, bypassing wp_kses_post which only governs standard post fields.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109192

### CVE-2026-117689 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T12:18:26.133
- Description: The Autopay plugin for WordPress is vulnerable to Insecure Direct Object Reference in all versions up to, and including, 5.1.1 via the 'OrderID' parameter due to missing validation on a user controlled key. This makes it possible for unauthenticated attackers to enumerate sequential order IDs and harvest the secret WooCommerce order key from the 302 Location header, then use that key to access the order-received page and view victim billing name, shipping address, line items, and order totals. Exploitation is limited to orders that completed the Autopay redirect flow, as the only soft gate requires the order's bm_transaction_init_params meta to be an array — a condition every such order satisfies.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-117689

### CVE-2026-120041 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T12:18:26.537
- Description: The Tiered Pricing Table for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 8.3.1 via the 'table_style' parameter parameter. This makes it possible for authenticated attackers, with contributor-level access and above, to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. This requires that at least one WooCommerce product on the site has a tiered pricing rule configured, which is trivially satisfied on any live store using this plugin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120041

### CVE-2026-120352 — HIGH (CVSS: 8.8)

- Published: 2026-12-10T12:18:26.753
- Description: In the Apache Airflow FAB provider (apache-airflow-providers-fab), the FAB auth manager's API token endpoint (POST /auth/token) fell back to checking the local password database for every configured authentication type, and its password check could be passed with a password made only of NUL characters. An unauthenticated network client who knows a user name or e-mail address could use this to obtain a valid API token for any account that has no local password, including Admin accounts. This affects deployments that use the FAB auth manager with OAuth, LDAP or REMOTE_USER login, where accounts are registered at first login without a local password (this bypasses single sign-on and any second factor in front of it), and deployments using the default database authentication whose users were loaded with "airflow users import". Accounts created with a real local password, and deployments using the default Simple auth manager, are not affected. Users are recommended to upgrade to apache-airflow-providers-fab 3.12.0 or later, which uses only the configured authentication type when creating tokens and rejects empty and NUL-only passwords.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120352

### CVE-2026-120680 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:26.887
- Description: The WP Travel – Ultimate Travel Booking System, Tour Management Engine plugin for WordPress is vulnerable to Stored Cross-Site Scripting via traveller-field array keys in versions up to, and including, 12.2.0 This is due to insufficient input sanitization and output escaping in the guest-checkout handler wptravel_book_now() and the admin booking editor WP_Travel_Admin_Booking::booking_info(): wptravel_sanitize_array() recurses over values but passes array keys through untouched, those keys are stored verbatim as post-meta via update_post_meta(), reflected into input id/name attributes with unescaped sprintf() in WP_Travel_FW_Field_Text::render(), and emitted through wp_kses() with a custom allowlist that explicitly permits the <script> tag. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page, specifically when an administrator opens the affected booking's Edit view.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120680

### CVE-2026-121791 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:27.067
- Description: The Range Slider Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<field-id>' parameter in all versions up to, and including, 1.1.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121791

### CVE-2026-121807 — HIGH (CVSS: 8.7)

- Published: 2026-12-10T12:18:27.270
- Description: Allocation of Resources Without Limits or Throttling vulnerability in the socket transports of phoenixframework phoenix allows an unauthenticated remote attacker to exhaust memory via a single large long-poll request body or WebSocket text frame. Phoenix.Transports.LongPoll.publish/4 in lib/phoenix/transports/long_poll.ex reads the body at Plug's default limit of 8,000,000 bytes, and the transport has no option to lower it. The WebSocket transport accepts frames of up to 10,000,000 bytes unless the application sets :max_frame_size. Both transports pass the whole message to the socket serializer, and the decoded JSON term is 8 to 11 times the wire size.

One message of about 7.9 MB raises the memory of a default application by about 300 MB. The request needs no credentials: a long-poll session token is issued on a GET request without a session, and a request without an Origin header passes the origin check.

This issue affects phoenix: from 0.11.0 before 1.5.17, from 1.6.0-rc.0 before 1.6.19, from 1.7.0-rc.0 before 1.7.26, and from 1.8.0-rc.0 before 1.8.18.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121807

### CVE-2026-133366 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:28.637
- Description: The Custom Payment Gateways for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'alg_wc_cpg_input_fields[<gateway>][<title>] (classic); payment_data gatewayisnames/gatewayisdata (Store API)' parameter in all versions up to, and including, 2.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. No custom input fields need to be configured in the plugin settings for exploitation; the plugin stores attacker-supplied values in order meta regardless of whether any field is configured.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133366

### CVE-2026-136480 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:29.047
- Description: The Vertical News Scroller plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.33 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. On block themes (such as the WordPress default Twenty Twenty-Five), the core/comment-content block triggers the render_block filter, meaning a comment must first be approved by an administrator before the payload executes for site visitors — a routine moderation step, as the stored payload is indistinguishable from an ordinary URL in the admin interface.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136480

### CVE-2026-136527 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:29.230
- Description: The Full Width Slider – Responsive Hero, Banner & Image Slider plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'url' parameter in all versions up to, and including, 1.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires two approved guest comments on the same post: one containing the plugin's opening HTML-comment marker in the comment body and a second containing the closing marker, with the attacker-controlled &#8221; entities placed in the second comment's author URL field.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136527

### CVE-2026-136879 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:29.620
- Description: The POS Entegratör – Gurmehub Ödeme Eklentisi plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'fail_message' parameter of the public /gpos-callback/<transaction_id>/ payment-callback endpoint in versions up to, and including, 3.8.9 This is due to insufficient input sanitization in gpos_clean() (which only applies sanitize_text_field + wp_unslash and tolerates payloads with a space after '<' or HTML entities) and missing output escaping in gpos_transaction_note(), which interpolates the attacker-controlled error message directly into HTML stored as a WooCommerce order note. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136879

### CVE-2026-136886 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:29.803
- Description: The PayPal Brasil para WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wc-bcdc-brasil-error' parameter in all versions up to, and including, 1.8.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires that the merchant has enabled and credential-validated the BCDC credit/debit card gateway; any unauthenticated visitor can then trigger the vulnerability via a single guest-checkout POST request to the publicly accessible wc-ajax=checkout endpoint using the nonce emitted on the guest checkout page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136886

### CVE-2026-139941 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:30.053
- Description: The WebP Express plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'alt_text' parameter in all versions up to, and including, 0.25.16 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the 'Alter HTML' feature with 'picture' mode enabled in WebP Express, and a payload stored via an Author-level (or higher) account that sets a quote-carrying value as an image attachment's alt text through the WordPress REST API. Exploitation by unauthenticated attackers requires that wordPress Multisite enabled AND network setting 'Both sites and user accounts can be registered' active AND deliverable mail to attacker-controlled address so Core's standard email activation completes. On a default installation, where that is not configured, the vulnerability requires attackers with author-level access and above.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139941

### CVE-2026-140280 — HIGH (CVSS: 8.1)

- Published: 2026-12-10T12:18:30.240
- Description: In the Apache Airflow FAB auth manager (apache-airflow-providers-fab), changing or resetting a user's password did not end the access that user already held: the API/UI JWTs already issued to them stayed valid, and once the session table grew past its size cap, their existing UI sessions were not invalidated either. An attacker who had already obtained a user's token or session cookie could keep using it, and renew the token through the token endpoint, with that user's permissions after the password was changed or reset. Users are advised to upgrade apache-airflow-providers-fab to 3.12.0 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140280

### CVE-2026-141357 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T12:18:30.530
- Description: With the Apache Airflow FAB auth manager and an Airflow 2 style plugin mounted at /pluginsv2, sessions opened at /pluginsv2 were signed-cookie sessions not stored in the session table. A password reset, logout or the session's maximum lifetime did not end them, so someone already holding such a cookie kept obtaining API tokens for the user. Users are advised to upgrade apache-airflow-providers-fab to 3.12.0 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141357

### CVE-2026-149363 — HIGH (CVSS: 8.6)

- Published: 2026-12-10T12:18:32.913
- Description: The Privileged Access Management System developed by Dimerco Data System has a Remote Code Execution vulnerability. When a user browses a malicious website, an unauthenticated remote attacker can exploit this vulnerability to force the product's agent to download and execute malicious programs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149363

### CVE-2026-149364 — HIGH (CVSS: 8.7)

- Published: 2026-12-10T12:18:33.110
- Description: The Privileged Access Management System developed by Dimerco Data System has a Use of Hard-coded Cryptographic Key vulnerability. An authenticated remote attacker can exploit a specific API to obtain the administrator's encrypted password and decrypt it using a fixed key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149364

### CVE-2026-15347 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T12:18:33.270
- Description: The Easy Upload Files During Checkout plugin for WordPress is vulnerable to generic SQL Injection via the 'eufdc' parameter in all versions up to and including 3.0.3 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The vulnerability is exploitable because sanitization via sanitize_text_field() and sanitize_eufdc_data() is applied to the base64-encoded form of the input before decoding, meaning SQL metacharacters introduced by the attacker in the base64-encoded payload survive intact in the decoded string that reaches the SQL query.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-15347

### CVE-2026-92250 — HIGH (CVSS: 7.2)

- Published: 2026-12-10T12:18:33.653
- Description: The WPtouch – Make your WordPress Website Mobile-Friendly plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'post_content' parameter in all versions up to, and including, 4.3.62 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The 'Process desktop shortcodes' plugin setting must be enabled for the stored payload to be rendered on front-end pages; this setting defaults to disabled, which limits prevalence, but it is a standard product option and not a security boundary.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-92250

### CVE-2026-111182 — HIGH (CVSS: 8.2)

- Published: 2026-12-10T13:17:41.833
- Description: Affects orjson 2.0.10 through 3.13.0. orjson.loads() caches JSON object keys by their 64-bit hashes. Releases beginning with 3.10.6 use XXH3, while earlier releases use WyHash or AHash; none of these hash functions are cryptographically secure. In all affected versions, the decoder reuses a cached key on a hash match without comparing the key strings. An attacker can supply a colliding key and thus poison the cache, causing the decoder to assign a value to the wrong field within the same document or in a later request handled by the same process. This can overwrite or hide a field used for authorization, potentially bypassing access controls even when the application first verifies a signature over the byte-level contents as in a JWT.

Unfixed in upstream orjson as of 3.13.0. We are not aware of evidence of exploitation in the wild.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111182

### CVE-2026-111186 — HIGH (CVSS: 8.4)

- Published: 2026-12-10T13:17:41.950
- Description: Affects orjson 3.12.0 and 3.13.0. The default compact serializer reserves output space for a Python list or tuple before writing its elements. Encoded strings can consume the space reserved for subsequent numbers, which the serializer writes without rechecking the remaining capacity in release builds. An attacker who can cause a service to serialize a crafted list of strings followed by numbers with orjson.dumps() can trigger a heap buffer overflow. The overflow can crash the process or disclose data from an earlier request in the returned JSON. With a suitable heap layout, subsequent use of a corrupted object can also allow the attacker to execute arbitrary code.

Unfixed in upstream orjson as of 3.13.0. We are not aware of evidence of exploitation in the wild.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111186

### CVE-2026-130807 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-10T13:17:44.637
- Description: Use after free in mod_ssl in Apache Software Foundation Apache HTTP Server 2.4.17 through 2.4.71 on all platforms allows an unauthenticated client to crash a child process or possibly execute arbitrary code via a TLS protocol error sent on an HTTP/2 connection while requests are in progress.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130807

### CVE-2026-133856 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T13:17:45.370
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPVibes Elementor Addon Elements addon-elements-for-elementor-page-builder allows Stored XSS.This issue affects Elementor Addon Elements: from n/a before 1.15.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133856

### CVE-2026-136000 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T13:17:45.663
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in MetaSlider Responsive Slider by MetaSlider ml-slider allows Stored XSS.This issue affects Responsive Slider by MetaSlider: from n/a before 3.115.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136000

### CVE-2026-136088 — HIGH (CVSS: 7.5)

- Published: 2026-12-10T13:17:45.847
- Description: Missing Authorization vulnerability in ThemeGrill User Registration user-registration allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects User Registration: from n/a before 5.3.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136088

### CVE-2026-136097 — HIGH (CVSS: 7.1)

- Published: 2026-12-10T13:17:46.023
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThemeGrill User Registration user-registration allows Reflected XSS.This issue affects User Registration: from n/a before 5.3.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136097

### CVE-2026-137827 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-10T13:17:46.313
- Description: Missing synchronization in mod_http2 in Apache HTTP Server 2.4.17 through 2.4.71 allows a remote attacker to corrupt heap memory and crash a child process, possibly leading to remote code execution, via concurrent HTTP/2 requests to a resource that requires a reverse DNS lookup of the client address. Only servers with HTTP/2 enabled in a configuration which performs reverse DNS lookups of the client address (such as "Require host" or "HostnameLookups On") are affected. All releases of mod_http2 from GitHub are affected by this issue.
Users are recommended to upgrade to version 2.4.72, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137827
