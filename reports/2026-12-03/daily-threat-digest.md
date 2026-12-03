# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-03 16:44 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2025-8209 — MEDIUM (CVSS: 6.4)

- Published: 2026-11-26T17:17:05.527
- Description: The Ultimate Bootstrap Elements for Elementor plugin for WordPress is vulnerable to Stored Cross-Site Scripting via multiple widgets in all versions up to, and including, 1.5.3 due to insufficient input sanitization and output escaping on user supplied attributes. This makes it possible for authenticated attackers, with contributor-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-8209

### CVE-2026-102001 — MEDIUM (CVSS: 6.4)

- Published: 2026-11-26T17:17:05.690
- Description: The wpForo Forum plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'nickname / display_name (via WP core profile form); thread[body] carries the [quote data-userid=..] trigger' parameter in all versions up to, and including, 3.2.4 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the site administrator has disabled the profiles.mention_nicknames setting (which is off by default), causing apply_quotes() to use display_name rather than a sanitized nickname when building the data-mention attribute.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-102001

### CVE-2026-135205 — HIGH (CVSS: 7.4)

- Published: 2026-11-26T17:17:05.980
- Description: @fastify/middie is the plugin that adds Express-style middleware support to the Fastify web framework. In versions 9.3.6 through 9.3.9, a route or mount path written without a leading slash inside a plugin registered under a prefix is handled inconsistently: the middleware is mounted with a separating slash after the prefix, while the route is concatenated directly onto the prefix, so a request to the concatenated path reaches the route handler without running the middleware mounted for it. An attacker can use this to bypass authentication or other middleware-based access controls on the affected routes. The issue is fixed in @fastify/middie 9.3.10, and users should upgrade to 9.3.10 or later. As a workaround, begin all route and mount paths with a slash, or enforce authentication in a Fastify hook such as preHandler that runs after the router resolves the request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135205

### CVE-2026-135230 — HIGH (CVSS: 7.4)

- Published: 2026-11-26T17:17:06.117
- Description: @fastify/express is the plugin that lets an application run Express middleware and Express applications inside the Fastify web framework. In versions from 4.0.3 before 4.0.14, the plugin decodes certain percent-encoded characters in the request path that Express would otherwise keep encoded, including the Unicode line separator and paragraph separator characters, and leaves them raw. A JavaScript regular expression treats those two characters as line terminators, so a regular-expression mount path that relies on the dot metacharacter fails to match a request containing them while Fastify's own router still routes the request to its handler, and the middleware mounted on that regular-expression path is therefore skipped. An attacker can use this to bypass authentication or other middleware-based access controls on routes guarded by a regular-expression mount; string mount paths are not affected. The issue is fixed in @fastify/express 4.0.14, and users should upgrade to 4.0.14 or later. As a workaround, use string mount paths, avoid the dot metacharacter in regular-expression mounts by using a character class or the dotAll flag, or enforce authentication in a Fastify hook such as preHandler that runs after the router resolves the request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135230

### CVE-2026-135264 — HIGH (CVSS: 7.4)

- Published: 2026-11-26T17:17:06.243
- Description: @fastify/express is the plugin that lets an application run Express middleware and Express applications inside the Fastify web framework. In versions from 4.0.7 before 4.0.14, when middleware is mounted on a nested array of mount paths the plugin rewrites only the top level of the array, so paths inside a nested array are not adjusted for a plugin registered under a prefix and the middleware never runs for them, a nested regular-expression mount keeps its global or sticky flag and is matched statefully so it is skipped on alternating requests, a nested regular expression is not matched case-insensitively when case sensitivity is disabled, and nested dynamic paths are not covered by the earlier empty-segment check. An attacker can use any of these to bypass authentication or other middleware-based access controls on the affected routes. The issue is fixed in @fastify/express 4.0.14, and users should upgrade to 4.0.14 or later. As a workaround, flatten mount path arrays before passing them to the plugin, or enforce authentication in a Fastify hook such as preHandler that runs after the router resolves the request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135264

### CVE-2026-135270 — HIGH (CVSS: 7.4)

- Published: 2026-11-26T17:17:06.370
- Description: @fastify/express is the plugin that lets an application run Express middleware and Express applications inside the Fastify web framework. In versions from 4.0.5 before 4.0.14, a mount path that begins with an Express 5 optional leading segment written as a group is treated as relative and has a slash prepended when it is joined to the plugin prefix, which changes what the pattern matches so the middleware ends up mounted on a path that no longer corresponds to the real request paths. The middleware therefore never runs for requests that match the intended routes, while the Fastify routes still resolve to their handlers. An attacker can use this to bypass authentication or other middleware-based access controls on the affected routes. The issue is fixed in @fastify/express 4.0.14, and users should upgrade to 4.0.14 or later. As a workaround, mount the middleware on each path spelling explicitly, or enforce authentication in a Fastify hook such as preHandler that runs after the router resolves the request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135270

### CVE-2026-135279 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-26T17:17:06.490
- Description: @fastify/express is the plugin that lets an application run Express middleware and Express applications inside the Fastify web framework. In versions before 4.0.14, a request with an empty dynamic route parameter reaches a Fastify route handler while middleware mounted for that path inside an Express Router or sub-application is skipped, because Fastify's router accepts an empty value where Express requires a non-empty one, and an unanchored regular-expression mount passed to the plugin is bypassed the same way. An earlier fix covered only the mount paths passed to the plugin directly, not middleware mounted inside a routed Express application. An attacker can use this to bypass authentication or other middleware-based access controls on the affected routes, with the practical impact depending on what the empty value selects in the application. The issue is fixed in @fastify/express 4.0.14, and users should upgrade to 4.0.14 or later. As a workaround, enforce authentication in a Fastify hook such as preHandler that runs after routing, mount the middleware on a static parent path, or require non-empty values in the route params schema.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135279

### CVE-2026-135280 — HIGH (CVSS: 7.4)

- Published: 2026-11-26T17:17:06.613
- Description: @fastify/express is the plugin that lets an application run Express middleware and Express applications inside the Fastify web framework. In versions before 4.0.14, when an application enables case-insensitive routing, middleware mounted on a path can still be skipped in two cases: a string mount path or plugin prefix containing a Unicode character whose case folding differs from a plain lowercase conversion fails to match the lowercased request path, and a matcher that stays case-sensitive inside an Express Router or application, such as a regular expression without the ignore-case flag or an explicitly case-sensitive router, only matches its own casing. In both cases a request reaches the Fastify route handler while the path-scoped middleware does not run. An attacker can use this to bypass authentication or other middleware-based access controls on the affected routes, and only applications that enable case-insensitive routing are affected. The issue is fixed in @fastify/express 4.0.14, and users should upgrade to 4.0.14 or later. As a workaround, enforce authentication in a Fastify hook such as preHandler that runs after routing, avoid such Unicode characters in mount paths, and match case-insensitively inside Express routers and applications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135280

### CVE-2026-137407 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-26T17:17:06.750
- Description: A security vulnerability has been detected in Max Foundry Media Library Folders Plugin up to 8.4.3 on WordPress. Affected by this issue is the function mlfp_toggle_file_access of the file media-library-plus.php of the component Block Direct Access. Such manipulation of the argument file_id leads to missing authorization. The attack can be executed remotely. Upgrading to version 8.4.4 can resolve this issue. You should upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137407

### CVE-2026-137409 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-26T17:17:06.940
- Description: A flaw has been found in chuckfairy node-webcam up to 0.8.2. This vulnerability affects the function generateSh of the file src/webcams/FSWebcam.js of the component FSWebcam. Executing a manipulation can lead to os command injection. The attack may be performed from remote. The exploit has been published and may be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137409

### CVE-2026-137410 — LOW (CVSS: 2.1)

- Published: 2026-11-26T17:17:07.133
- Description: A vulnerability has been found in liuwy-project zhglxt up to 3fd4ad44458f87bdad0afa997ba29706488fa1ff. This issue affects the function markdownUploadFile of the file zhglxt-web/src/main/java/com/zhglxt/web/controller/common/CommonController.java. The manipulation of the argument editormd-image-file leads to unrestricted upload. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used. This product is using a rolling release to provide continious delivery. Therefore, no version details for affected nor updated releases are available.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137410

### CVE-2026-137411 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-26T17:17:07.320
- Description: A vulnerability was found in projectworlds Online Jewellery Shopping System 1.0. Impacted is the function searchItem of the file application/models/dashbord_model.php of the component Dashbord Search. The manipulation of the argument q results in sql injection. It is possible to launch the attack remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137411

### CVE-2026-137412 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-26T18:17:17.497
- Description: A vulnerability was determined in projectworlds Online Jewellery Shopping System 1.0. The affected element is the function Dashbord_model.searchAdvance of the file /jewllary-shop/application/models/dashbord_model.php of the component Advanced Search. This manipulation of the argument from/to causes sql injection. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137412

### CVE-2026-137414 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-26T18:17:17.687
- Description: A vulnerability was identified in itsourcecode Event Management System 1.0. The impacted element is an unknown function of the file view_event.php. Such manipulation of the argument ID leads to sql injection. The attack can be launched remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137414

### CVE-2026-137415 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-26T18:17:17.873
- Description: A security flaw has been discovered in Tencent RapidJSON up to 1.1.0. This affects the function Writer::WriteString in the library include/rapidjson/writer.h. Performing a manipulation of the argument length results in integer overflow. The attack may be initiated remotely. The patch is named 297637bc0a0f00dc504dbc1a47ebdaa577f8ae19. To fix this issue, it is recommended to deploy a patch.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137415

### CVE-2026-137416 — LOW (CVSS: 0.9)

- Published: 2026-11-26T18:17:18.070
- Description: A weakness has been identified in sgl-project SpecForge 0.2.0. This impacts the function Eagle3DraftModel.load_embedding of the file specforge/modeling/draft/base.py of the component Draft Embedding Loader. Executing a manipulation can lead to path traversal. The attack can only be executed locally. The exploit has been made available to the public and could be used for attacks. This patch is called d8a0d78e071199563ef19d9171052096dec89f71. It is advisable to implement a patch to correct this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137416

### CVE-2026-120353 — Unknown (CVSS: N/A)

- Published: 2026-11-26T19:17:09.037
- Description: The Apache Airflow TaskFlow decorators @task.bash, @task.sql, @task.analytics, @task.kubernetes_cmd and the common.ai decorators (@task.llm, @task.agent, @task.llm_sql, @task.llm_branch, @task.llm_file_analysis, @task.llm_schema_compare) rendered Jinja templates a second time after the task runner had already rendered them, so any value copied into env, op_args, op_kwargs or the returned prompt, command or SQL was evaluated as a template on the worker. An attacker who can only trigger a Dag run (for example a user with trigger permission supplying run conf), or who controls text that a Dag passes into one of these decorators as an argument or prompt (for example a ticket or a downloaded document), could run arbitrary commands on the worker and read connection passwords and Variables, in any deployment that uses an affected decorator in a Dag that passes such input through env, parameters or prompt. Users are recommended to upgrade apache-airflow-providers-standard to 1.22.0, apache-airflow-providers-cncf-kubernetes to 11.0.0, apache-airflow-providers-common-sql to 3.0.0 and apache-airflow-providers-common-ai to 1.2.0 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120353

### CVE-2026-134470 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T19:17:09.163
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Host.it Fastcache by Host.it fastcache-by-host-it allows Stored XSS.This issue affects Fastcache by Host.it: from n/a through 1.7.14.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134470

### CVE-2026-134488 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T19:17:09.310
- Description: Missing Authorization vulnerability in Mamunur Rashid Radius Booking — Booking Calendar for Appointments &amp; Services radius-booking allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Radius Booking — Booking Calendar for Appointments &amp; Services: from n/a through 1.0.22.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134488

### CVE-2026-134712 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T19:17:09.460
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DevItems ShopLentor woolentor-addons allows Stored XSS.This issue affects ShopLentor: from n/a through 3.5.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134712

### CVE-2026-134713 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T19:17:09.603
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in INTINITUM FORM Transliterator serbian-transliteration allows Stored XSS.This issue affects Transliterator: from n/a through 2.5.15.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134713

### CVE-2026-134714 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T19:17:09.740
- Description: Missing Authorization vulnerability in Webful Creations RepairBuddy computer-repair-shop allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects RepairBuddy: from n/a through 4.1237.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134714

### CVE-2026-134955 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T19:17:09.880
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in tychesoftwares Product Input Fields for WooCommerce product-input-fields-for-woocommerce allows Reflected XSS.This issue affects Product Input Fields for WooCommerce: from n/a through 2.0.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134955

### CVE-2026-135037 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T19:17:10.030
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mohammed Kaludi AMP for WP accelerated-mobile-pages allows Stored XSS.This issue affects AMP for WP: from n/a through 1.1.21.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135037

### CVE-2026-135038 — HIGH (CVSS: 7.5)

- Published: 2026-11-26T19:17:10.173
- Description: Missing Authorization vulnerability in weDevs WP ERP erp allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WP ERP: from n/a through 2.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135038

### CVE-2026-135039 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T19:17:10.313
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Liquid Web / StellarWP GiveWP give allows Reflected XSS.This issue affects GiveWP: from n/a through 4.19.2.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135039

### CVE-2026-137418 — LOW (CVSS: 2.1)

- Published: 2026-11-26T19:17:10.460
- Description: A security vulnerability has been detected in Cerebras ModelZoo up to d76e028d6a5f784954b1329b3ae44721ca8da36a. Affected is the function StreamingShardedHFReader of the file src/cerebras/modelzoo/tools/checkpoint_converters/streaming_checkpoints.py of the component Checkpoint Converter. The manipulation of the argument weight_map leads to path traversal. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137418

### CVE-2026-137436 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-26T19:17:10.653
- Description: A vulnerability was found in SourceCodester Basic Hotel Online Reservation System 1.0. The affected element is an unknown function of the file add_reserve.php. Performing a manipulation of the argument room_id results in sql injection. Remote exploitation of the attack is possible. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137436

### CVE-2026-137437 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-26T19:17:10.843
- Description: A vulnerability was determined in SourceCodester Basic Hotel Online Reservation System 1.0. The impacted element is an unknown function of the file add_reserve.php. Executing a manipulation of the argument Date can lead to sql injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137437

### CVE-2026-137440 — LOW (CVSS: 2.1)

- Published: 2026-11-26T19:17:11.023
- Description: A vulnerability was identified in SourceCodester Basic Hotel Online Reservation System 1.0. This affects an unknown function of the file /HOR/admin/add_room.php. The manipulation of the argument photo leads to unrestricted upload. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137440

### CVE-2026-134489 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T20:17:22.527
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Themeum Kirki kirki allows Stored XSS.This issue affects Kirki: from n/a through 6.4.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134489

### CVE-2026-134705 — HIGH (CVSS: 8.8)

- Published: 2026-11-26T20:17:22.670
- Description: Incorrect Privilege Assignment vulnerability in miniOrange miniorange otp verification miniorange-otp-verification allows Privilege Escalation.This issue affects miniorange otp verification: from n/a through 5.6.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134705

### CVE-2026-134720 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T20:17:22.810
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Webful Creations RepairBuddy computer-repair-shop allows Stored XSS.This issue affects RepairBuddy: from n/a through 4.1237.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134720

### CVE-2026-134991 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T20:17:22.953
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in IdeaBox Creations PowerPack Addons for Elementor powerpack-lite-for-elementor allows Stored XSS.This issue affects PowerPack Addons for Elementor: from n/a through 3.2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134991

### CVE-2026-134997 — HIGH (CVSS: 7.1)

- Published: 2026-11-26T20:17:23.097
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in KAP ASIAs LottieFiles – JSON Based Animation Lottie & Bodymovin for Elementor <= 1.10.9 - Authenticated (Contributor+) Stored Cross-Site Scripting include-lottie-animation-for-elementor allows Stored XSS.This issue affects LottieFiles – JSON Based Animation Lottie & Bodymovin for Elementor <= 1.10.9 - Authenticated (Contributor+) Stored Cross-Site Scripting: from n/a through 2.0.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134997
