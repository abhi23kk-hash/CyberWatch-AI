# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-10 05:09 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-141270 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-03T05:19:09.803
- Description: The Transliterator – Multilingual and Multi-script Text Conversion plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'img_attributes' parameter in all versions up to, and including, 2.5.19 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141270

### CVE-2026-142687 — LOW (CVSS: 2.1)

- Published: 2026-12-03T05:19:10.763
- Description: A vulnerability was identified in YunaiV ruoyi-vue-pro up to 2026.10. This vulnerability affects the function deleteUser/deleteUserList/importUserList of the file AdminUserServiceImpl.java of the component yudao-module-system. Such manipulation leads to session expiration. It is possible to launch the attack remotely. The exploit is publicly available and might be used. Upgrading to version 2026.11 is able to resolve this issue. The name of the patch is e09a9c20663465970705c1ae44f7313491cfc24a. The affected component should be upgraded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142687

### CVE-2026-142688 — LOW (CVSS: 2.1)

- Published: 2026-12-03T05:19:11.037
- Description: A security flaw has been discovered in YunaiV ruoyi-vue-pro up to 2026.10. This issue affects the function updatePriceDecr of the file BrokerageUserMapper.java of the component Brokerage Withdrawal Handler. Performing a manipulation results in time-of-check time-of-use. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 2026.11 is capable of addressing this issue. The patch is named 64d68433ed77ccdde6b1652845d2d1efc1d08ca7. It is suggested to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142688

### CVE-2026-103326 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-03T06:17:55.530
- Description: The Netgíró Payment Gateway for WooCommerce WordPress plugin through 5.1.3 does not verify the authenticity of incoming payment notifications before updating order statuses, allowing unauthenticated attackers to force arbitrary orders into a failed state, and, on stores where the gateway secret is left at its empty default, to cancel orders or mark them as paid.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103326

### CVE-2026-103516 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-03T06:17:56.957
- Description: The HuCommerce | Magyar kiegészítések WooCommerce webáruházakhoz WordPress plugin through 2026.2.3 does not have CSRF checks in place when deleting a product's stored price history, allowing attackers to make a logged-in administrator erase that history via a CSRF attack.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103516

### CVE-2026-111944 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-03T06:17:57.070
- Description: The Custom CSS and JS WordPress plugin through 1.0 does not sanitise or escape custom CSS and JavaScript stored as post meta before outputting it in the page head, allowing users with the contributor role and above to perform Stored Cross-Site Scripting attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111944

### CVE-2026-126333 — HIGH (CVSS: 7.4)

- Published: 2026-12-03T06:17:57.193
- Description: Incorrect Authorization vulnerability in ash-project ash allows an actor to read, update and destroy records that a policy forbids.

When a policy check cannot be decided up front or as a filter, Ash.Policy.Authorizer (lib/ash/policy/authorizer/authorizer.ex) runs its check/4 callback, which returns the records the check is true for. scenario_applies_to_record?/3 and scenario_impossible_by_data?/3 only asked whether a record was among them and ignored the value the policy needed. A policy that needs the check to be false, as forbid_if and authorize_unless do, therefore allowed exactly the records the check is true for and forbade the rest. Reads returned the records they should hide, and from 3.33.0 an update or destroy of a forbidden record succeeded.

This issue affects ash: from 3.4.44 before 3.39.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126333

### CVE-2026-133950 — HIGH (CVSS: 7.5)

- Published: 2026-12-03T06:17:57.590
- Description: The LearnPress – WordPress LMS Plugin for Create and Sell Online Courses plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.5.0 via deserialization of untrusted input . This makes it possible for authenticated attackers, with custom-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The serialized payload is persisted through the plugin's lp_courses table JSON column via the cb_save_course AJAX handler, meaning deserialization is triggered by anonymous visitors and does not require any further action by the attacker after the initial write.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133950

### CVE-2026-135701 — HIGH (CVSS: 7.4)

- Published: 2026-12-03T06:17:57.820
- Description: Incorrect Authorization vulnerability in ash-project ash allows an actor to read, update and destroy records that a runtime policy check forbids.

A policy check decided against the records (check/4) reads their attributes, but Ash did not always give it them. On a read that selected fewer attributes, Ash.Policy.Authorizer (lib/ash/policy/authorizer/authorizer.ex) passed the records with the other attributes as %Ash.NotLoaded{}, which is truthy. On an update or destroy, Ash.Can (lib/ash/can.ex) read the record again with an empty select, so on a data layer that honors select the check saw only the primary key and attribute defaults. A check that reads such an attribute decided on the placeholder or the default.

This issue affects ash: from 3.4.44 before 3.39.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135701

### CVE-2026-137159 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-03T06:17:58.013
- Description: Incorrect Authorization vulnerability in ash-project ash allows an actor to learn about related records they cannot read from which rows an atomic bulk update or destroy changes.

Ash.Actions.Update.Bulk (lib/ash/actions/update/bulk.ex) and Ash.Actions.Destroy.Bulk (lib/ash/actions/destroy/bulk.ex) authorized the query of an atomic bulk update or destroy with the resource's own read policy, but did not add the read policies of the related records its filter references. A read of the same query adds them, for relationship references from Ash.Query.filter_input/2 and for aggregates. A caller who controls the filter could therefore match rows on related data they cannot read, one condition at a time. The rows changed are rows the caller may change anyway.

This issue affects ash: from 2.17.20 before 3.39.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137159

### CVE-2026-137283 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-03T06:17:58.207
- Description: SHIRASAGI provided by SHIRASAGI Project contains a server-side request forgery vulnerability. An authenticated attacker may obtain information regarding internal networks accessible from the server running the product.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137283

### CVE-2026-140020 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-03T06:17:58.367
- Description: The Flexible Quantity & Price Calculator for WooCommerce plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 2.4.3 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for authenticated attackers, with author-level access and above, to create and publish arbitrary fq_template posts that override the price and quantity settings of any WooCommerce product, category, or tag they do not own, by injecting attacker-controlled product IDs and fq[price] pricing data into post meta. The nonce rendered on the fq_template edit screen (fq_save_template_nonce) is reachable by any Author-level user, making it a CSRF control rather than an authorization barrier, so it provides no meaningful restriction against this attack.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140020

### CVE-2026-142120 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-03T06:17:58.550
- Description: A flaw was found in KubeMacPool. The mutating admission webhooks do not authenticate the caller. A user who can run a pod in the cluster can cause the service to reserve MAC addresses for objects that are never created. Reservations made through the pod webhook remain until the KubeMacPool process is restarted. The webhooks fail closed, so once allocation fails, creation of KubeVirt virtual machines is rejected. Existing virtual machines continue to run.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142120

### CVE-2026-142689 — LOW (CVSS: 2.1)

- Published: 2026-12-03T06:17:58.750
- Description: A weakness has been identified in YunaiV ruoyi-vue-pro up to 2026.10. Impacted is the function createPointRecord of the file MemberPointRecordServiceImpl.java of the component Mall Member Point Deduction. Executing a manipulation can lead to race condition. The attack can be launched remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 2026.11 is recommended to address this issue. This patch is called 64d68433ed77ccdde6b1652845d2d1efc1d08ca7. Upgrading the affected component is recommended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142689

### CVE-2026-142690 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-03T06:17:58.953
- Description: A vulnerability was detected in mage-ai Mage AI up to 0.9.81. The impacted element is the function create of the file mage_ai/api/resources/ProjectResource.py of the component Project Creation API. The manipulation of the argument repo_path results in path traversal. The attack may be launched remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142690

### CVE-2026-142695 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-03T06:17:59.190
- Description: A vulnerability was found in Textpattern CMS up to 4.9.1. Affected is the function doTxpValidate of the file textpattern/include/txp_auth.php. Performing a manipulation results in authentication bypass using alternate channel. The attack is possible to be carried out remotely. The exploit has been made public and could be used. Upgrading to version 4.9.2 is able to address this issue. The affected component should be upgraded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142695

### CVE-2026-142696 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-03T06:17:59.400
- Description: A vulnerability was determined in Textpattern CMS up to 4.9.1. Affected by this vulnerability is the function file_download of the file textpattern/vendors/Textpattern/Tag/Syntax/File.php of the component File Download Tag. Executing a manipulation of the argument sort can lead to sql injection. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. Upgrading to version 4.9.2 addresses this issue. It is suggested to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142696

### CVE-2026-96905 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-03T06:18:00.133
- Description: The Participants Database WordPress plugin through 2.7.8.5 does not restrict the search field of its unauthenticated front-end list-search action to the fields an administrator marked searchable, letting unauthenticated attackers use it as a substring oracle over hidden fields, including the private record-access token, to reconstruct that token and then read and edit any participant's full record.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96905

### CVE-2026-96906 — MEDIUM (CVSS: 4.7)

- Published: 2026-12-03T06:18:00.253
- Description: The Participants Database WordPress plugin through 2.7.8.5 does not validate the destination of an image-field URL beyond a permissive check before passing an attacker-supplied absolute URL to a server-side image fetch when a record is rendered, allowing unauthenticated attackers to make the server issue requests to internal hosts it cannot otherwise reach.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96906

### CVE-2026-96907 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-03T06:18:00.363
- Description: The Participants Database WordPress plugin through 2.7.8.5 does not restrict which fields can be written through its public signup form, allowing unauthenticated users to update the values of any existing record, including protected moderation and internal audit fields, by matching an existing record's email address.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96907

### CVE-2026-96908 — MEDIUM (CVSS: 4.1)

- Published: 2026-12-03T06:18:00.470
- Description: The Participants Database WordPress plugin through 2.7.8.5 does not adequately sanitise and escape a parameter used to build a SQL query in its Manage Fields group-reorder action, allowing users with the Participants Database WordPress plugin through 2.7.8.5's administrator-level access to perform SQL injection attacks reaching data outside the Participants Database WordPress plugin through 2.7.8.5's own tables.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-96908

### CVE-2026-126004 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-03T07:17:17.000
- Description: The JS Help Desk – AI-Powered Support & Ticketing System plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'jsticket_message' parameter in all versions up to, and including, 5.0.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful execution requires an administrator to open the injected ticket and click the attacker-authored attachment link, which triggers VenoBox to interpolate the crafted href into the page and fire the injected script in the authenticated administrator origin. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126004

### CVE-2026-126030 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-03T07:17:18.517
- Description: The Wishlist Member plugin for WordPress is vulnerable to Reflected Cross-Site Scripting via the 'verification_code / request_token' parameter in all versions up to, and including, 3.37.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that execute if they can successfully trick a user into performing an action such as clicking on a link. The vulnerable code exists within a bundled PayPal Merchant SDK sample file (GetAccessToken.php) that is left publicly reachable under wp-content without any plugin-side access restriction, nonce verification, or capability check.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126030

### CVE-2026-128098 — HIGH (CVSS: 7.2)

- Published: 2026-12-03T07:17:18.840
- Description: The AcyMailing – An Ultimate Newsletter Plugin and Marketing Automation Solution for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'HTTP_USER_AGENT' parameter in all versions up to, and including, 11.1.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires a valid mail_id and user_id pair from a newsletter legitimately delivered to an email address the attacker controls, which is obtained through normal campaign receipt without any identifier guessing.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128098

### CVE-2026-132623 — HIGH (CVSS: 7.2)

- Published: 2026-12-03T07:17:19.297
- Description: The WP Hotel Booking plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'thimpress_hotel_booking_1 (JSON cart cookie; attacker payload lives in the child item's `id` field)' parameter in all versions up to, and including, 2.3.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit is possible because the legacy unsigned cookie branch requires no signature verification, the guest-checkout nonce is publicly available on the checkout page, and guest checkout is enabled by default — meaning any unauthenticated visitor can submit a crafted cart cookie through the standard AJAX checkout flow.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132623

### CVE-2026-132785 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-03T07:17:19.603
- Description: The Themify Popup plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'popup_show' parameter in all versions up to, and including, 1.4.9 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132785

### CVE-2026-133407 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-03T07:17:19.953
- Description: The Unlimited Elements for Elementor plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'ucfont_<param>__custom (inside _elementor_data settings)' parameter in all versions up to, and including, 2.0.29 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload bypasses wp_kses_post filtering applied at save time because it requires no angle brackets — a double-quote character is sufficient to break out of the style="" attribute and inject arbitrary event-handler attributes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133407

### CVE-2026-133924 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-03T07:17:20.433
- Description: The Customer Email Verification for WooCommerce – OTP Verification, Block Fake Signups plugin for WordPress is vulnerable to unauthorized modification of data and loss of availability in versions up to, and including, 2.8.7 This is due to the cev_resend_verification_email() function being hooked to the front-end `wp` action and performing privileged state changes on an arbitrary user account identified solely by base64-encoding a user ID from the `cev_redirect_limit_resend` GET parameter, with no nonce, capability check, or ownership check. This makes it possible for unauthenticated attackers to repeatedly overwrite any unverified user's `cev_email_verification_pin` user meta (denying verification) and to dispatch unlimited verification emails to that user from the store's mailer (email flooding/mail-bombing).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133924

### CVE-2026-134061 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-03T07:17:20.860
- Description: The Themify Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data (JSON: mod_settings.overlap_image_feature)' parameter in all versions up to, and including, 7.8.6 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134061

### CVE-2026-134062 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-03T07:17:21.140
- Description: The Themify Builder plugin for WordPress is vulnerable to unauthorized access of data due to a missing capability check on the builder_import_submit_ajaxify() function in versions up to, and including, 7.8.6. The handler verifies current_user_can('edit_post', $_POST['bid']) only against the attacker's OWN post ID, while iterating over an attacker-supplied $_POST['data'] array of post IDs and returning each post's _themify_builder_settings_json builder data and tbp_custom_css via ThemifyBuilder_Data_Manager::get_data() and get_post_meta(), neither of which performs a per-post capability check. This makes it possible for authenticated attackers, with contributor-level access and above, to read the full builder content and custom CSS of arbitrary posts — including other users' draft, pending, and private posts — and, when legacy builder data is present, to trigger a database write on posts they cannot edit.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134062

### CVE-2026-135268 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-03T07:17:21.453
- Description: The WP Hotel Booking plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'label_field_date (also label_field_check_out, label_field)' parameter in all versions up to, and including, 2.3.6 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Elementor's kses_post_deep sanitization is bypassed because the attribute-breakout payload contains no HTML tags at save time, allowing it to be stored unmodified and later parsed by the browser as injected attributes when rendered into a double-quoted placeholder attribute.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135268

### CVE-2026-136481 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-03T07:17:21.807
- Description: The SupportCandy – Helpdesk, Support Ticket System & AI Chatbot plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'description' parameter in all versions up to, and including, 3.5.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload does not execute on page load; it requires a SupportCandy agent to click the attacker-planted .wpsc-qf-btn element while viewing the stored ticket in wp-admin, and guest ticket submission is enabled by default, making the initial vector trivially reachable by unauthenticated visitors. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136481

### CVE-2026-136893 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-03T07:17:22.140
- Description: The Author Avatars List/Block plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'user_email' parameter in all versions up to, and including, 2.2.1 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires that an administrator has placed the [show_avatar] shortcode with show_email="1" referencing the attacker's user ID in page or post content, and the XSS payload is triggered when any user loads that page and hovers the generated mailto link. Exploitation by attackers with subscriber-level access and above requires that an administrator/editor has published content containing [show_avatar id="<subscriber_id>" show_email="1"] (or the equivalent block) referencing the attacker's user id. On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136893

### CVE-2026-137101 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-03T07:17:22.530
- Description: The WP Photo Album Plus plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 9.3.07.003. This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for authenticated attackers, with subscriber-level access and above, to overwrite the retained high-resolution source JPEG of any existing published photo in a public album with attacker-controlled image bytes, replacing what is served at that photo's lightbox and hi-res URL for all site visitors. This is exploitable only when the User Uploads feature is enabled and at least one public album exists; the attacker must supply a multipart filename matching an existing photo's basename in that album, which is readable from the gallery and lightbox source URLs. Exploitation by attackers with subscriber-level access and above requires that wP Photo Album Plus Settings → Enable User uploads must be on (wppa_user_upload_on=yes, default no), the target album must be owned by '--- public ---', and an existing photo with a basename known/guessable to the attacker must already live in that album. On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137101

### CVE-2026-137124 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-03T07:17:22.833
- Description: The WP Photo Album Plus plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data.comment' parameter in all versions up to, and including, 9.3.07.003 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The double-encoded entity bypass works because wp_kses_post() and esc_js() both preserve the stored &amp;amp;#39; value intact, and it is only the subsequent wppa_compress_html() rewrite pass that collapses it to a browser-decoded literal single quote capable of breaking out of the JavaScript string. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137124
