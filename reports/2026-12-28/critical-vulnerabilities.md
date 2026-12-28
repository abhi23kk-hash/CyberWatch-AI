# Critical Vulnerability Watch

Generated: 2026-12-28 13:32 UTC
Records included: 26

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-111104 — HIGH (CVSS: 7.3)

- Published: 2026-12-21T15:35:40.250
- Description: Unauthenticated path traversal in the Centreon AWIE module allows a remote attacker to read and write files on the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111104

### CVE-2026-111799 — HIGH (CVSS: 8.8)

- Published: 2026-12-21T15:35:40.440
- Description: External Control of System or Configuration Setting in the multi-stage query (MSQ) task engine in Apache Druid 37.0.0 through 38.0.0 allows an authenticated user with read access to a datasource to execute arbitrary code as the Druid process user via query context parameters that the task runner applies as JVM options and system properties when launching MSQ worker tasks.

Upgrade to Druid 39.0.0 or later if you are running an impacted version and allow clients to set query context parameters freely.

Short term mitigation if you are not able to upgrade immediately:

We recommend you upgrade to Druid 39+, but if you can't upgrade right away, you can temporarily mitigate by turning on query context authorization and allowlist only the context parameters your users need. Add the following to the common runtime properties (at least on Brokers):

druid.auth.authorizeQueryContextParams=true
druid.auth.unsecuredContextKeys=...

Change the unsecuredContextKeys list to fit your workload. Do not add druid.indexer.runner.javaOpts, druid.indexer.runner.javaOptsArray, or any key starting with druid.indexer.fork.property. With this setting on, a user who supplies a context key that isn't on the list must have WRITE permission on a QUERY_CONTEXT resource matching that key, or the query is rejected.

After you enable it, check that no untrusted user or role has QUERY_CONTEXT permission with a wildcard resource name (for example .*). Such a grant lets that user set any context key, so they would still be exposed.

Use the allowlist (unsecuredContextKeys), not druid.auth.securedContextKeys. The secured list only matches exact key names, so it can't block the druid.indexer.fork.property.* prefix.


Action Item Summary
  *  Upgrade to Druid 39.0.0 or later
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111799

### CVE-2026-126043 — HIGH (CVSS: 8.8)

- Published: 2026-12-21T15:35:44.013
- Description: SQL injection allowing an authenticated low-privileged user to read the Centreon databases through a blind boolean oracle
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126043

### CVE-2026-127022 — HIGH (CVSS: 8.8)

- Published: 2026-12-21T15:35:44.437
- Description: SQL injection allowing an authenticated user to read and modify the Centreon databases
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127022

### CVE-2026-128843 — HIGH (CVSS: 8.8)

- Published: 2026-12-21T15:35:44.823
- Description: Stored SQL injection in Centreon Web custom view widget preferences lets an authenticated user with low privileges read and modify the configuration database.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128843

### CVE-2026-128844 — HIGH (CVSS: 8.8)

- Published: 2026-12-21T15:35:45.000
- Description: Stored SQL injection in the Centreon Web Host Monitoring widget export lets an authenticated user with low privileges read and modify the database.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128844

### CVE-2026-129145 — HIGH (CVSS: 8.1)

- Published: 2026-12-21T15:35:45.417
- Description: SQL injection allowing an unauthenticated attacker who controls a synchronized LDAP group name to execute arbitrary database statements during a user's first login.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129145

### CVE-2026-133931 — HIGH (CVSS: 8.6)

- Published: 2026-12-21T15:35:47.667
- Description: ResourceSpace CMS is vulnerable to blind SQL injection in the /pages/team/team_report.php endpoint. Several POST parameters are not sanitized before being used in database queries. A remote authenticated attacker with high privileges can inject SQL commands through these parameters to extract and modify sensitive information stored in the database.


This issue was fixed in patch r29767.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133931

### CVE-2026-134176 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-21T15:35:49.593
- Description: Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Roller 6.1.6 through 6.1.7. The installer took its page title from the request and looked it up as a message key, and the Struts framework evaluated part of an unknown key as an OGNL expression, so an unauthenticated attacker could run commands on the server with a single request to a site whose setup is complete. Logged-in weblog owners could do the same through other authoring pages. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134176

### CVE-2026-134184 — HIGH (CVSS: 7.5)

- Published: 2026-12-21T15:35:50.000
- Description: Improper Restriction of XML External Entity Reference vulnerability in Apache Roller 5.1.2 through 6.1.7. The OpenID login handler was active even when OpenID login was not enabled, and the OpenID library it used parsed discovery documents with external entities enabled, so an unauthenticated attacker could make the server read local files or send requests to other hosts. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134184

### CVE-2026-134186 — HIGH (CVSS: 7.5)

- Published: 2026-12-21T15:35:50.460
- Description: Inefficient Regular Expression Complexity vulnerability in Apache Roller 5.1.2 through 6.1.7. Comments were checked against the banned-words list before their length was limited, and some bundled rules took time that grew quadratically with the length of the text, so an unauthenticated attacker could keep the server's CPU busy by posting a few very long comments. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134186

### CVE-2026-134187 — HIGH (CVSS: 7.4)

- Published: 2026-12-21T15:35:50.677
- Description: Improper Authentication vulnerability in Apache Roller 5.1.2 through 6.1.7. For users who log in through LDAP, Roller stores a placeholder value in place of a password, and its password checks accepted that placeholder as a password. When XML-RPC or AtomPub is enabled, or after a site that used LDAP switches to database login, anyone who knows such a user's name could log in as that user. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134187

### CVE-2026-134626 — HIGH (CVSS: 7.5)

- Published: 2026-12-21T15:35:51.520
- Description: Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Roller 5.1.2 through 6.1.7. When a weblog administrator used Ping Now and the ping server answered with an error, Roller looked up the server's error message as a message key, and the Struts framework evaluated part of an unknown key as an OGNL expression. An attacker who controls the reply of a ping target configured on the site, or who can modify traffic to a ping target reached over plain HTTP, could run commands on the server when a weblog administrator sends a ping to that target. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134626

### CVE-2026-134743 — HIGH (CVSS: 7.5)

- Published: 2026-12-21T15:35:52.123
- Description: Inefficient Regular Expression Complexity vulnerability in Apache Roller 6.1.6 through 6.1.7. When HTML comments were enabled, formatting a comment's HTML took time that grew quadratically with the length of the text, so an unauthenticated attacker could keep the server's CPU busy by previewing or posting a few very long comments. HTML comments are disabled by default. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134743

### CVE-2026-135064 — HIGH (CVSS: 7.2)

- Published: 2026-12-21T15:35:53.507
- Description: Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.



Flowable-based workflow module did not restrict the Unified Expression Language (UEL) expressions embedded in BPMN 2.0 process definitions. An administrator with adequate entitlements could place arbitrary method invocations in expression-bearing BPMN constructs. Because these expressions are evaluated by the Flowable/JUEL engine with access to the Java runtime, an attacker could instantiate arbitrary classes and invoke arbitrary methods, resulting in remote code execution with the privileges of the Syncope server.

This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5, which fix this issue by installing a runtime sandbox which rejects invalid UEL expressions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135064

### CVE-2026-137900 — HIGH (CVSS: 7.2)

- Published: 2026-12-21T15:35:54.697
- Description: Improper isolation or compartmentalization vulnerability in Apache Syncope.



The Groovy sandbox used for user-provided Implementations in Apache Syncope did not sufficiently restrict execution primitives. An authenticated user or delegated administrator with adequate privileges could bypass sandbox restrictions — including via reflection helpers, thread creation, Groovy process execution helpers and methods invoked on objects returned from sandboxed code — and execute arbitrary operating-system commands with the privileges of the Syncope server.



This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137900

### CVE-2026-138302 — HIGH (CVSS: 8.8)

- Published: 2026-12-21T15:35:55.280
- Description: Improperly controlled modification of object attributes in Apache Roller allows any registered user to change another user's account, including a global administrator's, through request parameters added to the form that saves their own profile, and so take over that account.



This issue affects Apache Roller from 5.0.0 through 6.1.7.



Users are recommended to upgrade to version 6.1.8, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138302

### CVE-2026-138454 — HIGH (CVSS: 8.5)

- Published: 2026-12-21T15:35:56.053
- Description: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Pods Framework Pods pods allows SQL Injection.This issue affects Pods: from n/a before 3.3.9.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138454

### CVE-2026-141174 — HIGH (CVSS: 7.2)

- Published: 2026-12-21T15:35:57.660
- Description: qcadoo MES is vulnerable to SQL Injection via the sidx parameter in the documentPositions endpoint.  The sidx value from the HTTP request is placed into an SQL query without validation. An authenticated attacker with any account, including one without warehouse-related roles, can inject SQL and read arbitrary data from the PostgreSQL database, including password hashes, order, recipe and inventory data. Injected SQL can also delay responses, causing denial of service.


This issue was fixed in version 3.2.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141174

### CVE-2026-141176 — HIGH (CVSS: 7.2)

- Published: 2026-12-21T15:35:58.013
- Description: qcadoo MES is vulnerable to SQL injection through the names of attribute filter parameters (attrs.*) of the documentPositions endpoint. A crafted parameter name is placed into an SQL query without proper sanitization. An authenticated attacker with any account, including one without warehouse permissions, can perform blind SQL injection and read arbitrary data from the PostgreSQL database.


This issue was fixed in version 3.2.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141176

### CVE-2026-148288 — HIGH (CVSS: 8.2)

- Published: 2026-12-21T15:35:59.680
- Description: iperf3 before the fix for JSON parameter parsing validates some peer-controlled numeric values as 64-bit integers and then stores them into 32-bit settings fields (including blksize and GRO/GSO buffer sizes). A remote unauthenticated client can send a crafted UDP parameter exchange that truncates these values and triggers an out-of-bounds write or process crash during stream creation or UDP GRO receive handling.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148288

### CVE-2026-148632 — HIGH (CVSS: 8.7)

- Published: 2026-12-21T15:35:59.960
- Description: qcadoo MES is vulnerable to Path Traversal in its static resource handler. An unauthenticated remote attacker can submit traversal sequences to URI and read files from the application classpath, including compiled application and plugin classes, the shipped database schema dump containing bcrypt password hashes of application accounts, and build information files.


This issue was fixed in version 3.2.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148632

### CVE-2026-149407 — HIGH (CVSS: 7.2)

- Published: 2026-12-21T15:36:00.117
- Description: Improper isolation or compartmentalization vulnerability in Apache Syncope.

Apache Syncope includes the ConnId CMD connector bundle by default. This bundle executes operating-system commands taken from the connector configuration. An administrator with entitlements to create or update connectors can have such a configuration tested without saving it, and so can execute arbitrary commands with the privileges of the Syncope Core process.

This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.
Users are recommended to upgrade to version 4.1.5 / 4.2.0, which no longer include the bundle.
On all versions, including after an upgrade, check that the CMD connector bundle JAR file is not present in the configured bundles directory, remove it if it is, and restart all Core instances.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149407

### CVE-2026-150902 — HIGH (CVSS: 8.5)

- Published: 2026-12-21T15:36:04.383
- Description: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in GeneratePress GenerateBlocks generateblocks allows Blind SQL Injection.This issue affects GenerateBlocks: from n/a before 2.5.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150902

### CVE-2026-152231 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-21T15:36:08.580
- Description: Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.



Some annotations placed on Groovy Implementations are processed directly by the application framework, outside the sandbox.
A delegated administrator with adequate entitlements could therefore craft a Groovy implementation that causes the server to execute arbitrary commands with the privileges of the Syncope process, or to read server configuration values. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152231

### CVE-2026-152300 — HIGH (CVSS: 8.0)

- Published: 2026-12-21T15:36:08.760
- Description: Cross-Site Request Forgery (CSRF) vulnerability in GeneratePress GenerateBlocks generateblocks allows Cross Site Request Forgery.This issue affects GenerateBlocks: from n/a before 2.5.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152300
