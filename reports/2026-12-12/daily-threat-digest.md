# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-12 07:09 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-144910 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-05T07:17:30.087
- Description: A weakness has been identified in AIPentest CyberStrikeAI up to 1.8.2. Affected by this issue is the function DecideJev of the file internal/hitl/jev.go of the component HITL Approval Audit Agent. This manipulation causes incorrect authorization. Remote exploitation of the attack is possible.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144910

### CVE-2026-144911 — LOW (CVSS: 2.1)

- Published: 2026-12-05T07:17:31.990
- Description: A security vulnerability has been detected in Bytedance DeerFlow 2.1.0/2.2.0. This affects the function safe_app_config of the file backend/packages/harness/deerflow/authz/sandbox_authz.py of the component Sandbox Authorization Gate. Such manipulation leads to improper authorization. The attack can be executed remotely. The exploit has been disclosed publicly and may be used. The name of the patch is ae871431a2e38febba5567c37a27b644febbd7d4. It is best practice to apply a patch to resolve this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144911

### CVE-2026-144912 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-05T07:17:32.340
- Description: A vulnerability was detected in SourceCodester Online Clothing Store 1.0. This vulnerability affects unknown code of the file check.php. Performing a manipulation of the argument hello results in sql injection. The attack is possible to be carried out remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144912

### CVE-2026-144913 — LOW (CVSS: 2.1)

- Published: 2026-12-05T07:17:32.687
- Description: A flaw has been found in Youzan ZanProxy 5.0/5.1.0. This issue affects the function init of the file src/core/manager/controller/socket.ts of the component Manager Service. Executing a manipulation can lead to information disclosure. The attack may be performed from remote. The exploit has been published and may be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144913

### CVE-2026-137271 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T08:16:49.047
- Description: The NEX-Forms – Ultimate WordPress Form Builder plugin for WordPress is vulnerable to SQL Injection via the 'search_params' parameter of the get_table_records AJAX action in all versions up to, and including, 9.3.4. This is due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query — the parameter is JSON-decoded after str_replace() strips every backslash added by esc_sql(), and the resulting array elements are interpolated between backtick identifier delimiters that esc_sql() does not escape, allowing an attacker to break out of the identifier context. This makes it possible for authenticated attackers, with Administrator-level access and above, to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137271

### CVE-2026-144035 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T08:16:49.337
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in A.H.C. Waasdorp Simple Google Calendar Outlook Events Block Widget simple-google-icalendar-widget allows Stored XSS.This issue affects Simple Google Calendar Outlook Events Block Widget: from n/a before 3.3.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144035

### CVE-2026-116760 — HIGH (CVSS: 7.2)

- Published: 2026-12-05T09:17:10.273
- Description: The The Plus Addons for Elementor – Mega Menu, Header Footer, Post Grid, AI Widgets & Templates plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'replytocom' parameter in all versions up to, and including, 6.6.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The attacker-supplied payload is stored unauthenticated by exploiting WordPress core's pingback auto-approval mechanism, which allows a crafted XML-RPC pingback to persist a format-specifier-bearing string as the comment_author field without any capability check or nonce verification.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-116760

### CVE-2026-125772 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:11.387
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in VillaTheme WPBulky wpbulky-wp-bulk-edit-post-types allows Stored XSS.This issue affects WPBulky: from n/a before 1.2.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125772

### CVE-2026-128105 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-05T09:17:11.580
- Description: The Forumax – AI Powered Advanced Community Forum Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'nickname' parameter in all versions up to, and including, 2.5.2 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload bypasses sanitize_text_field by using HTML entity encoding (e.g., &lt;img&gt;), which the sanitizer preserves, and the mXSS sink then decodes and executes at render time without any additional user interaction beyond page load.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128105

### CVE-2026-128324 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:11.797
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Melapress MelaPress Login Security melapress-login-security allows DOM-Based XSS.This issue affects MelaPress Login Security: from n/a before 2.4.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128324

### CVE-2026-129138 — HIGH (CVSS: 7.2)

- Published: 2026-12-05T09:17:11.983
- Description: The Fluent Forms – Customizable Contact Forms, Survey, Quiz, & Conversational Form Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via context-insensitive SmartCode substitution in same-page payment confirmation messages in all versions up to, and including, 6.2.17 due to insufficient sanitization of the composed confirmation message. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses the reusable Stripe hosted-checkout success URL that re-renders the stored submission. This requires the Pro Payments module with Stripe Hosted Checkout enabled (Embedded Checkout disabled) and a same-page confirmation message that places an {inputs.*} SmartCode inside an HTML attribute.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129138

### CVE-2026-130645 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:12.187
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ILLID Advanced Woo Labels advanced-woo-labels allows Stored XSS.This issue affects Advanced Woo Labels: from n/a before 2.56.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130645

### CVE-2026-131693 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-05T09:17:12.373
- Description: The BSK PDF Manager plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'bsk_pdfm_pub_upload_file[name]' parameter in all versions up to, and including, 3.8.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires the site to have public/guest uploads enabled with the upload shortcode in place, an administrator to publish the submitted draft document, and the PDF list rendered using the link_only=yes show_date=yes date_before_title=yes shortcode attributes — the default shortcode variant escapes the title and is not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131693

### CVE-2026-131735 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:12.580
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HTMega HT Mega ht-mega-for-elementor allows Stored XSS.This issue affects HT Mega: from n/a before 3.2.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131735

### CVE-2026-133832 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:12.777
- Description: Missing Authorization vulnerability in Brainstorm Force SureDash suredash allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects SureDash: from n/a before 1.13.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133832

### CVE-2026-134940 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:12.960
- Description: Insertion of Sensitive Information Into Sent Data vulnerability in Arraytics Booktics booktics allows Retrieve Embedded Sensitive Data.This issue affects Booktics: from n/a before 1.0.33.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134940

### CVE-2026-134966 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-05T09:17:13.143
- Description: Missing Authorization vulnerability in ThimPress LearnPress learnpress allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects LearnPress: from n/a before 4.5.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134966

### CVE-2026-134967 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:13.327
- Description: Missing Authorization vulnerability in ThimPress LearnPress learnpress allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects LearnPress: from n/a before 4.5.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134967

### CVE-2026-134976 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:13.510
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in ILLID Advanced Woo Search advanced-woo-search allows Code Injection.This issue affects Advanced Woo Search: from n/a before 3.75.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134976

### CVE-2026-134977 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:13.690
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Meow Apps AI Engine ai-engine allows Code Injection.This issue affects AI Engine: from n/a before 3.9.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134977

### CVE-2026-135007 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:13.867
- Description: Missing Authorization vulnerability in LA-Studio LA-Studio Element Kit for Elementor lastudio-element-kit allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects LA-Studio Element Kit for Elementor: from n/a before 1.6.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135007

### CVE-2026-135014 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:14.047
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in LA-Studio LA-Studio Element Kit for Elementor lastudio-element-kit allows Code Injection.This issue affects LA-Studio Element Kit for Elementor: from n/a before 1.6.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135014

### CVE-2026-135045 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:14.220
- Description: Missing Authorization vulnerability in VeronaLabs Slimstat Analytics wp-slimstat allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Slimstat Analytics: from n/a before 6.1.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135045

### CVE-2026-135647 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-05T09:17:14.400
- Description: The FeedWordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the '<item><link>' parameter in all versions up to, and including, 2026.1030 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the target site to already have a feed subscription configured pointing to an attacker-controlled feed, and a privileged user (editor or administrator) must open the affected syndicated post's edit screen and click the rendered link for the injected script to execute. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135647

### CVE-2026-135652 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-05T09:17:14.597
- Description: The FV Flowplayer Video Player plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'fv_player_videos[_fv_player_user_video][] (splash attr inside the stored [fvplayer] shortcode)' parameter in all versions up to, and including, 7.5.57.7212 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the plugin's profile-video option to be enabled; the preview nonce needed to authenticate the AJAX save request is printed on every logged-in user's profile page, making it accessible to any Subscriber.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135652

### CVE-2026-135841 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:14.830
- Description: Missing Authorization vulnerability in Brainstorm Force SureDash suredash allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects SureDash: from n/a before 1.13.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135841

### CVE-2026-135856 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:15.010
- Description: Missing Authorization vulnerability in Brainstorm Force CartFlows cartflows allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects CartFlows: from n/a before 3.4.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135856

### CVE-2026-135909 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:15.190
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in HTMega HT Mega ht-mega-for-elementor allows Code Injection.This issue affects HT Mega: from n/a before 3.2.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135909

### CVE-2026-135921 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:15.363
- Description: Missing Authorization vulnerability in HTMega HT Mega ht-mega-for-elementor allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects HT Mega: from n/a before 3.2.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135921

### CVE-2026-135924 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:15.540
- Description: Missing Authorization vulnerability in Meow Apps AI Engine ai-engine allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects AI Engine: from n/a before 3.9.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135924

### CVE-2026-135946 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:15.713
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThimPress LearnPress learnpress allows Stored XSS.This issue affects LearnPress: from n/a before 4.5.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135946

### CVE-2026-135947 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:15.890
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in VillaTheme Photo Reviews for WooCommerce woo-photo-reviews allows Code Injection.This issue affects Photo Reviews for WooCommerce: from n/a before 1.2.34.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135947

### CVE-2026-135954 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-05T09:17:16.070
- Description: Missing Authorization vulnerability in ThimPress LearnPress learnpress allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects LearnPress: from n/a before 4.5.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135954

### CVE-2026-135955 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-05T09:17:16.250
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HTMega HT Mega ht-mega-for-elementor allows Stored XSS.This issue affects HT Mega: from n/a before 3.2.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135955

### CVE-2026-135963 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-05T09:17:16.430
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in ThimPress LearnPress learnpress allows Code Injection.This issue affects LearnPress: from n/a before 4.5.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135963
