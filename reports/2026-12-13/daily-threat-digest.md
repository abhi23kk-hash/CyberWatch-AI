# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-13 05:41 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-104640 — MEDIUM (CVSS: 4.1)

- Published: 2026-12-06T06:17:13.310
- Description: The Gutenberg Block Editor Toolkit  WordPress plugin through 1.40.6 does not validate a user-supplied URL before using it in a server-side HTTP request and returns the response to the caller, allowing users with the Contributor role and above to perform SSRF attacks against internal services.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104640

### CVE-2026-111968 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-06T06:17:14.807
- Description: The Mail Subscribe List WordPress plugin through 2.1.10 does not perform CSRF checks when updating its widget configuration or when importing subscribers, allowing attackers to make a logged-in administrator carry out those actions through a crafted request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111968

### CVE-2026-118419 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T06:17:14.910
- Description: The WP Directory Kit WordPress plugin before 1.6.5 does not restrict the URL scheme of its Elementor button widgets' links and gives request data precedence over the stored widget configuration, allowing unauthenticated attackers to replace a button's link with a javascript: URI through a cross-site request, leading to Reflected Cross-Site Scripting against any visitor, including an administrator, who then clicks the button.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118419

### CVE-2026-119041 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-06T06:17:15.070
- Description: The WP Crowdfunding WordPress plugin through 2.2.2 does not verify that a requested user profile is intended to be public before returning it, allowing unauthenticated attackers to disclose registered users' names and contact details, including email address, phone number, fax, website and biography, by supplying an arbitrary user ID.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119041

### CVE-2026-128903 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-06T06:17:15.170
- Description: The Social News Center WordPress plugin through 0.0.8 does not have authorisation and CSRF checks when saving its Instagram application credentials, allowing unauthenticated users to overwrite them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128903

### CVE-2026-132060 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-06T06:17:15.270
- Description: The Webcomic WordPress plugin through 5.0.8 does not restrict the post statuses that can be requested through one of its AJAX actions available to unauthenticated users, allowing them to retrieve the artwork of draft, pending, scheduled and private comics.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132060

### CVE-2026-132067 — LOW (CVSS: 3.7)

- Published: 2026-12-06T06:17:15.370
- Description: The Amazon Product in a Post Plugin WordPress plugin through 5.2.2 does not check authorisation or a nonce before deleting a custom button configuration, allowing unauthenticated attackers who know a button's name to delete it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132067

### CVE-2026-13141 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-06T06:17:15.460
- Description: The Hostinger Tools WordPress plugin before 3.0.70 does not exclude a cloud authentication configuration file from its packaged release, leaving it in a publicly accessible directory and allowing unauthenticated users to disclose internal cloud infrastructure identifiers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-13141

### CVE-2026-136104 — HIGH (CVSS: 8.8)

- Published: 2026-12-06T09:18:36.727
- Description: Deserialization of Untrusted Data vulnerability in ServMask, Inc All-in-One WP Migration all-in-one-wp-migration allows Object Injection.This issue affects All-in-One WP Migration: from n/a before 7.114.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136104

### CVE-2026-145738 — MEDIUM (CVSS: 5.2)

- Published: 2026-12-06T09:18:37.120
- Description: The cweagans composer-patches (aka Composer Patches) plugin 2.0.0 for Composer allows local users to gain privileges by modifying patches stored in the /tmp/composer-patches or /tmp/patches directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145738

### CVE-2026-145754 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-06T09:18:37.403
- Description: less before 713 mishandles escape sequences. less -R is intended to filter escape sequences so that only safe or allow-listed ones reach the terminal. However, nesting an unsafe sequence inside an allowed one allows bypassing the filter, causing the unsafe sequence to reach the terminal and take effect. Whether the escape sequence is then honored depends on the terminal used. NOTE: this issue exists because of a CVE-2022-46663 regression.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145754

### CVE-2026-145755 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-06T09:18:37.660
- Description: The OpenSAML C++ library before 3.3.2, as used by the Shibboleth Service Provider (e.g., before 3.6.1 on Windows), combines message processing and security features in a way that lets an unauthenticated remote attacker submit forged SAML assertions to the SAML 2 Enhanced Client/Proxy (ECP) endpoint, which is enabled by default. The forged messages can appear to come from any trusted Identity Provider and contain any attacker-chosen data, letting the attacker create a session and bypass access controls on protected resources. A similar flaw in the SOAP endpoint(s) allows forged messages such as logout requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145755

### CVE-2026-136756 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-06T12:18:01.053
- Description: Text::Minify::XS versions from 0.3.0 before 0.7.10 for Perl have a heap buffer overflow in minify on malformed UTF-8 when utf8 warnings are disabled.

Text::Minify::XS removes indentation and trailing whitespace from multi-line text.

With utf8 warnings disabled in the calling scope, a malformed byte decodes to a replacement character that takes more bytes to encode than were read, overflowing the output buffer, which is sized to the input. minify_utf8 is an alias for minify.

The fix for CVE-2026-7040 in version 0.7.8 rejects malformed UTF-8 only when perl reports a decoding error, which it does only when utf8 warnings are enabled.

An application that minifies untrusted text with utf8 warnings disabled, for example under "no warnings", allows heap corruption and a crash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136756

### CVE-2026-145760 — HIGH (CVSS: 7.5)

- Published: 2026-12-06T12:18:02.540
- Description: Text::Minify::XS versions before 0.7.10 for Perl terminate the process when minify is called with a number or a reference.

Text::Minify::XS removes indentation and trailing whitespace from multi-line text.

minify and minify_ascii read the argument's string buffer directly, without converting a number or reference first. For such an argument the pointer and length are meaningless, and the call exits with an "Out of memory" error, or crashes, which eval cannot catch. minify_utf8 is an alias for minify.

An attacker who can send a number or a JSON boolean where an application expects a string, for example in a JSON request body passed to minify, can terminate the process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145760

### CVE-2026-135978 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:12.617
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPExperts Quick Contact Form quick-contact-form allows Stored XSS.This issue affects Quick Contact Form: from n/a before 8.2.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135978

### CVE-2026-136102 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:13.773
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Kubio AI Page Builder kubio allows Stored XSS.This issue affects Kubio AI Page Builder: from n/a before 1.0.121.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136102

### CVE-2026-136111 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-06T13:17:13.963
- Description: Missing Authorization vulnerability in Liquid Web, LLC Orderable orderable allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Orderable: from n/a through 1.21.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136111

### CVE-2026-137890 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:14.177
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Vertice vertice allows Stored XSS.This issue affects Vertice: from n/a before 1.0.111.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137890

### CVE-2026-137891 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:14.380
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Mistify mistify allows Stored XSS.This issue affects Mistify: from n/a before 1.0.40.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137891

### CVE-2026-137892 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:14.587
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Rufous rufous allows Stored XSS.This issue affects Rufous: from n/a before 1.0.92.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137892

### CVE-2026-137983 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:14.770
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Teluro teluro allows Stored XSS.This issue affects Teluro: from n/a before 1.0.81.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137983

### CVE-2026-137984 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:14.950
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Silverstorm silverstorm allows Stored XSS.This issue affects Silverstorm: from n/a before 1.0.43.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137984

### CVE-2026-138323 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:15.130
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Arraytics WPCafe wp-cafe allows Stored XSS.This issue affects WPCafe: from n/a before 3.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138323

### CVE-2026-141090 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:15.313
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Iulia Cazan Latest Post Shortcode latest-post-shortcode allows Reflected XSS.This issue affects Latest Post Shortcode: from n/a through 14.3.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141090

### CVE-2026-143986 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-06T13:17:15.513
- Description: Missing Authorization vulnerability in Booking Activities Team Booking Activities booking-activities allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Booking Activities: from n/a before 1.19.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143986

### CVE-2026-143992 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-06T13:17:15.800
- Description: Missing Authorization vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143992

### CVE-2026-143993 — HIGH (CVSS: 7.7)

- Published: 2026-12-06T13:17:15.997
- Description: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in WPFunnels Team Product Feed Manager best-woocommerce-feed allows Path Traversal.This issue affects Product Feed Manager: from n/a before 7.16.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143993

### CVE-2026-144000 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-06T13:17:16.183
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Stored XSS.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144000

### CVE-2026-144002 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:16.363
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPManageNinja FluentCart fluent-cart allows DOM-Based XSS.This issue affects FluentCart: from n/a before 2.3.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144002

### CVE-2026-144007 — HIGH (CVSS: 8.8)

- Published: 2026-12-06T13:17:16.543
- Description: Cross-Site Request Forgery (CSRF) vulnerability in EventPrime EventPrime eventprime-event-calendar-management allows Cross Site Request Forgery.This issue affects EventPrime: from n/a before 4.4.1.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144007

### CVE-2026-144008 — HIGH (CVSS: 8.8)

- Published: 2026-12-06T13:17:16.740
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Arraytics WPCafe wp-cafe allows Cross Site Request Forgery.This issue affects WPCafe: from n/a before 3.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144008

### CVE-2026-144009 — HIGH (CVSS: 8.8)

- Published: 2026-12-06T13:17:16.917
- Description: Cross-Site Request Forgery (CSRF) vulnerability in ThemeAtelier Chat Help chat-help allows Cross Site Request Forgery.This issue affects Chat Help: from n/a before 3.8.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144009

### CVE-2026-144016 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:17.097
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pektsekye Simple Product Options for WooCommerce product-options-for-woocommerce allows Stored XSS.This issue affects Simple Product Options for WooCommerce: from n/a before 1.0.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144016

### CVE-2026-144021 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T13:17:17.280
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in weDevs Appsero Helper appsero-helper allows Reflected XSS.This issue affects Appsero Helper: from n/a before 1.3.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144021

### CVE-2026-144026 — HIGH (CVSS: 8.8)

- Published: 2026-12-06T13:17:17.607
- Description: Cross-Site Request Forgery (CSRF) vulnerability in WP Travel Engine WP Travel Engine wp-travel-engine allows Cross Site Request Forgery.This issue affects WP Travel Engine: from n/a before 6.9.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144026
