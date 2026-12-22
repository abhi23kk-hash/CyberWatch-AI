# Critical Vulnerability Watch

Generated: 2026-12-22 11:54 UTC
Records included: 58

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-10541 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:42.477
- Description: A SQL vulnerability exists in the MACH SCM server that may allow an attacker to submit a specially crafted SQL query using a malicious authenticated WCF client. Successful exploitation could lead to unauthorized database access and remote code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-10541

### CVE-2026-113467 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:43.513
- Description: Incorrect Authorization (tenant isolation bypass) in GORM DISCRIMINATOR multi-tenancy (grails-datamapping-core, grails-data-hibernate5-core and grails-data-hibernate7-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows a remote attacker to read the data of every tenant through GORM for Hibernate and, where the application binds request data to a multi-tenant domain object, to create records in other tenants or move records there via a request that the application's TenantResolver resolves to the name of the default connection source, "DEFAULT" in Grails 7 and "default" in Grails 8, which GORM treated as running without a tenant, for example a request for the host DEFAULT.example.com (default.example.com in Grails 8) or for a host name without a dot with SubDomainTenantResolver. In 8.0.0-M6 through 8.0.0, with a numeric tenant id, GORM for MongoDB, GORM for Neo4j and the in-memory datastore read and wrote the tenant 0 instead.

Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.

Earlier GORM releases distributed separately from Apache Grails, from GORM 6.0.0 (Grails 3.2.0) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113467

### CVE-2026-113634 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-15T12:19:43.650
- Description: Incorrect Authorization (tenant isolation bypass) in GORM for Hibernate DISCRIMINATOR multi-tenancy (grails-data-hibernate5-core and grails-data-hibernate7-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows a remote attacker who is a user of one tenant to read the instances of other tenants via an id that the application passes to load or proxy, or via a collection of a multi-tenant entity that the tenant filter did not restrict: one that Hibernate loaded lazily in a session where no query had restricted the tenant or after Tenants.withoutId, fetched by join with an instance loaded by id, fetched by join through another association or, on Hibernate 5, by a criteria query on an entity that isn't multi-tenant, or a many-to-many collection.

Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.

Earlier GORM for Hibernate releases distributed separately from Apache Grails, from GORM 6.0.0 (Grails 3.2.0) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113634

### CVE-2026-113635 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:43.770
- Description: Incorrect Authorization (tenant isolation bypass) in GORM DISCRIMINATOR multi-tenancy (grails-datamapping-core, grails-data-hibernate5-core and grails-data-hibernate7-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows an unauthenticated remote attacker to create records in any tenant where the application binds request data to a multi-tenant domain object and, in 8.0.0-M6 through 8.0.0 with GORM for MongoDB, GORM for Neo4j or the in-memory datastore, to read the data of every tenant via a request for which the application's TenantResolver returns null, as one that reads the tenant from the logged-in user does for an anonymous request, which GORM did not treat as a missing tenant.

Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.

Earlier GORM releases distributed separately from Apache Grails, from GORM 6.0.4 (Grails 3.2.3) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113635

### CVE-2026-113636 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-15T12:19:43.907
- Description: Authorization Bypass Through User-Controlled Key (tenant isolation bypass) in GORM DISCRIMINATOR multi-tenancy lookups by id (grails-datamapping-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows a remote attacker who is a user of one tenant to read the instances of other tenants and, where the application updates or deletes the instance it looked up, to change or delete them via an id passed to get, read, exists, load or proxy on GORM for MongoDB and the in-memory datastore, or to getAll on the in-memory datastore and, in 8.0.0-M6 through 8.0.0, GORM for Neo4j, which looked the instance up by its key without restricting it to the current tenant. GORM for Hibernate is not affected.

Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.

Earlier GORM releases distributed separately from Apache Grails, from GORM for MongoDB 6.0.0 (Grails 3.2.0) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-113636

### CVE-2026-118031 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-15T12:19:44.520
- Description: Missing Authorization vulnerability in the security filter chain initialization in Apache Grails Spring Security from 7.0.0-M4 before 7.0.18, from 7.1.0 before 7.1.8, from 7.2.0 before 7.2.5, and from 8.0.0-M1 before 8.0.1 on embedded servlet containers allows an unauthenticated remote attacker to access endpoints protected by @Secured annotations, static rules or Requestmap entries via HTTP requests sent during application startup, before the plugin has built its security filter chains.



This issue also affects org.grails.plugins:spring-security-core from 5.0.0-RC1 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.




Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118031

### CVE-2026-120742 — HIGH (CVSS: 7.2)

- Published: 2026-12-15T12:19:45.117
- Description: The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.21 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the 'AMP Takeover (Beta)' option to be enabled in the plugin settings (Admin → AMP → Settings → General) for the AMP comment rendering path to be active, and the injected comment must be approved by a moderator before the payload is served to visitors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120742

### CVE-2026-123728 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:19:45.503
- Description: Improper limitation of a pathname to a restricted directory ('path traversal') in the ui.input_file file input in Posit Shiny for Python 0.2.1 before 1.10.0 allows a remote unauthenticated attacker to read any file readable by the application process via a crafted datapath value supplied in a WebSocket input message.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123728

### CVE-2026-126700 — HIGH (CVSS: 7.2)

- Published: 2026-12-15T12:19:45.943
- Description: The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.21 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the attacker's comment is auto-approved via WordPress's default 'previously approved comment author' policy, meaning the attacker must have had at least one prior approved comment on the site, and the targeted post must use the Page Builder Comments module.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126700

### CVE-2026-127144 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:19:46.133
- Description: djangorestframework-datatables by default does not allowlist the model fields usable for filtering and its main backend also allows filtering and ordering across model relations. This permits remote attackers to obtain sensitive information from the database via crafted request parameters corresponding to arbitrary schema fields (e.g. author__password), using differential responses as a boolean indicator for blind ORM injection with pattern-matching predicates such as ^abc.




This issue was fixed in version 0.8.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127144

### CVE-2026-129701 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-15T12:19:46.407
- Description: Improper Verification of Cryptographic Signature vulnerability in the encrypted JWT support of Apache Grails Spring Security REST from 7.0.0-M4 through 7.0.17, from 7.1.0 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows an unauthenticated remote attacker who has the application's RSA public key to authenticate as any user via a JWT encrypted to that key, which the plugin accepted without a signature when grails.plugin.springsecurity.rest.token.storage.jwt.useEncryptedJwt is enabled. The plugin also deserialized the principal claim of such a token, so an attacker can execute code where a class usable for that is on the application's classpath. Applications that use the default signed JWTs are not affected.




This issue also affects org.grails.plugins:spring-security-rest from 1.5.0.M3 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.




Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. Tokens issued before the upgrade are no longer accepted, so users have to log in again.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129701

### CVE-2026-133722 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T12:19:48.213
- Description: Exposure of sensitive information in Quantico Web Clibo Manager 1.25.8.13. The member list endpoint does not perform access control checks, allowing any authenticated user with a valid bearer token to obtain the names, email addresses, phone numbers and tax identification numbers of members of other clubs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133722

### CVE-2026-133723 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T12:19:48.337
- Description: Insecure direct object reference (IDOR) in the single-member endpoint of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could access other members' personal data, including password hashes, as well as the club's Redsys signing key, which could allow forged payment transactions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133723

### CVE-2026-133724 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T12:19:48.463
- Description: Exposure of sensitive information in the 'lastConversations' endpoint of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could obtain other members' personal data and their private conversations with the club.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133724

### CVE-2026-133725 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T12:19:48.580
- Description: Insecure direct object reference (IDOR) in the member documents functionality of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could view and download documents belonging to other members.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133725

### CVE-2026-133726 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T12:19:48.703
- Description: Insecure direct object reference (IDOR) in the membership wallet PDF endpoint of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could download other members' membership QR codes using membership identifiers exposed by a paginated endpoint.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133726

### CVE-2026-133727 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:19:48.823
- Description: Improper authorization in the API of Quantico Web Clibo Manager 1.25.8.13. An authenticated non-administrator user could manipulate the 'path' header to access administrative endpoints and take control of the platform.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133727

### CVE-2026-136892 — HIGH (CVSS: 7.2)

- Published: 2026-12-15T12:19:50.407
- Description: The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.22 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the attacker to have had at least one previously approved comment under the same name and email address, satisfying WordPress's default comment moderation rule and allowing the payload comment to bypass the moderation queue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136892

### CVE-2026-138230 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:51.197
- Description: Inefficient Algorithmic Complexity vulnerability in the JSON parsing of Apache Grails Web Common, which request.JSON and JSON.parse use, from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows a remote attacker to hold a request thread for seconds per request, and with a few requests at once to make the application unresponsive, via a JSON body with a long number, such as one of 400,000 digits, to an action that reads request.JSON, or via untrusted text passed to JSON.parse. Converting such a number took time that grows with the square of its length.


This issue also affects org.grails:grails-web-common from 3.3.11 through 3.3.18 and from 4.0.0 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.




Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. An unquoted JSON value of more than 1,000 characters is then kept as a string.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138230

### CVE-2026-138232 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:51.317
- Description: Inefficient Algorithmic Complexity vulnerability in the data binding and validation of Apache Grails (grails-databinding-core, grails-web-databinding, grails-controllers and grails-datamapping-validation) from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows a remote attacker to hold a request thread for minutes per request, and with a few requests at once to make the application unresponsive, via a JSON request body of about 20 bytes with a number that has a large exponent, such as 1e-99999999, which data binding converted for a property of type Integer, Long or BigInteger of a command object or domain class, or for the id by which an element of a collection of domain classes or a domain class action argument is looked up, or which a scale constraint on a BigDecimal property rounded in validation. Converting or rounding such a number took time that grows faster than its exponent.


This issue also affects org.grails:grails-databinding from 2.3.0 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.




Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. A number whose BigDecimal scale is beyond 1,000 either way, such as 1e-1001 or 1e1001, is then not bound and gives a type mismatch error, and no domain class instance is looked up by it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138232

### CVE-2026-138316 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:51.590
- Description: Inefficient Algorithmic Complexity vulnerability in the data binding of Apache Grails Databinding Core from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows a remote attacker to hold a request thread for seconds per request, and with a few requests at once to make the application unresponsive, via a request with a long number text, such as a form field, a repeated form field or a quoted JSON value, alone or in a JSON array, of 400,000 digits, that data binding converted for a property of type BigDecimal, BigInteger or Number, or an array or a list of one of them, of a command object or domain class. Converting such a text took time that grows with the square of its length.


This issue also affects org.grails:grails-databinding from 2.3.0 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.




Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. A text of more than 1,000 characters is then not converted to a BigDecimal, BigInteger or Number, also not as an element of an array or a list, and gives a type mismatch error.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138316

### CVE-2026-138658 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-15T12:19:51.710
- Description: The access-limit lookup in the web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 removes the trailing delimiter and the last path segment of a request URL in a single pass and never checks the URL under which the access limit is registered, which allows remote attackers to bypass authentication and execute privileged device commands, including factory reset and reboot, via a trailing slash or an additional path segment appended to a protected URL.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138658

### CVE-2026-138659 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-15T12:19:51.837
- Description: The web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 does not require authentication for the user-management forms, which allows remote attackers to read local user accounts, create administrative accounts, and remove access limits from protected URLs via direct requests to the user-management form endpoints.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138659

### CVE-2026-138660 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:19:51.963
- Description: The web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 checks access limits against the raw request path while the file handler serves a decoded and resolved path, which allows remote attackers to bypass authentication and read protected files, including the station configuration file, via a request path that contains dot segments, a backslash, doubly URL-encoded characters, or URL-encoded characters together with a specific query parameter.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138660

### CVE-2026-146565 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:19:56.477
- Description: In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the "con" request parameter of a resource request is accepted as a resource library contract name without checking that the application has that contract. The resource cache keys its entries on that name and is never evicted. An unauthenticated attacker can request an existing resource, such as jakarta.faces:faces.js, with a distinct "con" value per request and so exhaust the heap of the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146565

### CVE-2026-147450 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:19:57.600
- Description: LMS (Lan Management System) is vulnerable to SQL Injection via "flags" prameter in  the "tarifflist.php" module. The application directly concatenates user-supplied value into an SQL query, allowing authenticated attacker to perform Error-Based SQL injection and extract sensitive database information.


This issue was fixed in commit aee5ec6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147450

### CVE-2026-147451 — HIGH (CVSS: 7.7)

- Published: 2026-12-15T12:19:57.727
- Description: LMS (Lan Management System) is vulnerable to Authentication Bypass caused by improper handling of IPv6 addresses in IP allow-list matching. The "isipinstrict" function in lib/common.php only supports IPv4, so when an IPv6 entry exists in an access-control list and the server is reachable over IPv6, a remote attacker connecting over IPv6 is always treated as being within the allowed range. An attacker with valid credentials can thereby bypass per-user login IP restrictions, skip two-factor authentication, or be treated as a trusted proxy and forge an arbitrary source IP via X-Forwarded-For, gaining unauthorized access to the system.


This issue was fixed in commit bb4065914.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147451

### CVE-2026-148487 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T12:19:59.067
- Description: In Eclipse Serializer versions 1.0.0 through 4.3.0, the binary loader used by Serializer, TypedSerializer and (since 1.1.0) the communication module takes the length of each entity and list from the serialized data and does not check it against the size of the input. A crafted input of a few dozen bytes makes the loader read native memory beyond the input buffer: the deserialized objects can contain that memory's contents, and the JVM can terminate with a fatal error.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148487

### CVE-2026-148591 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T12:19:59.193
- Description: In Eclipse Serializer versions 1.0.0 through 4.3.0, TypedSerializer and, since 1.1.0, the communication module in dynamic mode accept the type information sent with the data (class names, field layouts, type ids) without validation. A sender can make the receiver initialize arbitrary classes on its class path, instantiate them with chosen field values and call their hashCode or compareTo methods, which is an entry point for deserialization gadget chains. A sender can also exhaust the receiver's memory with type definitions, cause a stack overflow by deep nesting, or make the receiving instance unable to process new types by announcing the highest possible type id. Fixed versions bound the received type information by default. Protection against foreign classes requires configuring a type filter (allowlist) on the receiving side.



The issue is fixed in 4.4.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148591

### CVE-2026-149887 — HIGH (CVSS: 7.2)

- Published: 2026-12-15T12:20:12.250
- Description: The backend module of the extension is restricted to administrators, but its backend routes and AJAX endpoints did not check any permissions. Every authenticated backend user could call them directly. This allowed them to create, change, duplicate and delete Content Block definitions, Basics and translations in extensions, and to import Content Blocks from uploaded ZIP archives.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149887

### CVE-2026-149891 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:20:12.547
- Description: The import of Content Blocks from ZIP archives took the result of the archive analysis from the client, including server-side source paths, target file names and the temporary directory. Attackers could manipulate these values to copy arbitrary files of the server to arbitrary writable locations and to recursively delete arbitrary directories. Since uploaded archive contents were not checked for PHP code and the server-side path of the uploaded files was disclosed, this allowed remote code execution. Together with the missing access checks, any authenticated backend user could exploit this.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149891

### CVE-2026-149892 — HIGH (CVSS: 7.2)

- Published: 2026-12-15T12:20:12.680
- Description: Vendor names, names, identifiers, host extensions and language keys sent by the client were used to build file system paths without validation when saving, duplicating and translating Content Blocks and Basics. Attackers could write YAML and XLIFF files and Content Block directories outside of the selected extension, including into TYPO3 core and third-party packages, and overwrite existing files of these types.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149892

### CVE-2026-149915 — HIGH (CVSS: 8.5)

- Published: 2026-12-15T12:20:13.077
- Description: The headline overview in the page module took the record, table and field to be updated for a headline from a data attribute in the rendered frontend page, without verifying its origin. Backend users with permission to edit content could place forged attributes in content that allows markup, such as rich text fields. When a user with more privileges, for example an administrator, then corrected or changed the level of such a headline in the page module, the value was written to the forged target with that user's permissions. This allowed attackers to escalate their privileges, for example by granting their own backend user account administrator privileges. In addition, forged values could add further parameters to the edit link of a headline. Exploiting this vulnerability requires a valid backend user account with permission to edit content, and interaction of a user with more privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149915

### CVE-2026-149917 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-15T12:20:13.207
- Description: The PHP file generator of the extension writes the request URI, response header values and the page content into the generated PHP cache files without proper encoding. If the setting sendCacheControlHeaderRedirectAfterCacheTimeout is enabled, which is the default since version 15.2.0, unauthenticated attackers can inject PHP code into a cache file through a crafted request URI. The code is then executed whenever the cached page is served. In addition, backend users with permission to use the HTML content element can execute PHP code through the page content, and response header values containing a backslash can also lead to code execution. Only installations with the PHP file generator (enableGeneratorPhp) enabled are affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149917

### CVE-2026-150196 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:20:13.793
- Description: In JetBrains Exposed before 1.6.2 an SQL injection via string literals was possible on MySQL and MariaDB
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150196

### CVE-2026-150197 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:20:13.973
- Description: In JetBrains Exposed before 1.6.2 an SQL injection was possible via query comment content
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150197

### CVE-2026-150588 — HIGH (CVSS: 8.6)

- Published: 2026-12-15T12:20:15.123
- Description: The extension fails to properly validate the sort direction of the record list, resulting in SQL Injection. A valid backend user account with access to a backend module based on the extension is needed to exploit this vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150588

### CVE-2026-150589 — HIGH (CVSS: 8.6)

- Published: 2026-12-15T12:20:15.263
- Description: The extension fails to properly escape values of the "in" and "notIn" list filters, resulting in SQL Injection. A valid backend user account with access to a backend module based on the extension is needed to exploit this vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150589

### CVE-2026-151234 — HIGH (CVSS: 8.3)

- Published: 2026-12-15T12:20:19.330
- Description: In Eclipse Cyclone DDS versions 11.0.0 through 11.0.1, the buffer size for a received `sequence<wstring>` is computed with an unchecked 32-bit multiplication. A sample with a very large number of empty wide strings makes the allocation wrap to a small buffer, after which the element pointers are written past its end. Exploitation requires a topic type containing `sequence<wstring>` and a `max_sample_size` raised above its default.



The issue is fixed in Eclipse Cyclone DDS 11.1.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151234

### CVE-2026-151622 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-15T12:20:19.463
- Description: A security vulnerability has been detected in Linksys WRT54GL 4.30.18. Impacted is an unknown function of the component httpd. Such manipulation leads to missing authentication. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151622

### CVE-2026-151623 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-15T12:20:19.733
- Description: A vulnerability was detected in Linksys E2500 2.0.00.001. The affected element is an unknown function of the component httpd. Performing a manipulation of the argument http_passwd results in missing authentication. Remote exploitation of the attack is possible. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151623

### CVE-2026-151699 — HIGH (CVSS: 8.9)

- Published: 2026-12-15T12:20:20.447
- Description: A vulnerability in N-central that could allow an attacker to remotely execute commands on managed Windows devices when legacy API protections are not enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151699

### CVE-2026-151718 — HIGH (CVSS: 7.8)

- Published: 2026-12-15T12:20:20.770
- Description: A flaw was found in Evince. The DVI backend’s TFM/OFM, GF, VF, and PK font parsers mishandle attacker-controlled lengths from font files, causing out-of-bounds writes. Opening a crafted DVI document that resolves such a font can crash the application and may lead to memory corruption.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151718

### CVE-2026-151937 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-15T12:20:22.077
- Description: A security flaw has been discovered in DrayTek Vigor2962, Vigor2962P, Vigor3910, Vigor3912 and Vigor3912S up to 4.4.6.3. Affected by this vulnerability is an unknown functionality of the component DrayOS DNS Response Handler. The manipulation results in stack-based buffer overflow. The attack may be launched remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 4.4.6.4 addresses this issue. Upgrading the affected component is recommended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151937

### CVE-2026-151994 — HIGH (CVSS: 8.9)

- Published: 2026-12-15T12:20:22.600
- Description: A vulnerability was detected in D-Link AQUILA PRO AI M32 1.03.01/1.10B02. This issue affects some unknown processing of the file /usr/bin/httpd of the component flupl Upload Handler. Performing a manipulation results in os command injection. It is possible to initiate the attack remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151994

### CVE-2026-152137 — HIGH (CVSS: 8.5)

- Published: 2026-12-15T12:20:23.387
- Description: The data target DataTargetDB and the initializers UpdateTable, InsertMultiple, DeleteFromTable and TruncateTables access the database directly and accept any table and SQL fragments from the task configuration. A backend administrator who can change the task configuration can therefore read and change records of tables which are protected by the TYPO3 core, e.g. read password hashes or change the password of a system maintainer in be_users. In 1.x to 3.x, the task configuration is set by TypoScript or, in 3.x, by YAML files; in 3.x and 4.x, administrators can also run the commands with a YAML configuration file of their own via the option --yaml-config in the scheduler task Execute console commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152137

### CVE-2026-152151 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T12:20:23.673
- Description: Source review identified potential custom-host authorization bypass in RHDH Operator. A tenant-controlled Backstage resource can supply a Route hostname that the operator creates using its broader custom-host permission. If accepted by ingress admission, this may allow a tenant to claim a hostname they could not create directly.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152151

### CVE-2026-152228 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T12:20:23.843
- Description: XWiki Platform is a generic wiki platform.



A vulnerability in the page TourCode.StepsListing of the Tour application allows an attacker with edit rights to perform remote code execution by just creating a new step in a tour. All versions of the Tour application are impacted since 1.0-rc-1, which is bundled since at least XWiki 9.5.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0-rc-1.



It's possible to patch vulnerable instances by editing the page TourCode.StepsListing to apply the same changes as in commit  e0104b0612f850fdb849db4db2108c89b4ad643a https://github.com/xwiki/xwiki-platform/commit/e0104b0612f850fdb849db4db2108c89b4ad643a .
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152228

### CVE-2026-58221 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T12:20:26.160
- Description: A flaw was found in Samba Active Directory Domain Controller (AD DC). Improper authorization checks allow an authenticated low-privilege domain user to modify internal LDB special records through LDAP. By altering the DSDB module configuration, an attacker can bypass directory ACL enforcement on new LDAP connections and elevate privileges, potentially leading to complete domain compromise.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-58221

### CVE-2026-93663 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-15T12:20:31.593
- Description: Improper Neutralization of Special Elements in Data Query Logic (NoSQL operator injection) in GORM for MongoDB query handling (grails-data-mongodb-bson and grails-data-mongodb-core) in Apache Grails 7.0.0 through 7.0.16, 7.1.0-RC1 through 7.1.6, 7.2.0 through 7.2.3, and 8.0.0-M1 through 8.0.0-M6 on all platforms allows an unauthenticated remote attacker to change the meaning of GORM queries, including bypassing equality lookups that applications use for authentication or authorization decisions and inferring stored values through operators such as $regex via a nested request parameter that supplies a Map containing MongoDB operator keys (for example ?token.$ne=x) as a criterion value to findWhere, findAllWhere, a criteria query, the where DSL or a dynamic finder.

Users are recommended to upgrade to version 7.0.17, 7.1.7, 7.2.4 or 8.0.0, which fix this issue.

Earlier GORM for MongoDB releases distributed separately from Apache Grails are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-93663

### CVE-2026-115228 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T13:17:18.430
- Description: Time-of-check time-of-use (TOCTOU) race condition vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü pardus-package-installer allows Leveraging Time-of-Check and Time-of-Use (TOCTOU) Race Conditions.

This issue affects pardus-package-installer: before 0.7.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115228

### CVE-2026-97861 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T13:17:20.537
- Description: Missing authorization in the REST API rule endpoints in Checkmk <2.5.0p23, <2.4.0p43, and 2.3.0 (EOL) allows authenticated users with permission to edit rule sets but without the permission "Add or modify executables", such as users with the default role "Normal monitoring user", to create and change rules that hold command lines, resulting in code execution as the site user after the next activation of changes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-97861

### CVE-2026-133313 — HIGH (CVSS: 8.1)

- Published: 2026-12-15T14:18:01.860
- Description: NVIDIA Isaac GR00T for Linux contains a vulnerability where an attacker could cause an untrusted pointer dereference. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133313

### CVE-2026-133314 — HIGH (CVSS: 7.8)

- Published: 2026-12-15T14:18:02.047
- Description: NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133314

### CVE-2026-133315 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-15T14:18:02.223
- Description: NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133315

### CVE-2026-135219 — HIGH (CVSS: 7.8)

- Published: 2026-12-15T14:18:02.583
- Description: In Eclipse Theia versions 1.65.0 up to but not including 1.78.0, the preference service does not enforce the declared scope of preferences when resolving values. The workspace trust preferences `security.workspace.trust.enabled` and `security.workspace.trust.trustedFolders` are meant to be user-scoped, but they are also read from the settings of the opened workspace (`.theia/settings.json`, `.vscode/settings.json` or a `.theia-workspace` file). A malicious repository can therefore disable workspace trust or mark itself as trusted, so that features gated by workspace trust, such as tasks, debugging, plugins and MCP server autostart, run without the user granting trust.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135219

### CVE-2026-147147 — HIGH (CVSS: 8.7)

- Published: 2026-12-15T14:18:06.737
- Description: In Eclipse Serializer versions 1.0.0 through 4.3.0, deserializing data with Serializer or TypedSerializer allocates collections, string builders and hash tables with the capacity, load factor or density stored in the serialized data, without bounding these values by the number of elements actually present. In addition, an element count taken from the data can overflow when multiplied by the element length and pass the length check. A crafted input of a few dozen bytes makes the receiving application allocate gigabytes of memory and fail with an OutOfMemoryError.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147147

### CVE-2026-147768 — HIGH (CVSS: 7.8)

- Published: 2026-12-15T14:18:09.107
- Description: NVIDIA NeMo Automodel contains a vulnerability where an attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, information disclosure, and data tampering.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147768
