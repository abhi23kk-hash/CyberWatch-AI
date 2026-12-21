# Critical Vulnerability Watch

Generated: 2026-12-21 12:08 UTC
Records included: 47

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-101124 — HIGH (CVSS: 7.8)

- Published: 2026-12-14T12:17:41.887
- Description: A flaw was found in StackRox (Red Hat Advanced Cluster Security). The Central Clusters and Collection gRPC services authorize any valid sensor service certificate for sensitive methods, including cluster update and deletion, without binding the request to the cluster identity in the certificate. A remote attacker who obtains a sensor certificate or init bundle from one secured cluster can enumerate, modify, or delete other clusters managed by the same Central instance, and can change collections used for policy and vulnerability report scoping.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101124

### CVE-2026-103318 — HIGH (CVSS: 7.3)

- Published: 2026-12-14T12:17:42.813
- Description: Stored cross-site scripting in NagVis hover menus, labels and context menus in Checkmk versions 2.5.0 before 2.5.0p21, 2.4.0 before 2.4.0p42 and 2.3.0 (EOL) allows a user who can influence the output of a service shown on a NagVis map to execute arbitrary JavaScript in the browser of anyone viewing the map, for example when hovering over the object. Check output and object names were displayed without escaping.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103318

### CVE-2026-107173 — HIGH (CVSS: 8.7)

- Published: 2026-12-14T12:17:42.970
- Description: Cross-site scripting in the mobile GUI in Checkmk versions 2.5.0 before 2.5.0p21, 2.4.0 before 2.4.0p42 and 2.3.0 (EOL) allows an attacker to execute arbitrary JavaScript in the browser of a logged-in user who opens a crafted link to the mobile GUI, in the context of that user's session. The bundled jQuery Mobile loaded the URL given in the location hash via AJAX and inserted the response into the page, so the link could point to a Checkmk page that reflects user input.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107173

### CVE-2026-123729 — HIGH (CVSS: 8.7)

- Published: 2026-12-14T12:17:43.587
- Description: Improper limitation of a pathname to a restricted directory ('path traversal') in the fileInput file input in Posit Shiny for R 0.1.5 before 1.16.0 allows a remote unauthenticated attacker to read any file readable by the R process via a crafted datapath value supplied in a WebSocket input message.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123729

### CVE-2026-123794 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T12:17:43.717
- Description: In Apache CXF, OAuthScopesFilter stored @Scopes rules by method name only, so overloaded or overridden JAX-RS resource methods could share one rule. As a result, a method requiring a privileged scope could be invoked with a token holding only a weaker scope. Users are recommended to upgrade to 4.2.5, 4.1.10 or 3.6.14, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123794

### CVE-2026-135912 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T12:17:43.910
- Description: Apache CXF’s JMS transport refuses inbound ObjectMessages unless allowObjectMessages is enabled, but it always read inbound StreamMessages with StreamMessage.readObject(). With JMS providers whose StreamMessage implementation can decode serialized Java objects, such as the RabbitMQ JMS client in its default configuration, an attacker who can publish messages to a destination consumed by a CXF JMS endpoint or client can trigger Java deserialization, even when allowObjectMessages is disabled. This happens before CXF’s security interceptors run. It may lead to remote code execution if a suitable gadget chain is on the classpath. Providers that limit StreamMessage to the primitive types the JMS specification allows are not affected. Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135912

### CVE-2026-140019 — HIGH (CVSS: 7.1)

- Published: 2026-12-14T12:17:44.040
- Description: A path traversal vulnerability was found in oc-mirror's v1 engine. When importing a mirror archive with oc-mirror --v1 --from on a disconnected host, the unarchive() function writes each archive entry to a path computed without validating that it remains inside the destination directory. A crafted mirror archive can exploit this to write files with attacker-controlled content and permissions at arbitrary locations on the host performing the import, potentially leading to code execution with the privileges of the oc-mirror process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140019

### CVE-2026-141963 — HIGH (CVSS: 7.0)

- Published: 2026-12-14T12:17:44.257
- Description: Joomla Extension - joomlacontenteditor.net - File actions not confined to the profile's directories in Joomla Content Editor (JCE) 2.9.90-2.9.99.16, 3.0.0-3.0.7 - The JCE filesystem used by the File Browser, Image Manager and other plugins did not check that requested paths are inside the directories set in the user's JCE profile, allowing an authenticated user with filesystem access to rename, delete, overwrite and upload files of the allowed types anywhere under the site root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141963

### CVE-2026-148997 — HIGH (CVSS: 8.3)

- Published: 2026-12-14T12:17:45.077
- Description: Missing Authentication for Critical Function in tika-grpc in Apache Tika 3.0.0-BETA2 through 3.3.2, 4.0.0-alpha-1 and 4.0.0-beta-1 
  on all platforms allows a client with network access to call the gRPC service without a client certificate via a server started 
  with --client-auth-required but without a readable --trust-cert-collection file, or with --client-auth-required but without 
  --secure.

  Users are recommended to upgrade to version 3.3.3 or 4.0.0, which fixes this issue. Users who cannot upgrade should confirm that 
  both --secure and a valid --trust-cert-collection are set.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148997

### CVE-2026-151106 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-14T12:17:45.853
- Description: A flaw has been found in BlackVue K970X Plus 1.003. This issue affects the function main of the file /res/System/www/blackvue_log.cgi of the component Boa CGI. Executing a manipulation of the argument path can lead to stack-based buffer overflow. The attack can be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151106

### CVE-2026-151108 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-14T12:17:46.383
- Description: A vulnerability was found in MSI Gaming App 6.2.0.98. The affected element is an unknown function in the library WinRing0x64.sys of the component WinRing0 Kernel Driver. The manipulation results in incorrect privilege assignment. The attack must be initiated from a local position. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151108

### CVE-2026-151109 — HIGH (CVSS: 7.3)

- Published: 2026-12-14T12:17:46.647
- Description: A vulnerability was determined in CXWorld CapFrameX up to 1.9.2. The impacted element is an unknown function in the library WinRing0x64.sys of the component PMC Reader Plugin. This manipulation causes incorrect privilege assignment. The attack needs to be launched locally. The complexity of an attack is rather high. The exploitability is regarded as difficult. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151109

### CVE-2026-151237 — HIGH (CVSS: 7.8)

- Published: 2026-12-14T12:17:46.917
- Description: A flaw was found in Evince. The incomplete fix for CVE-2026-46529 quoted attacker-influenced values passed to ev_spawn(), but g_app_info_create_from_commandline() still expands desktop-entry field codes such as %f before argument splitting, even inside quotes. A crafted document can cause the document path to be substituted unquoted and split into additional arguments when the path contains spaces, enabling argument injection when a user clicks a malicious link.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151237

### CVE-2026-101297 — HIGH (CVSS: 8.8)

- Published: 2026-12-14T13:17:44.620
- Description: Missing Authorization vulnerability in Apache StreamPipes.

The REST endpoints for managing roles and privileges did not enforce
the intended administrator-only authorization check. 

This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.

Users are recommended to upgrade to version 0.99.0, which fixes the
issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-101297

### CVE-2026-102482 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T13:17:44.927
- Description: When OAuth login is enabled, accounts provisioned from identity provider claims were not checked for conflicts with existing accounts.
A user of the configured identity provider could be authenticated as an existing account.

This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.

Users are recommended to upgrade to version 0.99.0, which fixes the issue. Administrators should also check for duplicate accounts with the same username.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102482

### CVE-2026-103240 — HIGH (CVSS: 8.8)

- Published: 2026-12-14T13:17:45.050
- Description: Missing Authorization vulnerability in the compact adapter API of Apache StreamPipes.

An authenticated user with the privilege to create adapters, but without the privilege to manage pipelines, can create and start a pipeline by requesting that the adapter's data be persisted.

This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.

Users are recommended to upgrade to version 0.99.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-103240

### CVE-2026-104987 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-14T13:17:45.317
- Description: Improper Neutralization of Special Elements in Data Query Logic vulnerability in Apache StreamPipes.




This issue affects Apache StreamPipes: from 0.90.0 before 0.99.0.




Users are recommended to upgrade to version 0.99.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104987

### CVE-2026-105940 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T13:17:45.460
- Description: Deserialization of untrusted data vulnerability in Apache StreamPipes.



With OAuth login enabled, unauthenticated attackers can trigger Java deserialization of a crafted cookie, leading to denial of service and server-side request forgery.



This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.



Users are recommended to upgrade to version 0.99.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105940

### CVE-2026-10049 — HIGH (CVSS: 8.7)

- Published: 2026-12-14T13:17:45.677
- Description: Improper input validation vulnerability in ABB 800xA, Control Software for AC 800M (AC 800M Controller Firmware; AC 800M High Integrity Controller Firmware module), ABB Compact Product Suite - Control and I/O (Compact Control Builder module), and ABB Control Builder Safe (AC 800M High Integrity Controller Firmware module).

This issue affects 800xA, Control Software for AC 800M: from 6.0.0-0 through 6.0.0-4, from 6.1.0-0 through 6.1.1-2, 6.2, and 7.0.0-0; Compact Product Suite - Control and I/O: from 6.0.0-0 through 6.0.0-4, from 6.1.0-0 through 6.1.1-2, 6.2, and 7.0.0-0; Control Builder Safe: 2.0, 3.0, and 3.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-10049

### CVE-2026-111983 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-14T13:17:45.887
- Description: Access Control List bypass in Default RSS Generator in Apache JSPWIKI 2.12.5 and earlier and 3.0.0 on all platforms allows access to information that may bypass page level access control lists via the RSS and ATOM feeds (if enabled).
Users are recommended to upgrade to version 2.12.6 or 3.0.1 which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-111983

### CVE-2026-123795 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-14T13:17:46.303
- Description: In Apache CXF, ClaimsAuthorizingInterceptor stored @Claim rules by method name only, and recorded an empty rule for every method without a @Claim annotation. As a result, an unannotated overload could remove the claim requirements of an annotated method with the same name, and @Claim annotations declared on interfaces were ignored, allowing any authenticated caller to invoke the protected method regardless of their claims. Users are recommended to upgrade to 4.2.5, 4.1.10 or 3.6.14, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123795

### CVE-2026-126696 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T13:17:46.560
- Description: When Apache CXF reads a multipart message, such as a SOAP message with attachments or an MTOM message, it searches the body for the MIME boundary named in the message. The time this search takes grows with the length of the boundary multiplied by the size of the body. CXF did not limit the boundary’s length, so an unauthenticated attacker could choose a very long boundary and send a large body built to defeat the search, using a lot of CPU time per request. A few such requests sent in parallel could make the service unavailable. CXF clients that read multipart responses are affected in the same way if the server is malicious. Users are recommended to upgrade to 4.2.5, 4.1.10 or 3.6.14, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126696

### CVE-2026-130013 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T13:17:47.287
- Description: In Apache CXF, the Aegis databinding created SOAP-encoded arrays at the size declared in the message’s arrayType attribute, regardless of how many elements the message actually contained. An unauthenticated attacker could send a small request declaring a very large array, causing the server to allocate large amounts of memory. A few such requests could exhaust the heap and make the service unavailable, and on JVMs configured to exit on OutOfMemoryError a single request could terminate the process. Only services using the Aegis databinding with the SOAP 1.1 encoded type mapping (RPC/encoded) are affected.

Users are recommended to upgrade to versions 4.2.5 or 4.1.0 or 3.6.14, which limits the declared size of each array and the total declared size of all arrays in a message to 1,000,000 elements by default. The limits can be changed with the org.apache.cxf.aegis.encoded.maxArrayElements and org.apache.cxf.aegis.encoded.maxTotalArrayElements properties.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130013

### CVE-2026-130642 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T13:17:47.410
- Description: The CORBA binding read the length of a CORBA sequence from the incoming message and allocated memory for it before reading any of the data, without checking it against the sequence’s declared bound. An unauthenticated attacker could send a small request declaring a very large sequence, causing the server to allocate large amounts of memory and potentially exhausting the heap and making the service unavailable. A malicious server could do the same to a CXF CORBA client. Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130642

### CVE-2026-140278 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T13:17:48.360
- Description: In Apache Airflow, logout revoked only one of several same-named `_token` cookies set at different paths (for example after a deployment moved from / to a subpath). An attacker who already held the other token kept API access after the user logged out, until that token expired. This is an incomplete fix of CVE-2026-86473: users who applied the fix for CVE-2026-86473 should also apply this one. Users are advised to upgrade to Apache Airflow 3.4.1 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140278

### CVE-2026-140279 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T13:17:48.473
- Description: In Apache Airflow, when the periodic revoked-token cleanup ran within `[api_auth] jwt_leeway` (default 10 seconds) of a logged-out token's expiry, the API accepted that token again. Anyone holding a copy of a user's token after logout could use it to get a new token without signing in. Users are advised to upgrade to Apache Airflow 3.4.1 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140279

### CVE-2026-141273 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-14T13:17:48.583
- Description: When a SOAP endpoint’s WS-SecurityPolicy contains a SamlToken assertion but no Transport, Symmetric or Asymmetric binding, Apache CXF validates the SAML assertion without applying the configured audience restriction checks, the SAML OneTimeUse replay cache, or certificate revocation checking. As a result, a validly signed SAML assertion issued by a trusted issuer for a different service is accepted, and its subject becomes the authenticated caller. This happens in the default configuration, and explicitly setting security.audience-restrictions does not prevent it.
Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141273

### CVE-2026-142142 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-14T13:17:48.880
- Description: Joomla Extension - fabrikar.com - Remote code execution via user placeholders in evaluated templates in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - User placeholders such as {$my->name} were inserted into evaluated PHP and SQL templates without escaping, allowing a registered user to execute arbitrary PHP code by setting a crafted display name if an administrator uses such a placeholder in an evaluated template.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142142

### CVE-2026-142143 — HIGH (CVSS: 8.3)

- Published: 2026-12-14T13:17:49.013
- Description: Joomla Extension - fabrikar.com - Unauthenticated access to migration backups and restore script in Fabrik Migrate < 5.28.0 - The migration tool stored database backups and a restore script in an unprotected, predictably named folder in the web root. The restore script disclosed its own access token, allowing unauthenticated attackers to download the backups and access the restore functionality.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142143

### CVE-2026-144899 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-14T13:17:49.513
- Description: Exposure of sensitive information in the log files of the NACEX module for PrestaShop. The module stores NACEX service login credentials in plain text in these files, together with customers' contact and delivery details, order references and error messages. An unauthenticated remote attacker could access these files and obtain their contents.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144899

### CVE-2026-145151 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T13:17:50.053
- Description: In Apache CXF, the OAuth2 DefaultEncryptingOAuthDataProvider and DefaultEncryptingCodeDataProvider, and JoseSessionTokenProvider, serialize token, authorization code and session state using separator characters without escaping the values. A user whose login name contains one of these characters, or a client that supplies a crafted value in an authorization request, can cause the stored state to be read back with a different user subject, and so obtain an access token or authorization code for another user. Deployments using the JPA or JCache data providers or JWT access tokens are not affected.
Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue. Users who cannot upgrade can switch to the JPA or JCache data providers or to JWT access tokens.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145151

### CVE-2026-145155 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T13:17:50.180
- Description: When a SOAP endpoint is secured with a WS-SecurityPolicy SamlToken policy without a security binding, and the request is processed in the default (DOM, non-streaming) mode, the SamlTokenInterceptor validates the signature of the SAML assertion without applying the subject DN constraints configured via the security.subject.cert.constraints property. If the signature trust store contains a CA certificate, and security.subject.cert.constraints is used to restrict which certificates issued by that CA may sign SAML assertions (for example, to the certificate of a particular STS or IdP), then an attacker who holds the private key of any other certificate issued by that CA can sign an assertion with an arbitrary subject and attributes, and it will be accepted. The streaming (StAX) interceptor installed for the same policy enforces the constraints correctly.
Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14 which fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145155

### CVE-2026-145514 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-14T13:17:50.800
- Description: Joomla Extension - fabrikar.com - Unauthenticated SQL injection in form and list processing in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - User-controlled values were inserted into SQL statements during form and list processing without proper escaping, allowing unauthenticated users to read or modify database content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145514

### CVE-2026-145515 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-14T13:17:50.913
- Description: Joomla Extension - fabrikar.com - Privilege escalation via Juser plugin in Fabrik 1.0.0-4.7.9 - The Juser form plugin did not properly validate submitted input, allowing a newly registered user to obtain administrator privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145515

### CVE-2026-145519 — HIGH (CVSS: 8.3)

- Published: 2026-12-14T13:17:51.397
- Description: Joomla Extension - fabrikar.com - Path traversal in file upload element in Fabrik 1.0.0-4.7.9 - The file upload element did not properly validate paths, allowing unauthenticated users to list directory names outside the website root and users permitted to upload files to store them outside the configured upload folder.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145519

### CVE-2026-145521 — HIGH (CVSS: 7.6)

- Published: 2026-12-14T13:17:51.623
- Description: Joomla Extension - fabrikar.com - Stored XSS in comments in Fabrik 1.0.0-4.7.9 - Comment content was not sufficiently filtered, allowing users permitted to post comments to store script that is executed in the browser of anyone viewing the record.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145521

### CVE-2026-146495 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T13:17:51.747
- Description: Apache CXF's wsdl2java tool (and the cxf-codegen-plugin Maven plugin) did not escape several values taken from the input WSDL before writing them into Java string literals and annotation values in the generated source. A WSDL author could include a double quote, a \u0022 unicode escape or a line break in the soap:address location, the definitions targetNamespace, a service or port name, a soapAction, or a WS-Addressing Action, and so add arbitrary Java code to the generated classes. That code runs with the privileges of the build when the generated sources are compiled and the classes are loaded, for example when the generated server stub is started, and in any application that uses the generated classes.

Exploitation requires generating code from an attacker-supplied or attacker-modified WSDL. A running CXF service is not affected.
Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146495

### CVE-2026-151115 — HIGH (CVSS: 8.6)

- Published: 2026-12-14T13:17:53.780
- Description: A vulnerability was detected in TRENDnet TEW-635BRM 1.00.1C. Affected is the function vi_save of the file setup.cgi. Performing a manipulation of the argument savetopath/outlog_Display results in file inclusion. It is possible to initiate the attack remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151115

### CVE-2026-151116 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-14T13:17:54.030
- Description: A flaw has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this vulnerability is an unknown functionality of the component mini_httpd. Executing a manipulation can lead to out-of-bounds write. It is possible to launch the attack remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151116

### CVE-2026-151423 — HIGH (CVSS: 8.6)

- Published: 2026-12-14T13:17:55.087
- Description: Wiredoor before 1.8.3 contains an nginx configuration injection vulnerability that allows non-admin node token holders to inject location directives via the skipAuthRoutes field. Attackers can send crafted lines with curly braces to POST /api/cli/expose/http, adding an unauthenticated regex catch-all location that bypasses requireAuth and hijacks other nodes' traffic.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151423

### CVE-2026-151424 — HIGH (CVSS: 8.3)

- Published: 2026-12-14T13:17:55.280
- Description: ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in ProcessPageAdd::executeNavJSON() that builds Add New bookmark labels from unencoded page titles. Authenticated users who can edit a bookmarked page's title can inject event-handler HTML that executes JavaScript in an administrator's session when their Add New menu loads.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151424

### CVE-2026-46742 — HIGH (CVSS: 8.1)

- Published: 2026-12-14T13:17:55.480
- Description: Improper Neutralization of Special Elements in Data Query Logic vulnerability.



Authenticated users could exploit a query injection issue in the Apache StreamPipes data explorer, where untrusted REST query parameters were insufficiently neutralized before being incorporated into `GROUP BY` clauses and passed to the downstream query parser.




This issue affects undefined: from 0.69.0 through 0.98.0.



Users are recommended to upgrade to version 0.99.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-46742

### CVE-2026-53443 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-14T13:17:55.823
- Description: Non-admin users can trigger system reset via the API.



This issue affects Apache StreamPipes: from 0.69.0 through 0.98.0.



Users are recommended to upgrade to version 0.99.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-53443

### CVE-2026-5763 — HIGH (CVSS: 7.8)

- Published: 2026-12-14T13:17:56.307
- Description: A heap buffer overflow vulnerability was found in QEMU. A time-of-check-time-of-use (TOCTOU) race condition on the virtio-scsi cdb_size configuration field, when an IOThread is configured, allows a guest to overflow the SCSI request buffer by up to 211 bytes with attacker-controlled data, potentially leading to arbitrary code execution on the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-5763

### CVE-2026-63049 — HIGH (CVSS: 8.8)

- Published: 2026-12-14T13:17:56.507
- Description: Missing object-level authorization vulnerability in Apache StreamPipes Data Lake measurement writes allows an authenticated user with dataset write privileges to write data into measurements they do not have access to.




This issue affects Apache StreamPipes: from 0.98.0 before 0.99.0. 




Users are recommended to upgrade to version 0.99.0, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-63049

### CVE-2026-135412 — HIGH (CVSS: 8.7)

- Published: 2026-12-14T14:17:11.000
- Description: Inefficient algorithmic complexity in the certificate verification error path in OpenVPN version 2.6.0 through 2.6.23 and 2.7_alpha1 through 2.7.9 built against Mbed TLS v3.x allows remote unauthenticated attackers to cause a denial of service via a crafted certificate.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135412

### CVE-2026-150218 — HIGH (CVSS: 8.7)

- Published: 2026-12-14T14:17:12.820
- Description: Nagios XI before 2026R2.1 contains an unauthenticated server-side request forgery vulnerability in the legacy dashlet wrapper where classic-dashlet-wrapper.php accepts a base64-encoded JSON args parameter and passes its url1 value to the RSS dashlet's MagpieRSS magpie_fetch_url() function without authentication or any restriction on protocol or host. Unauthenticated attackers can send crafted GET requests to make the server issue requests to internal hosts and, using php://filter chains as an error-based oracle, read portions of arbitrary local files such as htpasswd.users, which holds password hashes for Nagios XI users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150218
