# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-09 00:53 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-122995 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-02T02:17:39.903
- Description: Use of hard-coded cryptographic key in ASUS Tinker Board 3N firmware: cryptographic key material used for the device’s SSH server identity is embedded in the firmware and is shared by devices running this firmware. An attacker who obtains this key material can impersonate the device’s SSH server to clients that rely on its host identity.


Refer to the '
Security Update for ASUS Tinker Board 3N  ' section on the ASUS Security Advisory for more information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-122995

### CVE-2026-122998 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T02:17:41.530
- Description: An improper verification of source of a communication channel vulnerability in ASUS System Control Interface v3 and System Control Interface  , allows a local, low-privileged user to be accepted as a trusted caller and gain access to restricted RPC commands. Through this trusted channel, the user can reach the package-update RPC handler and execute arbitrary commands with SYSTEM privileges via a crafted package file name.

Refer to the '
Security Update for ASUS System Control Interface  ' section on the ASUS Security Advisory for more information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-122998

### CVE-2026-124614 — HIGH (CVSS: 7.1)

- Published: 2026-12-02T02:17:41.670
- Description: Stack-based Buffer Overflow in ASUS Router firmware allows an unauthenticated user on the adjacent network to cause a denial of service via a crafted UDP packet sent to a specific port.  
Refer to the ' Security Update for ASUS Router Firmware ' section on the ASUS Security Advisory for more information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124614

### CVE-2026-141590 — HIGH (CVSS: 8.6)

- Published: 2026-12-02T02:17:41.803
- Description: LimeSurvey 6.16.0 before 7.10.0 contains an authorization bypass vulnerability in the participant table restore function of Tokens.php that allows authenticated users to copy other surveys' participant tables. Attackers can post restoretable=Y with oldtable set to tokens_<victim survey id> to steal names, emails, attributes and valid access tokens for submitting responses.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141590

### CVE-2026-141591 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-02T02:17:42.013
- Description: mcp-fetch-server 1.1.0 before 1.2.0 contains a server-side request forgery vulnerability in validateUrl and validateResolvedIp that fails to block IPv4-mapped IPv6 addresses. Attackers controlling URLs passed to fetch tools can use hex-form IPv6 literals, trailing-dot localhost, or *.localhost names to reach loopback services, internal hosts, and cloud metadata endpoints.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141591

### CVE-2026-141592 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T02:17:42.177
- Description: Kangas before 2.4.12 contains an eval injection vulnerability that allows attackers to execute Python code by embedding malicious .show() arguments in DataGrid About text. Attackers can distribute crafted .datagrid files whose About text or filter expressions escape the replaced __builtins__ sandbox via attribute traversal in parse_args_kwargs(), running code as the Kangas server process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141592

### CVE-2026-141593 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T02:17:42.337
- Description: HENDRICS 6.0 through 8.5.1 contains an eval injection vulnerability in read_from_netcdf() in hendrics/io.py that passes NetCDF boolean string values to eval(). Attackers can craft a .nc file whose variable value is "__bool__" followed by a Python expression to execute code when users load it via load_data(), load_events(), or HEN* tools.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141593

### CVE-2026-141594 — HIGH (CVSS: 8.5)

- Published: 2026-12-02T02:17:42.490
- Description: kafe2 through 2.11.0 contains an unsafe deserialization vulnerability in YamlReaderMixin that allows attackers to execute Python code by supplying crafted YAML fit or data files. Attackers can embed python/object/apply tags parsed by yaml.load() via kafe2go or from_file() to run code with the victim's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141594

### CVE-2026-141595 — HIGH (CVSS: 8.7)

- Published: 2026-12-02T02:17:42.647
- Description: libexpat through 2.11.0 contains a denial of service vulnerability in storeAtts() in lib/xmlparse.c that scans valueless default attribute declarations for every start tag. Attackers can supply XML with an internal DTD declaring many #IMPLIED attributes for one element followed by many start tags, causing quadratic CPU consumption.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141595

### CVE-2026-141596 — HIGH (CVSS: 8.2)

- Published: 2026-12-02T02:17:42.857
- Description: libexpat through 2.11.0 contains a NULL pointer dereference vulnerability in doContent() in lib/xmlparse.c that mishandles parser suspension inside CDATA sections within internal general entities. Attackers can supply a crafted XML document to applications whose handlers suspend the parser inside the CDATA section, corrupting parser state and causing a crash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141596

### CVE-2026-141597 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-02T02:17:43.027
- Description: Typemill 2.24.0 before 2.28.1 contains a stored cross-site scripting vulnerability that allows users with the manager role to inject script through the authpagerightcontent setting rendered unsafely by the markdown() Twig function. Attackers can submit markdown link attribute blocks with event-handler attributes via the settings API to execute script in browsers of login page visitors, including administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141597

### CVE-2026-141598 — HIGH (CVSS: 8.2)

- Published: 2026-12-02T02:17:43.200
- Description: wcmatch before 13.0 contains a regular expression denial of service vulnerability that allows attackers to exhaust CPU by matching paths against patterns with three or more globstar segments. Attackers can supply a few KB of non-matching path to glob.globmatch, glob.globfilter, glob.compile matchers or pathlib.PurePath.globmatch, triggering roughly O(n^k) backtracking that consumes a CPU core for minutes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141598

### CVE-2026-141599 — HIGH (CVSS: 8.7)

- Published: 2026-12-02T02:17:43.357
- Description: Trigger.dev 4.5.1 before 4.8.10 contains an improper authorization vulnerability in the /resources/taskruns/:runParam/debug loader that discloses plaintext environment API keys to organization members. Members who know a run ID can obtain root and parent environment API keys, including other members' development environments, to read and write through that environment's API.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141599

### CVE-2026-141600 — HIGH (CVSS: 8.6)

- Published: 2026-12-02T02:17:43.530
- Description: CyberPanel 2.4.2 before 3.0.12 contains an OS command injection vulnerability in the AI Scanner worker file API in aiScanner/api.py that allows holders of a scan file-access token or scanner API key to execute shell commands. Attackers can supply a path containing double quotes and command substitution to the list, content, or file handlers, bypassing secure_path_check and running commands as the website's Linux user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141600

### CVE-2026-141601 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-02T02:17:43.700
- Description: Snarkdown through 2.0.0 contains a denial of service vulnerability in parse() in src/index.js that rescans the entire accumulated HTML output for each link. Attackers can supply crafted Markdown with many links or deeply nested '[' brackets to cause quadratic processing time, blocking the JavaScript event loop.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141601

### CVE-2026-16688 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-02T02:17:43.850
- Description: Missing
Authentication for Critical Function in certain ASUS router firmware allows an
unauthenticated adjacent attacker to modify internal router files via an HTTP
request, which can cause device names to be displayed incorrectly.
Refer to the ' Security Update for ASUS Router Firmware ' section on the ASUS Security Advisory for more information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-16688

### CVE-2026-109591 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-02T03:16:45.263
- Description: The Ultimate WordPress Auction plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'wdm-image-1' parameter in all versions up to, and including, 4.3.5 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The extension gate can be bypassed by appending a recognized image extension such as '.jpg' to the payload, and the broken wdm_get_mime_type() function means only the file-extension check stands between the stored value and the DOM sink, while the self-referential nonces in the rendering path provide no real authentication barrier.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109591

### CVE-2026-116526 — HIGH (CVSS: 7.2)

- Published: 2026-12-02T03:16:46.420
- Description: The Open Links In New Tab plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment_content (href attribute of an <a> tag)' parameter in all versions up to, and including, 1.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Comment moderation serves as a soft barrier on default WordPress installations, as a first-time attacker comment requires admin approval before the payload is served to visitors; however, subsequent comments from the same approved commenter and sites configured for auto-approval are exploitable without any administrative action.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116526

### CVE-2026-116529 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-02T03:16:46.580
- Description: The WP Typograph Lite plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.3.5 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable by unauthenticated attackers because the plugin replaces WordPress's default comment_text filter chain — including the core make_clickable function that applies esc_url — with its own unescaped handler, and WordPress's comment-save sanitization does not strip the embedded double-quote characters that enable attribute breakout.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116529

### CVE-2026-119067 — HIGH (CVSS: 8.8)

- Published: 2026-12-02T03:16:46.740
- Description: The Uploadcare File Uploader and Adaptive Delivery plugin for WordPress is vulnerable to Arbitrary File Upload in versions up to, and including, 3.1.0. This is due to missing capability checks on the Uploadcare attachment-registration and cloud-to-local transfer actions. This makes it possible for authenticated attackers, with Subscriber-level access and above, to upload arbitrary files on the affected site's server which may make remote code execution possible.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119067

### CVE-2026-120118 — HIGH (CVSS: 7.2)

- Published: 2026-12-02T03:16:46.900
- Description: The Email Tracker plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'message / subject' parameter in all versions up to, and including, 5.3.17 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation via the comment content vector requires comment moderation notifications to be enabled and a post with comments open; exploitation via the Contact Form 7 subject vector requires at least one public Contact Form 7 form whose mail template includes the user-supplied subject field.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120118

### CVE-2026-120569 — HIGH (CVSS: 7.4)

- Published: 2026-12-02T03:16:47.070
- Description: The Immersive Shopping and Videos plugin for WordPress is vulnerable to Authentication Bypass in versions 1.15 through 1.16. This is due to missing requester validation in isv_cron_login_admin function. This makes it possible for unauthenticated attackers to receive the cookies and log in as an administrator if their request starts a scheduled product update. Exploitation requires a web/PHP configuration that leaves response headers writable during cron-hook execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120569

### CVE-2026-136546 — HIGH (CVSS: 7.2)

- Published: 2026-12-02T03:16:47.287
- Description: The WP-HTML-Compression plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'url (comment_author_url) and anchor href inside comment' parameter in all versions up to, and including, 0.5.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the attacker's comment is approved; under WordPress's default discussion settings, an administrator must first approve one prior comment from the attacker before subsequent payload-carrying comments are auto-approved and served to all visitors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136546

### CVE-2026-136657 — MEDIUM (CVSS: 4.9)

- Published: 2026-12-02T03:16:47.533
- Description: IBM ContextForge MCP Gateway could allow an authenticated user to conduct server-side request forgery (SSRF) attacks, caused by improper pinning of resolved addresses for user-supplied MCP server URLs. An attacker could exploit this vulnerability to list and invoke tools on internal MCP servers reachable from the gateway.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136657

### CVE-2026-21205 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-02T03:16:47.703
- Description: Out-of-bounds write in converting NAL units in libsmkvextractor.so prior to SMR Nov-2026 Release 1 allows local attackers to write out-of-bounds memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-21205

### CVE-2026-2816 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-02T03:16:47.857
- Description: The WP-Reservation booking system plugin for WordPress is vulnerable to Reflected Cross-Site Scripting via multiple parameters in all versions up to, and including, 1.5.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that execute if they can successfully trick a user into performing an action such as clicking on a link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-2816

### CVE-2026-3019 — MEDIUM (CVSS: 4.4)

- Published: 2026-12-02T03:16:48.033
- Description: The MyAnalytics plugin for WordPress is vulnerable to Stored Cross-Site Scripting via admin settings in all versions up to, and including, 7.0.1 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with administrator-level permissions and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This only affects multi-site installations and installations where unfiltered_html has been disabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-3019

### CVE-2026-110709 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-02T04:17:20.140
- Description: The Contact Form 7 Connector plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'name / email (any CF7 form field mapped to the MailChimp/MailerLite 'name' or 'email' setting)' parameter in all versions up to, and including, 1.2.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the Application Log feature to be explicitly enabled by an administrator and the MailChimp or MailerLite addon to be configured with an API key on a public-facing Contact Form 7 form.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110709

### CVE-2026-111319 — HIGH (CVSS: 7.2)

- Published: 2026-12-02T04:17:20.343
- Description: The AForms — Form Builder for Price Calculator & Cost Estimation plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'attrs.<text_attr_id>.name' parameter in all versions up to, and including, 2.2.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The required nonce is publicly emitted via wp_localize_script on any page containing the [aforms-form] shortcode, making it trivially obtainable by any unauthenticated visitor and rendering the nonce check an ineffective barrier.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111319

### CVE-2026-120036 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-02T04:17:20.900
- Description: The Twenty Eleven Theme Extensions plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'custom-css, headline-text (plus action=save & embed-custom-css=on / headline=on)' parameter in all versions up to, and including, 1.2 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The capability argument passed to add_appearance_page() governs only menu-item visibility and does not gate the handler, meaning a Subscriber-level user can successfully write a payload to the moztheme2011 option even when the HTTP response returns 403 Forbidden.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120036

### CVE-2026-123449 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-02T04:17:21.110
- Description: Velociraptor uses a DOM sanitizer to protect against XSS attacks. Vulnerable versions of Velociraptor used a weaker regular expression to permit certain HTML attributes, which matched the right click handler (`oncontextmenu`). This allowed a stored XSS attack by permitting Javascript to be attached to the right click handler. The vulnerable code was triggered in an error path reachable from artifact viewer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123449

### CVE-2026-130319 — HIGH (CVSS: 8.8)

- Published: 2026-12-02T04:17:21.280
- Description: Velociraptor users usually need various permissions to call VQL plugins on the server from VQL notebooks. However several VQL plugins were missing these checks allowing users with NOTEBOOK_EDIT permissions to performs actions they may not have permissions for.



The affected VQL functions are:



- cache, memoize, process_tracker - Missing FILESYSYEM_WRITE permission check, allowing users to write files on the server's filesystem.



- yarax - Missing the EXECVE permission check, allowing users to load an external DLL - leading to code execution.



- cat - Missing the FILESYSTEM_READ permission allowing users to read files from the filesystem.



- netstat - Missing the MACHINE_STATE permission allowing users to view sockets on the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130319

### CVE-2026-131841 — HIGH (CVSS: 7.5)

- Published: 2026-12-02T04:17:21.467
- Description: The Blog Floating Button plugin for WordPress is vulnerable to time-based SQL Injection via the 'data (array keys)' parameter in all versions up to, and including, 1.4.21 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The REST route bfb/api/bfb_write_log is registered with a permission_callback of __return_true, making it fully accessible to unauthenticated visitors without any nonce or capability check.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131841

### CVE-2026-132201 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-02T04:17:21.667
- Description: The Tooltips for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'author' parameter in all versions up to, and including, 10.9.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the comment to be approved, which occurs by default for established commenters, and the Avatar block must be present in the comments template, as it is in block themes such as Twenty Twenty-Five.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132201

### CVE-2026-132797 — MEDIUM (CVSS: 4.9)

- Published: 2026-12-02T04:17:21.843
- Description: Velociraptor uses managed secrets to allow VQL queries to share credentials without revealing those credentials to users. The root org admin can create secrets, control their org visibility and assign the secrets to users to allow them to use the credentials in VQL queries.



Vulnerable versions of Velociraptor did not apply sufficient permission checks when reading secrets from the root org. An administrator in a child org could read a secret in the root org and assign their own users to it - leading to unintended use of credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132797
