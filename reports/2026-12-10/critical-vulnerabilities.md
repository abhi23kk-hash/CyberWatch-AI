# Critical Vulnerability Watch

Generated: 2026-12-10 19:58 UTC
Records included: 60

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-129475 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-03T20:17:34.890
- Description: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in the entity engine date filter used by the performFind service in Apache OFBiz 24.09.08 on all platforms allows an authenticated user with access to a find or lookup screen to inject SQL into database queries via the fromDateName and thruDateName request parameters.
Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129475

### CVE-2026-129819 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:35.503
- Description: Authorization Bypass Through User-Controlled Key in the timesheet and time entry services of Apache OFBiz 24.09 before 24.09.09 on all platforms allows an authenticated user with low-privilege access to the WorkEffort application, or to the Project Manager or Scrum plugins, to modify or delete other parties' timesheets and time entries, which feed invoicing, via the updateTimesheet, createTimeEntry, updateTimeEntry and deleteTimeEntry requests. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129819

### CVE-2026-129841 — HIGH (CVSS: 8.8)

- Published: 2026-12-03T20:17:35.830
- Description: Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') in portal page menu rendering in Apache OFBiz 24.09 before 24.09.09 on all platforms allows an authenticated user with access to an application that lists portal pages in its menu, such as the example or myportal plugins, to execute arbitrary code on the server via a crafted portal page name. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129841

### CVE-2026-129901 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:35.947
- Description: Use of Incorrect Operator in the WorkEffort delete permission check in Apache OFBiz 24.09 before 24.09.09 on all platforms allows an authenticated user with view access to the work effort application to delete arbitrary work efforts, including tasks, projects, calendar events and production runs, via the deleteWorkEffort service. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129901

### CVE-2026-129917 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:36.177
- Description: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') in the image frame feature of the Catalog Manager in Apache OFBiz 24.09 before 24.09.09 on all platforms allows an authenticated user with view access to the catalog application to read image files from, and write generated image files to, locations outside the configured image directory via the productId and imageName parameters. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129917

### CVE-2026-133677 — HIGH (CVSS: 8.8)

- Published: 2026-12-03T20:17:36.910
- Description: External Control of File Name or Path in ScreenFactory in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a low-privileged authenticated user who can upload a file, for example through the Content Manager, and who has view access to Order Manager or update access to Marketing, to execute arbitrary code on the server via a file: screen location passed to the order print, order email and marketing contact-list email services. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133677

### CVE-2026-133679 — HIGH (CVSS: 8.0)

- Published: 2026-12-03T20:17:37.023
- Description: External Control of File Name or Path in SurveyWrapper in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a low-privileged authenticated user with catalog create and content upload permissions to execute an uploaded FreeMarker template on the server, with write access to the entity layer that allows escalation to full administrator, via a file: survey template location on a product store survey that is rendered when any shopper adds the product to the cart. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133679

### CVE-2026-133711 — HIGH (CVSS: 8.0)

- Published: 2026-12-03T20:17:37.140
- Description: Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') in the Human Resources training approvals form in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a low-privileged authenticated user with Human Resources view and create access to execute arbitrary code on the server via a training request whose approval status is evaluated as a Groovy condition when the training approvals list is displayed. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133711

### CVE-2026-133731 — HIGH (CVSS: 8.8)

- Published: 2026-12-03T20:17:37.260
- Description: External Control of File Name or Path in MimeTypeHtmlTemplate in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a low-privileged authenticated user with Content Manager view access to read arbitrary local files, or with Content Manager create access to execute an uploaded FreeMarker template, via the HTML template location of a MIME type, which is used whenever any visitor, including an anonymous one, views content of that type. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133731

### CVE-2026-133732 — HIGH (CVSS: 8.8)

- Published: 2026-12-03T20:17:37.390
- Description: Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') in the product feature services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a low-privileged authenticated user with catalog view access to execute arbitrary code on the server via an expression stored in a product feature description, which is evaluated when a financial account product using that feature is ordered. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133732

### CVE-2026-133741 — HIGH (CVSS: 8.8)

- Published: 2026-12-03T20:17:37.620
- Description: Missing Critical Step in Authentication in LoginServices in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a user who is already authenticated by the servlet container, on installations that enable Tomcat single sign-on (security.login.tomcat.sso=true, off by default) behind a container realm, to log in to OFBiz as any other user, including an administrator, via the user name submitted to the login request. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133741

### CVE-2026-134928 — HIGH (CVSS: 7.5)

- Published: 2026-12-03T20:17:37.837
- Description: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') in the catalog URL filters in Apache OFBiz 24.09 before 24.09.09 on all platforms allows an unauthenticated remote attacker to read files under a web application's WEB-INF directory, such as its deployment descriptor and controller configuration, via path traversal sequences in the view index, view size, view sort or search string values of catalog product and category URLs. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134928

### CVE-2026-135072 — HIGH (CVSS: 7.5)

- Published: 2026-12-03T20:17:37.957
- Description: Authorization Bypass Through User-Controlled Key in the ecommerce forum and blog content views in Apache OFBiz 24.09 before 24.09.09 on all platforms allows an unauthenticated remote attacker to read any content record, including unpublished content, via the content id parameter of the ViewForumMessage, ViewBlogArticle and ViewResponse requests. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135072

### CVE-2026-135076 — HIGH (CVSS: 8.8)

- Published: 2026-12-03T20:17:38.200
- Description: Direct Request ('Forced Browsing') in the catalog image management services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote authenticated user with only catalog view permission to approve pending product images and make their private data resources public via the updateStatusImageManagement and setImageDetail requests. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135076

### CVE-2026-135077 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:38.330
- Description: Direct Request ('Forced Browsing') in the accounting party GL account services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote authenticated user without general ledger permissions to create, update or delete the GL account mapping of any party, redirecting that party's financial postings, via the createPartyGlAccount, updatePartyGlAccount and deletePartyGlAccount requests. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135077

### CVE-2026-135086 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:38.567
- Description: Direct Request ('Forced Browsing') in the accounting financial account role services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote authenticated user without accounting update or delete permissions to modify, expire or delete the party roles of any financial account via the updateFinAccountRole and deleteFinAccountRole requests. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135086

### CVE-2026-136802 — HIGH (CVSS: 7.5)

- Published: 2026-12-03T20:17:38.977
- Description: Missing Authentication for Critical Function in the WorldPay payment notification handler in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote unauthenticated attacker to approve unpaid orders or cancel other customers' orders via forged requests to the worldPayNotify endpoint. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136802

### CVE-2026-136804 — HIGH (CVSS: 7.5)

- Published: 2026-12-03T20:17:39.120
- Description: Missing Critical Step in Authentication in the PayPal payment notification handler in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote unauthenticated attacker to approve unpaid orders and record forged payments for them via forged requests to the payPalNotify endpoint. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136804

### CVE-2026-136826 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:39.473
- Description: Direct Request ('Forced Browsing') in the order requirement services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote user with only order manager view access to update, approve or delete any requirement via direct requests to updateRequirement, approveRequirement and deleteRequirementAndRelated. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136826

### CVE-2026-136827 — HIGH (CVSS: 7.1)

- Published: 2026-12-03T20:17:39.587
- Description: Direct Request ('Forced Browsing') in the manufacturing production run services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote user with only manufacturing view access to create, update, schedule, cancel and run any production run, issue materials to it and declare its output, creating inventory, via direct requests to the production run services. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136827

### CVE-2026-136828 — HIGH (CVSS: 8.1)

- Published: 2026-12-03T20:17:39.700
- Description: Authorization Bypass Through User-Controlled Key in the work effort association services in Apache OFBiz 24.09 before 24.09.09 on all platforms allows a remote authenticated user with the work effort role permission to associate work efforts they do not own, and so expose other users' private tasks through a public iCalendar feed, via the workEffortIdFrom and workEffortIdTo parameters of the work effort association requests. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136828

### CVE-2026-136829 — HIGH (CVSS: 7.5)

- Published: 2026-12-03T20:17:39.810
- Description: Use of Non-Canonical URL Paths for Authorization Decisions in the password-reset session check in Apache OFBiz 24.09 before 24.09.09 on all platforms allows an attacker holding a valid password-reset token for an account to render other views with that account's permissions, without changing its password, via a view name appended to the passwordChange, updatePassword or logout request path. Users are recommended to upgrade to version 24.09.09, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136829

### CVE-2026-143882 — HIGH (CVSS: 7.7)

- Published: 2026-12-03T20:17:45.097
- Description: A weakness has been identified in Edimax BR-6208AC 1.03. This issue affects some unknown processing of the file /bin/webs of the component Web Management Server. Executing a manipulation can lead to out-of-bounds read. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143882

### CVE-2026-143883 — HIGH (CVSS: 8.5)

- Published: 2026-12-03T20:17:45.373
- Description: A flaw has been found in Edimax BR-6208AC 1.03. The impacted element is the function formAccept of the file /goform/formAccept of the component Web-based Configuration Interface. This manipulation of the argument submit-url causes os command injection. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143883

### CVE-2026-144407 — HIGH (CVSS: 7.2)

- Published: 2026-12-03T20:17:47.813
- Description: Vue I18n is the internationalization plugin for Vue.js. In versions 9.14.5 and 10.0.8, and from 11.1.10 until 11.4.19 and 12.0.0-alpha.4 until 12.0.0-alpha.10, sanitizeTranslatedHtml() in packages/shared/src/sanitize.ts parses attributes with regular expressions that disagree with the browser tokenizer when an unquoted attribute value contains a quote. When escapeParameter is enabled and an attacker-controlled translation is rendered as HTML through v-html or server rendering, the translation can cause the sanitizer to consume the opening quote of a real href or src attribute as part of a false attribute, leaving a javascript: URL unchecked. The browser then recognizes the executable URL, which can produce DOM XSS in the application origin, including an iframe form that requires no user interaction. Escaped interpolation parameters alone cannot create the required value shape. This issue is fixed in versions 11.4.19 and 12.0.0-alpha.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144407

### CVE-2026-144408 — HIGH (CVSS: 7.2)

- Published: 2026-12-03T20:17:48.167
- Description: Vue I18n is the internationalization plugin for Vue.js. In versions 9.14.5 and 10.0.8, and from 11.1.10 until 11.4.19 and 12.0.0-alpha.4 until 12.0.0-alpha.10, sanitizeTranslatedHtml() in packages/shared/src/sanitize.ts fails to inspect a javascript: URL when escapeParameter is enabled and an attacker-controlled translation ends with an unterminated href or src attribute value. When that translation is rendered as HTML during SSR, the browser continues tokenizing the value into later page markup, closes it at a later quote, and emits the element with the executable URL. This can cause stored XSS in the application origin, including an iframe variant that needs no user interaction. Client-only innerHTML fragment parsing is not affected because the incomplete tag is dropped at the end of the fragment. This issue is fixed in versions 11.4.19 and 12.0.0-alpha.10.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144408

### CVE-2026-144409 — HIGH (CVSS: 7.3)

- Published: 2026-12-03T20:17:48.350
- Description: Vue I18n is the internationalization plugin for Vue.js. From 7.0.0 until 11.4.14 and from 12.0.0-alpha.1 until 12.0.0-alpha.5, locale-indexed merge and setter APIs use attacker-controlled locale names without requiring own properties or rejecting names inherited from Object.prototype. In modern releases, mergeLocaleMessage() can write into Object.prototype through the special double-underscore proto accessor. The related setters can replace the prototype of shared message or format containers through the double-underscore proto accessor, allowing cross-instance or cross-request resource injection. Applications that pass untrusted locale values or locale-keyed resource objects can experience prototype pollution, built-in modification, denial of service, bypassed checks, or stronger gadget-dependent effects. This issue is fixed in versions 11.4.14 and 12.0.0-alpha.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144409

### CVE-2026-18155 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-03T20:17:48.553
- Description: IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 and could allow a remote attacker to execute arbitrary code due to deserialization of untrusted data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-18155

### CVE-2026-18158 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-03T20:17:48.740
- Description: IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1  could allow a remote attacker to execute arbitrary code due to deserialization of untrusted data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-18158

### CVE-2026-18160 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-03T20:17:49.070
- Description: IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to missing authentication for critical functions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-18160

### CVE-2026-18168 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-03T20:17:49.257
- Description: IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0,  and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to improper neutralization of user-controlled input during JavaScript evaluation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-18168

### CVE-2026-86092 — HIGH (CVSS: 7.0)

- Published: 2026-12-03T20:17:51.543
- Description: The user-mode verifier for the I2S configure system call, z_vrfy_i2s_configure() in drivers/i2s/i2s_handlers.c, validated the caller-supplied struct k_mem_slab * with K_SYSCALL_OBJ(). That is a point-in-time check: it confirms the object type, that the object is initialized, and that the calling thread holds permission on it, but it places no hold on the object's lifetime. The validated pointer is then copied into the driver's per-direction stream state (for example drv_data->rx.cfg.mem_slab in drivers/i2s/i2s_nrfx.c) and is dereferenced long after the system call returns.

The lifetime of a kernel object allocated with k_object_alloc() is driven solely by its permission bitmask; a pointer retained by the kernel is not represented there. A user thread that holds the last permission on such a slab can free it at any time after the check, either by calling k_object_release() or simply by terminating, at which point unref_check() in kernel/userspace/userspace.c releases both the object metadata and the struct k_mem_slab storage back to the kernel heap. The subsequent i2s_buf_write(), i2s_buf_read(), or driver DMA/ISR completion then calls k_mem_slab_alloc() / k_mem_slab_free() through the stale pointer.

The result is a supervisor-mode use-after-free reachable from an unprivileged user thread: the freed block is read and written (free_list, wait queue, info.num_used) after the attacker can have caused it to be reused by an unrelated kernel object, which undermines the isolation that CONFIG_USERSPACE is meant to provide. Exploitation requires CONFIG_USERSPACE together with CONFIG_DYNAMIC_OBJECTS, and an application that hands a dynamically allocated, initialized memory slab to a user thread that becomes its last permission holder — k_mem_slab_init() is not itself a system call, so a user thread cannot create such a slab unaided. Builds that use only statically declared slabs (K_MEM_SLAB_DEFINE) are unaffected.

The fix replaces the check with K_SYSCALL_OBJ_STATIC(), which additionally rejects objects carrying K_OBJ_FLAG_ALLOC, so only slabs that can never be freed reach the driver.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-86092

### CVE-2026-108183 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-03T21:17:52.920
- Description: IBM i 7.3, 7.4, 7.5, and 7.6 could allow an unauthenticated remote attacker to execute arbitrary commands in Advanced Job Scheduler for i. By sending specially crafted network requests to the service, a bad actor could exploit this vulnerability to execute arbitrary operating system commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-108183

### CVE-2026-112767 — HIGH (CVSS: 7.0)

- Published: 2026-12-03T21:17:53.827
- Description: A privileged executable search-path vulnerability in the UpdateParam.bat script included with Silicon Labs CP210x Universal Windows Driver version 11.6.0 allows a local attacker with sufficient filesystem access to execute arbitrary code with elevated privileges when an administrator runs the script. The script invokes regedit.exe without specifying an absolute trusted path, potentially causing an attacker-controlled executable placed in the driver package directory to execute instead of the legitimate Windows registry editor. The corrected version is 11.6.0 02-OCT-2026 release.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112767

### CVE-2026-141356 — HIGH (CVSS: 8.2)

- Published: 2026-12-03T21:18:00.350
- Description: apko versions before 1.5.6 and melange versions before 0.66.1 can expose HTTP Basic Authentication credentials embedded in APK repository URLs. Affected builds can write usernames and passwords in cleartext to logs and error messages, including at the default log level. apko can also expose these credentials in package and index cache directory names and exported trace spans. Anyone with access to this output may obtain the credentials. The earlier fix for CVE-2024-36127 redacted repository URLs during YAML serialization, leaving these other exposure paths open.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141356

### CVE-2026-143935 — HIGH (CVSS: 8.5)

- Published: 2026-12-03T21:18:04.990
- Description: A vulnerability has been found in Edimax BR-6208AC 1.03. This affects the function formWlbasic of the file /goform/formWlbasic of the component Web-based Configuration Interface. Such manipulation of the argument rootAPmac leads to os command injection. The attack may be launched remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143935

### CVE-2026-144425 — HIGH (CVSS: 8.2)

- Published: 2026-12-03T21:18:12.753
- Description: In melange versions 0.46.0 through 0.66.0, melange initramfs can log credentials embedded in APK repository and keyring URLs at the default log level. Starting in 0.46.1, melange source get can also log credentials embedded in Git checkout URLs and expose credentials in clone error messages. Anyone who can read the resulting output, including public CI logs, may obtain the credentials. This issue is fixed in melange 0.66.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144425

### CVE-2026-144437 — HIGH (CVSS: 8.7)

- Published: 2026-12-03T21:18:12.893
- Description: PAPPL through 1.4.13 contains a divide-by-zero vulnerability in papplJobFilterImage() in pappl/job-filter.c that allows unauthenticated remote attackers to crash the printer application. Attackers can submit an IPP Print-Job with a tiny image declaring very high resolution, yielding a zero scaled dimension that triggers SIGFPE and aborts all in-progress jobs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144437

### CVE-2026-144438 — HIGH (CVSS: 8.7)

- Published: 2026-12-03T21:18:13.130
- Description: PAPPL 1.2.0 through 1.4.13 contains an integer overflow vulnerability in papplJobFilterImage() in pappl/job-filter.c when computing source rows for fill-scaled images. Unauthenticated remote attackers can submit an IPP Print-Job with a crafted tall, narrow PNG or JPEG and print-scaling=fill to trigger an out-of-bounds heap read that crashes the printer application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144438

### CVE-2026-144441 — HIGH (CVSS: 8.7)

- Published: 2026-12-03T21:18:13.573
- Description: Medusa 1.8.0 through 1.20.11 and 2.8.5 before 2.18.0 contains a prototype pollution vulnerability in buildOrder() (packages/core/utils/src/common/build-query.ts in 2.x) that splits each order key on dots and walks the segments without rejecting __proto__, constructor or prototype, so an order value of the form __proto__.<name> sets an attacker-named property on Object.prototype. In 2.8.5 through 2.17.x, prepareListQuery() passes the order query parameter to buildOrder(), so unauthenticated attackers can send one request with a crafted order parameter to Store API list endpoints that have no allowed-field list, such as /store/products, and the inherited property is then copied into later queries, for example by toRemoteQuery(), breaking API responses for all users until the server process restarts. The end-of-life 1.x line reaches the same code through buildQuery() from Admin API list endpoints and, in 1.20.x, from the unauthenticated /store/regions endpoint.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144441

### CVE-2025-15261 — HIGH (CVSS: 8.2)

- Published: 2026-12-03T22:17:18.600
- Description: Ladybird before commit 3a9a8e38f85 allows a local HTML document opened with a file URL to read arbitrary files accessible to the Ladybird process and exfiltrate their contents to an attacker-controlled HTTPS endpoint. All file URLs shared a tuple origin and Fetch therefore treated cross-file reads as same-origin. The first tagged fixed release is 2026.47.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-15261

### CVE-2026-144282 — HIGH (CVSS: 7.1)

- Published: 2026-12-03T22:17:32.137
- Description: The MongoDB Spark Connector has an insufficiently protected credentials weakness in its catalog table metadata. When the connection string with embedded credentials is set on the catalog, a Spark SQL user with basic privileges can read table metadata and see that connection string in plaintext. The result may be unintended disclosure of the configured database username and password.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144282

### CVE-2026-77300 — HIGH (CVSS: 7.1)

- Published: 2026-12-03T22:17:32.623
- Description: ITFlow provides an IT documentation, ticketing and accounting system for small managed service providers. In versions 26.12 and prior, the expires parameter of the share_generate_link action in agent/ajax.php is interpolated directly into a MySQL INTERVAL expression without any allowlist validation. sanitizeInput() only escapes quotes and backslashes — it provides zero protection in unquoted SQL contexts. An authenticated agent can inject arbitrary subqueries, encoding any database value as hours-until-expiry, then read it back from the unauthenticated guest share page. At time of publication, there are no publicly known patches.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-77300

### CVE-2026-118743 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-04T00:19:10.760
- Description: Server-side request forgery in Microsoft Copilot allows an authorized attacker to elevate privileges over a network.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118743

### CVE-2026-126604 — HIGH (CVSS: 7.4)

- Published: 2026-12-04T00:19:10.997
- Description: sanitize-filename (PyPI) < 1.2.1 is vulnerable to path traversal attacks. sanitize() removed blacklisted characters before applying Unicode NFKD normalization. Characters such as FULLWIDTH SOLIDUS (U+FF0F), FULLWIDTH REVERSE SOLIDUS (U+FF3C) and SMALL REVERSE SOLIDUS (U+FE68) passed the blacklist and became real path separators in the returned value. An attacker who controls the input filename could make sanitize() return an absolute path. Example, `sanitize("\uFF0F..\uFF0F..\uFF0F..\uFF0Fetc\uFF0Fpasswd")`
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126604

### CVE-2026-133300 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-04T00:19:11.157
- Description: Incorrect authorization in Azure Center for SAP Solutions allows an unauthorized attacker to execute code over a network.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133300

### CVE-2026-139934 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-04T00:19:11.340
- Description: Incorrect authorization in Azure API Management allows an unauthorized attacker to elevate privileges over a network.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-139934

### CVE-2026-144446 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:11.740
- Description: bitproto before 1.3.3 contains a code injection vulnerability that allows attackers to inject code into generated sources by embedding double quotes in .bitproto string constants. Attackers can supply a crafted schema whose constant closes the literal in the generated _bp.py module, executing Python code when developers or CI jobs import it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144446

### CVE-2026-144447 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:11.930
- Description: MassCube before 1.2.23 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying crafted pickle-based MS/MS library files to load_ms2_db. Attackers can distribute a malicious .pkl spectral library that _read_pickle passes to pickle.load, executing code with the privileges of the user running annotation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144447

### CVE-2026-144448 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:12.103
- Description: Cell-ACDC through 1.9.0 contains a code injection vulnerability that allows attackers to execute code by supplying malicious combined-measurement equations evaluated with pandas DataFrame.eval. Attackers can place a crafted custom_combine_metrics.ini file in an experiment folder containing equations like @os.system(...) to run shell commands when a user computes or saves measurements.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144448

### CVE-2026-144449 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:12.297
- Description: NNPDF EKO through 0.15.8 contains a path traversal vulnerability in EKO.read that allows attackers to write files outside the extraction directory via symbolic link tar members. Attackers can supply a crafted EKO tarball whose safe_extractall check ignores link targets, planting files like usercustomize.py to achieve code execution as the opening user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144449

### CVE-2026-144450 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:12.480
- Description: galpy through 1.12.2 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying a crafted pickle file loaded via the savefilename argument. Attackers can provide a malicious shared plot cache that plotPotentials, plotRotcurve, or similar functions unpickle without restriction, running a __reduce__ payload with the victim's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144450

### CVE-2026-144451 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:12.667
- Description: VIP (vip-hci) through 2.1.2 contains an unsafe deserialization vulnerability in Saveable.load that allows attackers to execute code by supplying crafted .npz files loaded with allow_pickle enabled. Attackers can embed a pickle __reduce__ payload in the _vip_object member that runs before class-name and version checks, gaining code execution with the victim's privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144451

### CVE-2026-144453 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T00:19:13.040
- Description: AgentCrew before 0.25.1 contains a server-side request forgery and local file read vulnerability that allows malicious MCP servers to fetch internal URLs and local files by supplying crafted $ref values in tool inputSchema. Attackers controlling an added MCP server can return schemas referencing credential files or internal metadata endpoints, which MCPService._format_tool_definition resolves via jsonref without user approval.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144453

### CVE-2026-144457 — HIGH (CVSS: 7.7)

- Published: 2026-12-04T00:19:13.790
- Description: CERN ROOT before 6.40.00 contains a stack-based buffer overflow vulnerability in TAuthenticate::SecureRecv() in net/auth/src/TAuthenticate.cxx, which reads a length string from the peer and receives that many bytes into a fixed 4096-byte stack buffer without checking the length against the buffer size. Attackers who control, or can intercept the connection to, a server that a ROOT client authenticates to with the legacy ROOT socket authentication, such as TSocket::CreateAuthSocket() or rootd:// connections using password (UsrPwd) authentication, can send an oversized length while the client receives the password salt, random tag or session token, overflowing the client's stack and crashing it or possibly executing code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144457

### CVE-2026-144458 — HIGH (CVSS: 8.5)

- Published: 2026-12-04T00:19:13.977
- Description: CERN ROOT before 6.40.00 contains a heap-based buffer overflow vulnerability in the loops that decompress multi-block payloads, including TBasket::ReadBasketBuffers(), TKey::ReadObj(), TKey::ReadObjWithBuffer(), TKey::ReadObjectAny(), TKey::Read(), TTreeCacheUnzip::UnzipBuffer(), TMessage::Uncompress() and RNTupleDecompressor::Unzip(), which pass the compressed and uncompressed sizes from each block header to R__unzip() without checking them against the bytes remaining in the input and output buffers. Attackers who supply a crafted ROOT file can make R__unzip() read past the input and write decompressed data past the end of the heap buffer, crashing the application or possibly executing code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144458

### CVE-2026-144464 — HIGH (CVSS: 7.1)

- Published: 2026-12-04T00:19:14.920
- Description: Appwrite 1.4.0 before 1.9.10 and 2.6.0 before 2.6.2 contains a path traversal vulnerability in the builds worker (src/Appwrite/Platform/Modules/Functions/Workers/Builds.php in current releases), which sanitizes the providerRootDirectory of a function or site only by stripping leading '.' and '/' characters with ltrim() and then appends it to the repository checkout path to choose the directory packaged into the deployment, so '..' segments survive. Authenticated users who can create or update functions or sites, for example with the functions.write or sites.write scope, can set providerRootDirectory on a Git-connected function or site to a value such as ../../../../../etc so that the builds worker packages a directory outside the checkout, then download the deployment to read files from the builds worker container, including other projects' deployments and builds on the storage volumes it mounts. In 2.6.0 and 2.6.1 only functions and sites connected through the Entire Git provider are affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144464

### CVE-2026-144468 — HIGH (CVSS: 7.0)

- Published: 2026-12-04T00:19:15.110
- Description: NGINX Unit 1.29.0 through 1.35.0 and the FreeUnit fork before 1.37.2 contain an OS command injection vulnerability in the tools/setup-unit helper, where unit_cmd() takes the unitd command line from the bracketed text in the title of any process whose ps output contains 'unit: main', without checking who owns that process. unit_sock_find() and unit_ctl_welcome() run that text as a command, and from 1.31.0 unit_restart() passes it to eval. Local unprivileged users can start a process titled like the unitd main process, so that an administrator who runs setup-unit as root, for example 'setup-unit ctl' without -s, 'sock find' or 'restart', executes a program or shell commands chosen by the attacker as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144468

### CVE-2026-144473 — HIGH (CVSS: 7.3)

- Published: 2026-12-04T00:19:15.510
- Description: Knot DNS 3.4.1 before 3.5.9 and 3.6.x before 3.6.1 contain a link following vulnerability in self_key() in src/libknot/quic/tls_common.c that, when QUIC or TLS is enabled without a configured certificate, creates the auto-generated private key file in the KASP database directory with open() without O_NOFOLLOW or O_EXCL and then changes its owner to the configured server user with fchown(). Local attackers who can write to the KASP database directory, such as the knot service account, can place a dangling symbolic link at the key path so that knotd, when started as root before it drops privileges, creates a file at an arbitrary location owned by the knot user, leading to privilege escalation to root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144473

### CVE-2026-144474 — HIGH (CVSS: 8.7)

- Published: 2026-12-04T00:19:15.687
- Description: Knot Resolver 6.0.9 before 6.5.1 contains a loop with unreachable exit condition in validate_keyset() in lib/layer/validate.c, where the loop that classifies a failed DNSKEY validation for extended DNS errors iterates over the zone cut's DNSKEY RRset with an 8-bit counter although the record count is 16-bit. Remote attackers who control the authoritative server of a signed delegation and can cause the resolver to look up a name in it can return more than 255 DNSKEY records with a bogus signature, so that the counter wraps and the loop walks past the end of the RRset, crashing or hanging the kresd worker.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144474
