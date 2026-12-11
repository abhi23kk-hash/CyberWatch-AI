# Critical Vulnerability Watch

Generated: 2026-12-11 21:11 UTC
Records included: 37

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-115980 — HIGH (CVSS: 7.4)

- Published: 2026-12-04T21:17:42.207
- Description: Three issues in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v23, were reported together. (1) Server-side request forgery in the temporary file upload by URL (POST /api/v1/temp/byUrl): an authenticated back-end user could make the server request internal addresses such as loopback, private networks or cloud metadata services and read the response as a temporary file. (2) Missing authorization on role membership reads (GET /api/v1/roles/{roleid}/users and related role and legacy DWR methods): a back-end user without administrator rights could list the members of any role, including CMS Administrator, with their names, email addresses and last login IP addresses. (3) The push publishing receiver wrote the complete bearer token of inbound requests to the application log at INFO level, so anyone with log access could reuse it. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23. URLs fetched on a caller's behalf are now checked against internal address ranges before the request, at every redirect and at DNS resolution; reading role membership requires the CMS Administrator role or access to both the Roles and Users portlets; and the token is no longer logged.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115980

### CVE-2026-120107 — HIGH (CVSS: 7.5)

- Published: 2026-12-04T21:17:42.977
- Description: Deserialization of untrusted data in the Apps secrets import (POST /api/v1/apps/import, and the dotAuth import that shares the same code) in dotCMS through 26.10.28-02 allows a CMS Administrator, or an administrator who is persuaded to import a crafted Apps export file together with its passphrase, to make the server load and instantiate arbitrary classes named in the file. With a suitable gadget chain on the classpath this could lead to code execution with the privileges of the dotCMS process. Exploitation requires CMS Administrator privileges. Fixed in 26.10.28-03 and later: the import accepts only the classes that make up a genuine Apps export and rejects anything else before it is loaded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120107

### CVE-2026-120108 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:43.100
- Description: Improper authorization in the legacy content type editor action (EditStructureAction) in dotCMS through 26.10.28-03 allows an authenticated back-end user who has only READ permission on a content type to rename it, move it to another site, change its URL map pattern, detail page and other settings, replace its workflow schemes (for example removing an approval workflow), and make it the default content type. The same user can also create new content types without permission to add them on the target site. The legacy editor saved changes as the system user, so the normal permission checks never applied to the real user. Fixed in 26.10.29-01 and later: the legacy editor now saves with the requesting user's permissions and logs refused attempts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120108

### CVE-2026-120109 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:43.220
- Description: Uncontrolled resource consumption in a request-draining test REST resource (/api/v1/system/request-draining-test) that shipped enabled in dotCMS releases from mid-2025 (including the 25.07 LTS line) through 26.10.28-03 allows any authenticated user, including front-end users and API token holders, to hold a server worker thread for an arbitrary length of time per request, even after the client disconnects. Enough concurrent requests can exhaust the thread pool and make the instance unavailable to all visitors. The resource did not expose or modify data. Fixed in 26.10.29-01 and later: the test resource has been removed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120109

### CVE-2026-120110 — HIGH (CVSS: 7.2)

- Published: 2026-12-04T21:17:43.343
- Description: Authorization bypass through a user-controlled key in Site Variable saving (the HostVariableAjax DWR endpoint and the /api/v1/site and /api/v1/site/variable REST endpoints) in dotCMS through 26.10.28-03 allows an authenticated back-end user with edit permission on one site to overwrite the key and value of a Site Variable that belongs to another site and move it onto their own site, provided they know the variable's identifier. In a related defect, a write refused for lack of permission still changed the cached copy of the variable, so other users, including anonymous visitors in some cases, could be served the refused value until the cache was cleared. Fixed in 26.10.29-01 and later: a variable can only be updated within the site it belongs to, and refused or invalid writes no longer change the cache.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120110

### CVE-2026-120762 — HIGH (CVSS: 8.7)

- Published: 2026-12-04T21:17:43.590
- Description: Improper authorization in the push-publish bundle receiver (user import handler) in dotCMS versions before 26.11.02-01, including the 25.07 LTS line, allows an authenticated back-end user who can upload a publishing bundle to overwrite the credentials and profile of any existing account, including the default administrator, and to create or delete user accounts. This leads to full takeover of the targeted account. On recent mainline releases the upload requires access to the Publishing Queue; on the 25.07 LTS line any back-end user can upload a bundle. Fixed in 26.11.02-01 and later: users that already exist on the receiving instance are no longer changed or deleted by a bundle, and new users created from a bundle receive a random password instead of the one carried in the bundle.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120762

### CVE-2026-120765 — HIGH (CVSS: 7.7)

- Published: 2026-12-04T21:17:43.833
- Description: Deserialization of untrusted data in the Redis cache and pub/sub codecs in dotCMS versions before 26.11.02-01 allows an attacker who can reach and write to the Redis server used by dotCMS to have arbitrary Java objects deserialized by the dotCMS nodes, which can lead to remote code execution in the dotCMS JVM. Only deployments that enable Redis for caching or pub/sub are affected, and the attacker needs network access to that Redis server; when no Redis password is configured, no credential is required. No dotCMS account is needed. Fixed in 26.11.02-01 and later: values read from Redis are restricted to the classes the caches store.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120765

### CVE-2026-120766 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:43.950
- Description: Missing authorization in the legacy menu link and container publishing actions and the shared web-asset publishing path in dotCMS versions before 26.11.02-01 allows an authenticated back-end user without the Publish permission on a menu link or container to make its current draft version live. This bypasses the publishing approval model: unreviewed draft container code can go live on every page that uses the container, and draft navigation entries can be exposed. Fixed in 26.11.02-01 and later: the Publish permission is now checked before a menu link or container is made live, including when containers are published through a template.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120766

### CVE-2026-120767 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:44.070
- Description: Missing authorization in the legacy content save (ContentletAjax DWR endpoint) in dotCMS versions before 26.11.02-01 allows an authenticated back-end user who can create or edit content of a type with a binary field to copy the file of any File Asset, identified by its inode, into their own content without Read permission on that File Asset, and then download it. This discloses the contents of files in folders or sites the user cannot access. Fixed in 26.11.02-01 and later: the legacy save no longer resolves binary field values as File Asset references.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120767

### CVE-2026-120768 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:44.183
- Description: Improper authorization in the legacy content edit action (new-translation flow) in dotCMS versions before 26.10.29-01 allows an authenticated back-end user to have a contentlet they cannot read loaded on their behalf by inode, exposing information about restricted content such as its title, content type, identifier and, in some versions, fields of related content items. Fixed in 26.10.29-01 and later: the source contentlet is loaded with the requesting user's permissions and an unauthorized request is refused without revealing details of the content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120768

### CVE-2026-120770 — HIGH (CVSS: 7.2)

- Published: 2026-12-04T21:17:44.317
- Description: Missing authorization in the cache (/api/v1/caches), Redis (/api/v1/redis) and JVM information (/api/v1/jvm) REST endpoints in dotCMS through 26.10.29-01 allows an authenticated back-end user who has been given the Maintenance portlet but is not a CMS Administrator to dump the contents of any cache group, including cached user records with their password hashes and the cached Apps secrets keystore password, to read and write arbitrary Redis keys, to flush caches, and to read environment variables and system properties. The JVM information endpoint also masked secrets only by variable name, so credentials stored under other names (for example the cluster salt or the truststore password) were returned in clear text.

Fixed in 26.11.02-01 and later. These endpoints, and the Threads and Logged Users tools of the Maintenance screen, now require the CMS Administrator role; cache and Redis responses mask secret values and omit user credentials and company keys; and the JVM information response masks additional credential names and credentials embedded in values.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120770

### CVE-2026-121987 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:45.447
- Description: Improper authorization in Story Block (Block Editor) field rendering in dotCMS through 26.11.02-01 (and the 25.07 LTS line through 25.07.10 v26) allows a low-privileged authenticated author to expose restricted content. Contentlets referenced inside a Story Block were loaded as the system user without any READ permission check, so a user who can author content could embed a reference to a contentlet they cannot read, and its full field values were then returned through the REST and GraphQL content APIs to any reader, including anonymous visitors. Fixed in 26.11.03-01 and later, and in LTS 25.07.10 v27. Referenced contentlets are now read as the requesting user, and a reference the reader cannot read is returned with only its identifier and language.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-121987

### CVE-2026-126098 — HIGH (CVSS: 8.7)

- Published: 2026-12-04T21:17:47.007
- Description: Missing authorization in the API token REST endpoint GET /api/v1/apitoken/{tokenId}/jwt in dotCMS through 26.10.29-01, and in the 25.07 LTS line, allows an authenticated back-end user with access to the Users tool to retrieve the working token of any other user, including administrators and integration accounts, and then act with that account's full rights. No administrator role is required. Fixed in 26.11.02-01 and later: the endpoint has been removed, a token is shown only once in the response that creates it, and administrators and user managers can still list and revoke other users' tokens but can no longer read them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126098

### CVE-2026-126099 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-04T21:17:47.130
- Description: The Velocity template sandbox (SecureIntrospectorImpl) in dotCMS through 26.11.03-01, and in the 25.07 LTS line, did not stop templates from reaching servlet container internals through the request and session objects. A back-end user who can edit templates, containers or widgets, without the CMS Administrator or Scripting Developer role, could use a container object to create an embedded script interpreter and run arbitrary Java code and operating system commands on the server. The original chain is blocked from 26.10.19-01; the remaining routes to the container objects are closed in 26.11.06-03 and later, where templates can no longer unwrap the request, response or session or call methods on servlet container, script interpreter, CDI, EL or JSP types.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126099

### CVE-2026-126105 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:47.890
- Description: Incorrect authorization in the legacy category edit action (EditCategoryAction, delete command) in dotCMS versions through 26.10.29-01, including the 25.07.10 LTS line, allows an authenticated back-end user who holds only READ permission on a category to remove that category's individual permissions and all of its hierarchy and content assignments. The removals ran and were committed before the Edit permission check, so the request reported a permission error but the changes stayed. The category is detached from its parent and sub-categories, cleared from all content tagged with it, and falls back to inherited permissions, with no undo. Administrators triggering the same command got the same partial result.

Fixed in 26.11.02-01 and later. The legacy category edit screens, their Struts actions and the legacy category JSON endpoint have been removed; categories are managed through the Categories portlet and the /api/v1/categories REST API, which check Edit permission before deleting.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126105

### CVE-2026-126106 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-04T21:17:48.013
- Description: An authentication bypass in the native password check (LoginFactory.passwordMatch) in dotCMS versions before 26.11.09-01 allowed a login to succeed when the supplied password equalled the account's stored password value, for any account whose stored value was not in the current secure hash format. Accounts created through SAML single sign-on, and LDAP or CAS directory accounts on some configurations, were stored with such values. An unauthenticated attacker who knew a directory account's login name, or who obtained the stored password value of a SAML-provisioned account, could sign in as that user through the native login, the REST authentication API and other password-checking paths, including as an administrator when the account held administrative roles. Default installations that use only local accounts with hashed passwords had no affected accounts.

Fixed in 26.11.09-01 and later. Passwords are now compared only through the hash verifier, reserved placeholder values are rejected, and SAML, LDAP and CAS accounts are given a secure hash of a random secret.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126106

### CVE-2026-126111 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-04T21:17:48.510
- Description: Missing secure processing in the XSLT transformer of the Velocity $xslttool view tool in dotCMS allows a back-end user who can author Velocity code that is allowed to call the tool (the Scripting Developer role, with scripting enabled through ENABLE_SCRIPTING) to call Java methods from an XSLT stylesheet and so execute arbitrary code on the server as the dotCMS service user. Whether the code runs depends on the Java runtime's default for XSLT extension functions: it is exploitable with a default configuration on releases that run on Java 21 or earlier, which includes every 25.07.10 LTS release and mainline releases through 26.06.02-01. Mainline releases 26.06.04-01 through 26.10.29-01 run on Java 25, which blocks extension functions by default, and are exploitable only when the JVM is started with extension functions enabled. Fixed in 26.11.02-01 and later: the tool's XSLT transformer now always enables secure processing, which disables extension functions regardless of the Java version.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126111

### CVE-2026-126113 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:48.640
- Description: Improper privilege management in the Job Scheduler in dotCMS allows a back-end user who can save scheduled jobs to schedule the built-in content import job, which then imported the user's CSV file as the system user. The user can create and publish content in content types and sites they have no permission to write, and the job also creates a directory and writes an import report on the server. On releases before 26.10.29-01 any back-end user with access to a single tool could reach the Job Scheduler (see SI-119); from 26.10.29-01 it takes a non-administrator who holds the Scheduler tool. Fixed in 26.11.06-03 and later: a scheduled content import now runs as the user who saved the job, with that user's content permissions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126113

### CVE-2026-126114 — HIGH (CVSS: 8.2)

- Published: 2026-12-04T21:17:48.760
- Description: Use of a shared cache containing sensitive information in the content REST API in dotCMS through 26.11.03-01 allows later readers of a contentlet to receive the related content that an earlier, more privileged user loaded for it. When a user read content with related content included (GET /api/v1/content/{id}?depth=N, which the content editor requests whenever an editor opens existing content), the related contentlets as that user saw them, including items others may not read, unpublished drafts and never-published content, were written into the cached copy of the contentlet. Every later reader of that contentlet through the content REST endpoints or content search then received them until the entry left the cache. Under the default anonymous content API setting (CONTENT_APIS_ALLOW_ANONYMOUS=READ) no authentication is required; otherwise any authenticated user who can read the parent contentlet can see the leaked data. Fixed in 26.11.06-03 and later: reading related content no longer changes the cached contentlet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126114

### CVE-2026-129974 — HIGH (CVSS: 7.7)

- Published: 2026-12-04T21:17:49.763
- Description: When a table was renamed into a different namespace, Polaris did not validate the table's stored locations against the destination namespace, as it does when a table is created: neither the catalog's allowed locations, nor the namespace boundary (unless ALLOW_UNSTRUCTURED_TABLE_LOCATION is enabled), nor overlap with the destination's sibling tables was checked, and the renamed table kept its old location. In addition, the location checks applied to existing tables when committing and when vending storage credentials did not compare the table's location with its parent namespace's location. A principal able to create and drop tables in one namespace and create tables in another could therefore cause a table to point outside the boundaries of its namespace, including at the location of tables that are created later by other principals. Storage credentials vended for the renamed table then covered that data and remained valid for access after the principal's privileges on the original namespace were revoked, allowing the data to be read, overwritten or deleted. Views are affected by the same rename gap, but Polaris does not vend credentials for views.



Exploitation requires an authenticated principal with permission to create and drop tables in the source namespace, to create tables in the destination namespace, and to read and write data on the renamed table, plus another principal that later creates tables under the location the attacker has claimed. The optimized sibling check (OPTIMIZED_SIBLING_CHECK), when enabled, prevents the overlap part of the issue but not the missing namespace-boundary validation.



This issue affects Apache Polaris: from 0.9.0 before 1.9.0.



Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, a table or view rename validates locations as if the entity were created in the destination namespace, and existing tables are validated against their parent namespace's location on commit and credential vending. Note that this is a behavior change: with ALLOW_UNSTRUCTURED_TABLE_LOCATION=false (the default), renaming a table into another namespace is only possible if its location lies within the destination namespace's location, and existing tables whose location lies outside their namespace's location are refused at commit and credential vending with HTTP 403.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129974

### CVE-2026-130019 — HIGH (CVSS: 8.7)

- Published: 2026-12-04T21:17:51.130
- Description: When a table is loaded or committed, Polaris read the table metadata file from the table's own storage and used the location and the write.data.path / write.metadata.path values it contained, without comparing them to the locations recorded for the table in Polaris. A commit then persisted these values as the table's stored locations, and storage credentials vended for the table were scoped to them. A principal with write access to the storage of one table could therefore modify that table's metadata file so that it named the location of another table, and then obtain vended storage credentials covering the other table's data. These credentials allow reading, writing and deleting that data, and are issued even when per-table credential scoping (for example STS) is in use and with default settings.



Exploitation requires an authenticated principal that can write to a table's storage (for example with the credentials vended for its own table) and commit to that table. The data that can be reached is bounded by the storage role the catalog is configured with.



This issue affects Apache Polaris: from 0.9.0 before 1.9.0.



Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, loading a table whose metadata location or write paths differ from those recorded in Polaris is refused. Tables last committed by Polaris before 1.3.0 do not have these values recorded and are not protected until their next commit, which then validates and records all their locations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130019

### CVE-2026-132098 — HIGH (CVSS: 8.7)

- Published: 2026-12-04T21:17:51.800
- Description: Deserialization of untrusted data in the XStream reader used for push publishing bundles (XStreamHandler) in dotCMS versions before 26.11.06-03 allows a back-end user who can upload bundles (Publishing Queue access), or a sender holding a push publishing endpoint credential, to have the server rebuild arbitrary Java types from a crafted bundle. The type trusted list was logged but not enforced, and with gadget classes available on the classpath this can lead to remote code execution as the dotCMS service account.

Fixed in 26.11.06-03 and later. Bundle reads now rebuild only the types on a narrowed trusted list (shaded third-party libraries are excluded); a bundle naming any other type fails to import and the failure names the refused type. Installations whose bundles legitimately carry custom or plugin classes can add their packages with the xstream.trusted.list.extra.patterns property.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132098

### CVE-2026-132101 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:52.040
- Description: Missing authorization in content creation (ESContentletAPIImpl.checkPermission) and in the Variants REST API (/api/v1/variants) in dotCMS versions before 26.11.17-01 allows a back-end user who holds WRITE permission on a content type to create content, including file assets, on any site or folder of the instance, even without any permission on that site, because new content was checked only against the content type. In the same versions any authenticated back-end user could create variants, and promoting a variant replaced page layouts without checking the user's permission on the affected pages.

Fixed in 26.11.17-01 and later. Creating content now also requires Add Children permission on the destination site or folder, the Variants API requires the Experiments tool, and promoting a variant checks PUBLISH or EDIT permission on every affected content item and PUBLISH permission on every affected page before any change is made.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132101

### CVE-2026-132109 — HIGH (CVSS: 7.6)

- Published: 2026-12-04T21:17:52.643
- Description: Incorrect authorization in the binary exporter servlet (BinaryExporterServlet, /contentAsset) and in legacy content editing code (the ContentletAjax DWR methods cancelContentEdit and saveContent, and ViewContentletAction) in dotCMS versions before 26.11.10-02 allows an authenticated back-end user who is able to set an attribute in their own HTTP session, for example through Velocity they can author, to delete any content item with all of its versions and to download binary files they have no permission to read. These code paths trusted a list of content identifiers from a session attribute that dotCMS no longer writes, and acted on every listed item as the system user.

Fixed in 26.11.10-02 and later. Every read of the unused session attribute was removed, so these paths now apply only the logged-in user's permissions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132109

### CVE-2026-132110 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T21:17:52.763
- Description: Improper authorization in the Scripting Developer check of the restricted Velocity view tools ($dotsecrets, $sql, $xslttool and the SQL method of $macro) in dotCMS versions before 26.11.10-02 allows any authenticated back-end user who can author Velocity code (templates, containers, widgets or files), without holding the Scripting Developer role, to run these tools as if they held it. The check identified the author of the calling code from the Velocity template name, which a template author can influence, so code saved by a non-developer could be attributed to content last saved by a Scripting Developer. On the default configuration this exposes values stored in the Velocity secrets app for the site and the System Host, and the result can be rendered to anonymous visitors. Where scripting or Velocity SQL access to the dotCMS database is enabled, it also reaches those tools. The same flawed check also prevented $xslttool and the $macro SQL method from working for legitimate Scripting Developers.

Fixed in 26.11.10-02 and later. The restricted tools now decide access from the author of the code as reported by the renderer, not from the template name, and only users holding the Scripting Developer role pass. Code assembled at render time with #evaluate or $render.eval no longer reaches these tools, and CMS Administrators without the Scripting Developer role no longer pass the check.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132110

### CVE-2026-132111 — HIGH (CVSS: 7.7)

- Published: 2026-12-04T21:17:52.883
- Description: Improper authentication in the legacy login path (LoginFactory.doLogin) in dotCMS versions before 26.11.11-01 allows any authenticated user, including a front-end user, to sign in as another account, including a CMS Administrator, with any password on installations configured with the LDAP pre-authenticator (auth.pipeline.pre). When the directory did not authenticate the account, the login accepted the pre-authenticator's fallback result without checking the password stored in dotCMS. The path was reachable through credentials supplied in the request URI to several legacy back-end AJAX actions; in releases where ALLOW_BASIC_AUTH defaults to JWT_TOKEN it additionally requires ALLOW_BASIC_AUTH=ALL. Default installations without the LDAP pre-authenticator are not affected. The REST, Basic and WebDAV logins were not affected.

Fixed in 26.11.11-01 and later. The legacy login now requires the password stored in dotCMS after the pre-authenticator answers, as the REST login already did, refuses inactive accounts on the directory path, and the legacy AJAX actions no longer accept user names and passwords in the request URI.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132111

### CVE-2026-132115 — HIGH (CVSS: 8.6)

- Published: 2026-12-04T21:17:53.370
- Description: Missing authorization in legacy DWR role management methods (RoleAjax: addNewRole, updateRole, deleteRole, lockRole, unlockRole and addNewLayout) in dotCMS versions before 26.11.17-01 allows any authenticated back-end user with access to the Users portlet, without being an administrator, to create, modify, move, lock, unlock and delete roles. Because the CMS Administrator role could be moved under a role the user already holds, the user could gain CMS Administrator privileges, and from there any capability available to administrators, including installing plugins that run code on the server.

Fixed in 26.11.17-01 and later. The legacy methods were removed, role and tool group changes from the Roles & Tools screen now go through REST endpoints that require a CMS Administrator, and role moves now take effect immediately.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132115

### CVE-2026-132116 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T21:17:53.493
- Description: SQL injection in the Integrity Checker conflict-fix logic (POST /api/integrity/_fixconflictsfromremote and the role, content type, folder and site integrity checkers) in dotCMS Enterprise versions before 26.11.17-01 allows a caller holding either an administrator API token or a configured push publishing endpoint secret to read and modify the dotCMS database. Identifiers taken from an uploaded conflict file were stored and later concatenated into SQL statements. On the endpoint-secret path no dotCMS user or administrator check applies, so a compromised or malicious sending server, or anyone holding the endpoint secret, could reach the receiving server's database.

Fixed in 26.11.17-01 and later. All values used in the integrity fix statements are now bound as parameters.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132116

### CVE-2026-144419 — HIGH (CVSS: 7.4)

- Published: 2026-12-04T21:17:55.137
- Description: Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.9, 1.30.6, and 1.31.2, AuthorizationPolicy rules using methods in DENY policies or notMethods in ALLOW policies compile to a case-sensitive :method matcher. An HTTP/2 request can change only the method case, such as post instead of POST, avoid the rule, and reach the workload. HTTP/1.1 is not affected because its codec rejects non-uppercase methods. This issue is fixed in versions 1.29.9, 1.30.6, and 1.31.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144419

### CVE-2026-144420 — HIGH (CVSS: 7.7)

- Published: 2026-12-04T21:17:55.333
- Description: Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.9, 1.30.6, and 1.31.2, in ambient mode, RegisterEdsShim uses krt.FetchOne on the ServicesByAddress index to resolve an IP-addressed waypoint owner. A tenant-controlled ServiceEntry.spec.addresses value equal to the waypoint ClusterIP creates two matches, triggers a panic, and leaves istiod crash-looping until the colliding ServiceEntry is removed. This issue is fixed in versions 1.29.9, 1.30.6, and 1.31.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144420

### CVE-2026-144427 — HIGH (CVSS: 7.5)

- Published: 2026-12-04T21:17:55.737
- Description: Note: CVE-2026-144427 corrects the affected versions in the original advisory for CVE-2026-39304. That advisory incorrectly listed the affected Apache ActiveMQ Classic 5.x versions as "before 5.19.4". Version 5.19.4 is affected. The fix was released in 5.19.5, so the correct range is "before 5.19.5". The affected 6.x range is unchanged.



Description from CVE-2026-39304  (with updated version info):



Denial of Service via Out of Memory vulnerability in Apache ActiveMQ Client, Apache ActiveMQ Broker, Apache ActiveMQ.



ActiveMQ NIO SSL transports do not correctly handle TLSv1.3 handshake KeyUpdates triggered by clients. This makes it possible for a client to rapidly trigger updates which causes the broker to exhaust all its memory in the SSL engine leading to DoS.

Note: TLS versions before TLSv1.3 (such as TLSv1.2) are broken but are not vulnerable to OOM. Previous TLS versions require a full handshake renegotiation which causes a connection to hang but not OOM. This is fixed as well.




This issue affects Apache ActiveMQ Client: before 5.19.5, from 6.0.0 before 6.2.4; Apache ActiveMQ Broker: before 5.19.5, from 6.0.0 before 6.2.4; Apache ActiveMQ All: before 5.19.5, from 6.0.0 before 6.2.4; Apache ActiveMQ: before 5.19.5, from 6.0.0 before 6.2.4.



Users are recommended to upgrade to version 6.2.4 or 5.19.5, which fixes the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144427

### CVE-2026-144884 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-04T21:17:56.150
- Description: A vulnerability was determined in D-Link DIR-505 1.10B02. The affected element is the function get_input_entries of the file webfile_cgi.cgi of the component Web UI. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144884

### CVE-2026-145238 — HIGH (CVSS: 7.7)

- Published: 2026-12-04T21:17:57.373
- Description: Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, parseAndValidateDebugRequest in pilot/pkg/xds/debuggen.go ignored errors from url.Parse for an istio.io/debug XDS resource name and dereferenced a nil URL. A malformed name such as %zz sent over istio.io/debug XDS on port 15012 crashes istiod before the namespace allowlist check. The caller must have a valid mesh identity, such as a workload certificate or service-account token with audience istio-ca, and can repeatedly deny control-plane service. This issue is fixed in versions 1.30.8 and 1.31.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145238

### CVE-2026-145240 — HIGH (CVSS: 7.4)

- Published: 2026-12-04T21:17:57.930
- Description: Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, sidecar TPROXY mode placed the RELATED,ESTABLISHED conntrack fast path in ISTIO_INBOUND before redirection to Envoy port 15006. Reusing the same source IP and port for a new connection to the same destination, and therefore the same full 4-tuple, while a closed connection remains under nf_conntrack_tcp_timeout_close makes the new SYN match the stale entry and jump to ISTIO_DIVERT, delivering plaintext directly to the application without STRICT mTLS or AuthorizationPolicy enforcement. This issue is fixed in versions 1.30.8 and 1.31.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145240

### CVE-2026-55109 — HIGH (CVSS: 8.8)

- Published: 2026-12-04T21:17:58.900
- Description: Missing Authorization vulnerability in Apache Ozone Recon.

Recon exposes a state-changing administrative endpoint, PUT /api/v1/datanodes/remove, to any authenticated but non-administrative user.


This issue affects Apache Ozone: 2.0.0, from 2.1.0 through 2.1.1.



Users are recommended to upgrade to version 2.1.2, 2.2.0 or later, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-55109

### CVE-2026-135759 — HIGH (CVSS: 7.0)

- Published: 2026-12-04T22:18:12.323
- Description: A directory traversal vulnerability in the importLicense function of Revenera FlexNet Publisher lmadmin versions 11.19.10 and prior allows a remote authenticated administrator to write arbitrary files outside the intended directory through a crafted VENDOR line in an imported license file. This vulnerability can be chained with CVE-2026-19572.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135759

### CVE-2026-135760 — HIGH (CVSS: 8.6)

- Published: 2026-12-04T22:18:12.443
- Description: External control of a file path in Revenera FlexNet Publisher lmadmin versions 11.19.10 and prior allows a remote authenticated administrator to inject a Log4j FileAppender path through the system configuration endpoint. When the service restarts, it creates an arbitrary file, such as an executable script, at a location the attacker chooses. This vulnerability can be chained with CVE-2026-19572.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135760
