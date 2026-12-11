# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-11 07:13 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-120376 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-04T07:17:26.583
- Description: An **out-of-bounds read** flaw has been found in the process_host_announce() function in source3/nmbd/nmbd_incomingdgrams.c of the NetBIOS browse handling in the **Samba** package. The function reads the announcement comment without checking that the comment is inside the datagram. The read continues until it finds a zero byte. The same missing check applies to a local master announcement. A network attacker or user who can reach nmbd can send one datagram to UDP port 138 and nmbd can stop and stay stopped until it is started again, leading to a denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120376

### CVE-2026-128360 — LOW (CVSS: 2.1)

- Published: 2026-12-04T07:17:29.003
- Description: Incorrect Authorization vulnerability in ash_sql allows a caller in a multitenant application to receive aggregate values computed from another tenant's rows.

An aggregate can be given a tenant with the tenant option of Ash.Query.aggregate/5. AshSql.Aggregate.Lateral.add_aggregates/6 read only part of such an aggregate in that tenant. A field that is an aggregate or calculation, and what the aggregate's filter and sort refer to, were read in the tenant of the enclosing query, and with no tenant on that query they were read across every tenant. Aggregates over the same relationship were grouped into one lateral join without regard to their tenants, and with strategy(:context) multitenancy the aggregate was read in the schema of the enclosing query.

This issue affects ash_sql: from 0.1.0 before 0.9.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128360

### CVE-2026-139967 — MEDIUM (CVSS: 6.7)

- Published: 2026-12-04T07:17:29.423
- Description: Insertion of Sensitive Information into Log File vulnerability in team-alembic ash_authentication allows a reader of the audit log to sign in as any user who has signed in with an API key.

The audit_log add-on records every public argument of an audited action that is not marked sensitive?. The API key sign-in action written by mix ash_authentication.add_strategy.api_key, the API keys guide and the usage rules declares api_key without sensitive?, and nothing required it, so every API key sign-in, including each request AshAuthentication.Strategy.ApiKey.Plug authenticates, stored the plaintext key in the entry's extra_data. The application keeps only key hashes, but anyone who can read the audit table, its backups or an admin view of it obtains working keys. Magic link and confirmation tokens, one-time passwords, and TOTP and recovery codes were stored the same way when the action did not mark them sensitive.

This issue affects ash_authentication: from 4.12.0 before 4.15.2 and from 5.0.0-rc.0 before 5.0.0-rc.19.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139967

### CVE-2026-140436 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-04T07:17:29.707
- Description: Improper Restriction of Recursive Entity References vulnerability in YamlElixir.Mapper in KamilLelonek yaml_elixir allows an attacker to exhaust the memory of the BEAM node via a YAML document with nested anchors and aliases.

yamerl resolves each alias to the term of its anchor, so the parsed document stays as small as the input. YamlElixir.Mapper.process/2 in lib/yaml_elixir/mapper.ex walks that document as a tree and builds a new copy of the anchored node for every alias. With nested anchors, the size of the result grows exponentially with the nesting depth. All YamlElixir.read_* functions are affected with their default options.

This issue affects yaml_elixir: from 0.0.1 before 2.13.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140436

### CVE-2026-140867 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-04T07:17:30.140
- Description: Incorrect authorization vulnerability in Ash allows an actor to read counts, sums and attribute values of related records they cannot read via aggregates.

Ash.Actions.Read (lib/ash/actions/read/read.ex) authorized an aggregate in two passes. Ash.Filter.relationship_filters/7 built a policy filter for each relationship it found an aggregate reading, and authorize_aggregate/11 looked each filter up and applied none when it found none. An aggregate the first pass did not reach ran without its destination's read policy. That covered an aggregate or calculation given as the field: of Ash.aggregate/3, the aggregates inside a calculation used as an aggregate's field, an aggregate in another aggregate's filter, sort or join filter, and an aggregate in a combination or in the sort of an atomic bulk update or destroy. Ash.count/2, Ash.exists/2 and Ash.aggregate/3 also ignored a read policy that is decided against the records, and an aggregate reached on these paths over a multitenant resource required no tenant.

This issue affects ash: from 2.17.22 before 3.39.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140867

### CVE-2026-144735 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-04T07:17:31.090
- Description: The S-HR Human Resource Management System developed by Interinfo has a Stored Cross-Site Scripting vulnerability. Authenticated remote attackers can upload HTML attachments via a specific function, resulting in the execution of malicious JavaScript code when a user opens the attachment link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144735

### CVE-2026-144736 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T07:17:31.380
- Description: The S-HR Human Resource Management System developed by Interinfo has an Arbitrary File Read vulnerability. Authenticated remote attackers can exploit Absolute Path Traversal to download arbitrary system files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144736

### CVE-2026-105939 — LOW (CVSS: 2.7)

- Published: 2026-12-04T09:17:04.080
- Description: An uncontrolled resource consumption vulnerability in the Qt QWebSocket and QWebSocketServer classes of the Qt WebSockets module.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105939

### CVE-2026-118966 — HIGH (CVSS: 8.8)

- Published: 2026-12-04T09:17:04.453
- Description: A missing authentication vulnerability in the SSH server of Nokia SR Linux allows an unauthenticated attacker with adjacent network access to execute arbitrary system commands on the affected device. This issue affects SR Linux versions earlier than 24.10.9, 25.10.7 and 26.10.1 running on 7215 IXS, 7220 IXR and 7250 IXR hardware platforms.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118966

### CVE-2026-136044 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T09:17:04.887
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Responsive Filterable Portfolio responsive-filterable-portfolio allows Stored XSS.This issue affects Responsive Filterable Portfolio: from n/a through 1.0.28.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136044

### CVE-2026-136055 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-04T09:17:05.097
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Qode Interactive Qode Essential Addons qode-essential-addons allows Stored XSS.This issue affects Qode Essential Addons: from n/a before 1.6.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136055

### CVE-2026-137449 — HIGH (CVSS: 8.1)

- Published: 2026-12-04T09:17:05.277
- Description: Cross-Site request forgery (CSRF) vulnerability in DivvyDrive Bilişim Teknolojileri A.Ş. DivvyDrive allows Cross Site Request Forgery.

This issue affects DivvyDrive: from 4.8.3.2 before 4.8.3.13.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137449

### CVE-2026-138128 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T09:17:05.627
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Vertical News Scroller vertical-news-scroller allows Stored XSS.This issue affects Vertical News Scroller: from n/a through 1.33.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138128

### CVE-2026-138327 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-04T09:17:05.813
- Description: Missing Authorization vulnerability in myCred myCred mycred allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects myCred: from n/a before 4.0.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138327

### CVE-2026-141022 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:06.000
- Description: Missing Authorization vulnerability in VillaTheme Bopo – WooCommerce Product Bundle Builder bopo-woo-product-bundle-builder allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Bopo – WooCommerce Product Bundle Builder: from n/a before 1.2.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141022

### CVE-2026-141075 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-04T09:17:06.187
- Description: Missing Authorization vulnerability in Andy Moyle Church Admin church-admin allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Church Admin: from n/a before 5.1.16.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141075

### CVE-2026-141077 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:06.367
- Description: Missing Authorization vulnerability in Aguila Technologies WP Customer Area customer-area allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WP Customer Area: from n/a before 8.4.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141077

### CVE-2026-141078 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:06.547
- Description: Missing Authorization vulnerability in Slim & Dapper Theater for WordPress theatre allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Theater for WordPress: from n/a before 0.19.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141078

### CVE-2026-141084 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:06.730
- Description: Missing Authorization vulnerability in WPFunnels Team Mail Mint mail-mint allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Mail Mint: from n/a before 1.32.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141084

### CVE-2026-141085 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:06.917
- Description: Missing Authorization vulnerability in WPFunnels Team Mail Mint mail-mint allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Mail Mint: from n/a before 1.32.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141085

### CVE-2026-141086 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:07.117
- Description: Missing Authorization vulnerability in WPFunnels Team Mail Mint mail-mint allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Mail Mint: from n/a before 1.32.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141086

### CVE-2026-143985 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-04T09:17:07.620
- Description: Missing Authorization vulnerability in Booking Activities Team Booking Activities booking-activities allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Booking Activities: from n/a before 1.19.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143985

### CVE-2026-143990 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:07.807
- Description: Missing Authorization vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143990

### CVE-2026-143991 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:08.000
- Description: Missing Authorization vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143991

### CVE-2026-143994 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:08.227
- Description: Insertion of Sensitive Information into Externally-Accessible File or Directory vulnerability in BerqWP BerqWP searchpro allows Retrieve Embedded Sensitive Data.This issue affects BerqWP: from n/a before 5.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143994

### CVE-2026-143995 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-04T09:17:08.410
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPFunnels Team Product Feed Manager best-woocommerce-feed allows DOM-Based XSS.This issue affects Product Feed Manager: from n/a before 7.16.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143995

### CVE-2026-143996 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:08.603
- Description: Missing Authorization vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143996

### CVE-2026-143997 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:08.787
- Description: Missing Authorization vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143997

### CVE-2026-143998 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:08.983
- Description: Missing Authorization vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143998

### CVE-2026-143999 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-04T09:17:09.173
- Description: Missing Authorization vulnerability in HivePress HivePress Claim Listings hivepress-claim-listings allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects HivePress Claim Listings: from n/a before 1.1.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143999

### CVE-2026-144003 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-04T09:17:09.377
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DynamiApps Frontend Admin by DynamiApps acf-frontend-form-element allows Stored XSS.This issue affects Frontend Admin by DynamiApps: from n/a before 3.30.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144003

### CVE-2026-144004 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-04T09:17:09.587
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPFunnels Team WP VR wpvr allows Stored XSS.This issue affects WP VR: from n/a before 9.4.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144004

### CVE-2026-144022 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-04T09:17:09.807
- Description: Missing Authorization vulnerability in Blubrry Podcasting PowerPress Podcasting powerpress allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects PowerPress Podcasting: from n/a before 11.18.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144022

### CVE-2026-81131 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-04T09:17:10.250
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use of Hard-coded Cryptographic Key vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Information exposure.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-81131

### CVE-2026-81132 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-04T09:17:10.457
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-81132
