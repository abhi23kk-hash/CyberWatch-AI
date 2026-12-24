# Critical Vulnerability Watch

Generated: 2026-12-24 11:48 UTC
Records included: 45

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2023-54428 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:08.407
- Description: Graphviz before 16.1.1 contains a use-after-free vulnerability in flat_reorder in lib/dotgen/mincross.c that installs an incomplete rank order when clustered flat edges constrain nodes. Attackers can supply a crafted DOT graph with weighted flat edges inside clusters, causing makeflatedge to read freed memory, crashing dot or corrupting heap memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2023-54428

### CVE-2024-8928 — HIGH (CVSS: 8.7)

- Published: 2026-12-17T15:21:11.203
- Description: Temporary files left behind by aborted requests can fill the disk.

PHP stores uploaded files and buffered request bodies in temporary files before the script starts. The CGI, FPM and LiteSpeed SAPIs skip request shutdown when request startup fails, for example when parsing a multipart request exceeds memory_limit after its file parts have been written, so these files are never removed. An unauthenticated remote attacker can repeat such a request and exhaust disk space or inodes in the upload or system temporary directory. Uploads require file_uploads, which is enabled by default. Temporary files are also left behind when the hard timeout or the hard memory limit terminates the PHP process.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-8928

### CVE-2025-71483 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:12.990
- Description: Graphviz before 14.1.3 contains a heap-based out-of-bounds write vulnerability in agstrcanon_bytes that allows attackers to overrun a buffer by one byte by omitting space for the terminating NUL. Attackers can supply a crafted DOT graph with an empty HTML-like attribute value written back in DOT format to corrupt heap memory and crash the dot process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71483

### CVE-2025-71484 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:13.180
- Description: Graphviz through 16.1.3 contains a heap-based out-of-bounds write vulnerability in the TB_balance function in lib/common/ns.c that lets attackers corrupt heap memory via conflicting rank constraints. Attackers can supply a crafted DOT graph where a rank=min or rank=source subgraph shares a node with a rank=max or rank=sink subgraph, crashing dot or libgvc consumers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71484

### CVE-2025-71488 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:13.827
- Description: Graphviz before 16.1.1 contains a use-after-free vulnerability in the flat_edges function of lib/dotgen/flat.c that allows attackers to access freed heap memory through inconsistent rank creation. Attackers can supply a crafted DOT graph with a labeled flat edge between rank-0 nodes in a rank=same subgraph to crash dot or corrupt heap memory during layout.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71488

### CVE-2025-71490 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:14.223
- Description: Graphviz before 14.1.4 contains a use-after-free vulnerability in dot_position in lib/dotgen/position.c that ignores dot_concentrate failures and continues positioning with inconsistent rank lists. Attackers can supply a crafted DOT graph with concentrate=true and clusters to dereference freed pointers, crashing dot or corrupting heap memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71490

### CVE-2025-71493 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:14.840
- Description: Graphviz through 16.1.3 contains a use-after-free vulnerability in the collapse_sets function in lib/dotgen/rank.c that mishandles ordering of clusters and rank sets sharing a node. Attackers can supply a crafted DOT graph whose cluster precedes a rank=same set containing the same node, causing mincross.c to read a freed rank leader and crash dot or corrupt heap memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71493

### CVE-2025-71496 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:15.430
- Description: Graphviz before 16.1.1 contains a heap buffer overflow vulnerability in deriveClusters in lib/pack/ccomps.c that reuses an ordinary node when a cluster shares its name. Attackers can supply a crafted DOT graph with packmode set and a cluster named like an existing node, causing attachPos to write 8 bytes past a heap allocation during layout.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71496

### CVE-2025-71499 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:16.027
- Description: Graphviz before 16.1.1 contains a heap-based buffer overflow vulnerability in the dot layout engine because make_aux_edge in lib/dotgen/position.c clamps overlong auxiliary edge lengths instead of failing. Attackers can supply a crafted DOT file with huge fontsize or height values to trigger integer overflow and out-of-bounds heap reads and writes, crashing the process with potential code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71499

### CVE-2025-71500 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:16.227
- Description: Graphviz before 16.1.1 contains a heap-based buffer overflow in the ortho edge router, where make_new_monotone_poly writes past fixed four-element vnext and vpos arrays. Attackers can supply a crafted DOT graph with splines=ortho and extremely large node height to corrupt heap memory, crashing the process or potentially executing code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71500

### CVE-2025-71501 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:21:16.430
- Description: Graphviz through 16.1.3 contains a heap-based buffer overflow vulnerability in the ortho edge router that allows attackers to write out of bounds via invalid trapezoids. Attackers can supply a crafted DOT file with splines=ortho and an extreme node height to corrupt heap memory, crashing dot and potentially executing code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71501

### CVE-2026-110683 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-17T15:21:18.517
- Description: The RSVPMaker plugin for WordPress is vulnerable to unauthorized modification of data that can lead to privilege escalation due to a missing capability check in all versions up to, and including, 12.3.7 This makes it possible for unauthenticated attackers to update arbitrary options on the WordPress site. This can be leveraged to update the default role for registration to administrator and enable user registration for attackers to gain administrative user access to a vulnerable site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-110683

### CVE-2026-114738 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T15:21:21.283
- Description: A flaw was found in the tackle2-hub component of the Migration Toolkit for Applications. The bucket content API does not validate that user-supplied paths remain inside the bucket directory. An authenticated user with low privileges can use '..' path segments to write, delete, or read files and directories outside the bucket with the privileges of the hub service, leading to disclosure and tampering of application data, denial of service, and potentially further compromise of the deployment.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-114738

### CVE-2026-114739 — HIGH (CVSS: 8.1)

- Published: 2026-12-17T15:21:21.497
- Description: A flaw was found in the tackle2-hub component of the Migration Toolkit for Applications. When extracting uploaded tar archives into a bucket, the hub does not validate archive entry names. An authenticated user with bucket write access can upload a crafted archive whose entries use '..' path segments to write files outside the bucket with the privileges of the hub service, leading to data tampering and denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-114739

### CVE-2026-115432 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-17T15:21:21.703
- Description: SQL injection in the webpiv database selection feature of Intercede MyID CMS versions 12.0.0 through 12.18.0 allows unauthenticated attackers to read and modify database data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115432

### CVE-2026-115433 — HIGH (CVSS: 8.7)

- Published: 2026-12-17T15:21:21.853
- Description: Uncontrolled resource consumption in the webpiv barcode generation feature of Intercede MyID CMS versions 12.0.0 through 12.18.0 allows unauthenticated attackers to cause service-wide unavailability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115433

### CVE-2026-123126 — HIGH (CVSS: 8.0)

- Published: 2026-12-17T15:22:07.177
- Description: The Export WordPress Pages to Static HTML & PDF — Static Site Export plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.0.8.1 via the `download_asset()` function. This is due to a raw strpos-based same-origin check that is bypassed by userinfo URLs, combined with wp_remote_get resolving to the attacker host and no extension allow-list before writing the fetched response to disk. This makes it possible for authenticated attackers, with subscriber-level access and above, to upload arbitrary files and execute code on the server. This requires an Administrator to trigger an export of a post containing the attacker's planted comment
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123126

### CVE-2026-124075 — HIGH (CVSS: 7.2)

- Published: 2026-12-17T15:22:07.817
- Description: The Country and State Selection Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<id>.1 and input_<id>.2' parameter in all versions up to, and including, 1.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124075

### CVE-2026-125299 — HIGH (CVSS: 7.5)

- Published: 2026-12-17T15:22:18.000
- Description: The Houzez theme for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.4.4 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The payload is stored via the wp_ajax_houzez_save_search AJAX action, accessible to any Subscriber-level user, and deserialization is triggered unauthenticated on the next wp-cron tick when the houzez_check_new_listing_action_hook scheduled event fires.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125299

### CVE-2026-126666 — HIGH (CVSS: 8.6)

- Published: 2026-12-17T15:22:21.497
- Description: Insecure direct object reference (IDOR) in the space booking module ('/Modulos/VentaServicios/Alquileres/ReservaEspacios') of i2A CronosWeb 25.00.00.15. The application does not verify that the authenticated user is authorized to access the requested resource. An authenticated attacker could manipulate the resource identifier to access other users' bookings.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126666

### CVE-2026-126667 — HIGH (CVSS: 8.6)

- Published: 2026-12-17T15:22:21.640
- Description: Insecure direct object reference (IDOR) in the access logs module ('/Modulos/ControlAccesos/LoggedAccesses') of i2A CronosWeb versions from 25.00.00.15 and prior to 26.00. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' access logs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126667

### CVE-2026-126668 — HIGH (CVSS: 8.6)

- Published: 2026-12-17T15:22:21.803
- Description: Insecure direct object reference (IDOR) in the rentals module ('/Modulos/Alquileres/Alquileres') of i2A CronosWeb 25.00.00.15. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' rentals.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126668

### CVE-2026-126669 — HIGH (CVSS: 8.6)

- Published: 2026-12-17T15:22:21.960
- Description: Insecure direct object reference (IDOR) in the passes module ('/Modulos/EntradasBonosAbonos/Bonos') of i2A CronosWeb 25.00.00.15. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' passes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126669

### CVE-2026-126670 — HIGH (CVSS: 8.6)

- Published: 2026-12-17T15:22:22.117
- Description: Insecure direct object reference (IDOR) in the access cards module ('/Modulos/ControlAccesos/Carnets') of i2A CronosWeb 25.00.00.15. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' access cards, including their QR codes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-126670

### CVE-2026-127014 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T15:22:22.250
- Description: A flaw was found in GStreamer. By convincing a user to open, play, or generate a thumbnail for a specially crafted MOV or MP4 media file, a remote attacker can trigger a type confusion vulnerability in the media demuxer due to conflicting encryption metadata. This issue leads to memory corruption, resulting in an application crash and Denial of Service (DoS), and may potentially allow arbitrary code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127014

### CVE-2026-128988 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-17T15:22:23.507
- Description: Shell escaping bypass with legacy charsets can lead to command injection.

escapeshellcmd(), escapeshellarg() and the escaping of the fifth argument of mail() copy the bytes of a multibyte character, as determined by the LC_CTYPE locale, without checking them for shell metacharacters, and assume that the shell uses the same charset. With a charset whose trail bytes include ASCII, such as GBK, GB18030, Big5 or Shift_JIS, selected with setlocale(), inherited by a locale-aware /bin/sh such as bash, or used as a double-byte Windows ANSI code page, a metacharacter or the closing quote can remain unescaped. An attacker who controls data escaped this way for a shell command can execute arbitrary commands with the privileges of the PHP process.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128988

### CVE-2026-129750 — HIGH (CVSS: 8.7)

- Published: 2026-12-17T15:22:23.910
- Description: Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document that nests selections of one field name to a large depth.

set_children/3 in Absinthe.Phase.Schema walks the children of each node with a function whose first clause matches the pinned parent, so it compares every child with its parent. A child that has the same name as its parent differs from it only in keys that the runtime compares after selections, so each comparison descends to the bottom of the document. A document of the form { x { x { x ... } } } costs time quadratic in its depth. The field does not need to exist in the schema, and the phase runs before validation.

This issue affects absinthe: from 1.2.0 before 1.14.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129750

### CVE-2026-131860 — HIGH (CVSS: 7.2)

- Published: 2026-12-17T15:22:37.670
- Description: The PeproDev Ultimate Invoice plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_email' parameter in all versions up to, and including, 3.2.50 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Because WooCommerce's sanitize_email() and is_email() permit characters valid in an email local part — including single quotes, backticks, and braces — a crafted payload survives validation and is persisted verbatim to the order record via unauthenticated guest checkout, which is enabled by default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131860

### CVE-2026-132205 — HIGH (CVSS: 7.2)

- Published: 2026-12-17T15:22:38.157
- Description: The YITH WooCommerce Subscription plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name / billing_address.last_name' parameter in all versions up to, and including, 4.24.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The storage path is fully unauthenticated: a single anonymous POST to the public WooCommerce Store API checkout endpoint is sufficient to plant the payload, as the plugin creates the subscription post during the same guest checkout request before any payment is processed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132205

### CVE-2026-135013 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T15:23:08.980
- Description: Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Eyal Fitoussi GEO my WordPress geo-my-wp allows PHP Local File Inclusion.This issue affects GEO my WordPress: from n/a before 4.5.5.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135013

### CVE-2026-136456 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-17T15:23:11.317
- Description: Apache Pinot versions 1.0.0 through 1.6.0 have an authentication bypass affecting broker administration when ZooKeeper-backed Basic Auth is enabled on the broker. In Pinot 1.6.0, a caller who can reach the broker administration API without passing an independent authentication check can read protected operational metadata, such as instance tags, and change the broker’s runtime logging level without Pinot credentials. Operators can mitigate the issue by restricting broker administration to authenticated management traffic. Apache Pinot 1.6.1, released on December 16, 2026, is the first release containing the fix. Users of ZooKeeper-backed Basic Auth on the broker should upgrade to Apache Pinot 1.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-136456

### CVE-2026-138348 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T15:23:13.947
- Description: Apache Pinot 1.3.0 through 1.6.0 accepts unregistered plan-node types during time-series worker plan deserialization and allows Groovy script functions in time-series leaf expressions. A caller who can submit plans to a worker configured to execute those expressions could run code with the privileges of the Pinot server process. Code execution was reported on version 1.6.0.
Restrict inbound access to each server’s query-worker port to trusted Pinot workloads. Where both multi-stage SQL and time-series execution can be disabled, set pinot.multistage.engine.enabled=false on every server and restart the servers. Disabling time-series queries on the broker alone leaves the worker decoder reachable.
Apache Pinot 1.6.1, released on December 16, 2026, is the first release containing the fix. Users running Apache Pinot 1.3.0 through 1.6.0 should upgrade to 1.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138348

### CVE-2026-138349 — HIGH (CVSS: 7.2)

- Published: 2026-12-17T15:23:14.087
- Description: In Apache Pinot 0.12.0 through 1.6.0, controllers configured with ZooKeeper-backed Basic Auth did not consistently require administrator authorization for changes to user accounts. An authenticated non-administrator with access to the relevant controller operations could create an administrator account and gain controller administrator privileges.



Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1. Until the upgrade is complete, restrict controller user and cluster management operations to dedicated administrators and review privileged account changes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138349

### CVE-2026-138350 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T15:23:14.223
- Description: Apache Pinot 0.10.0 through 1.6.0 inclusive does not enforce the ingestion Groovy setting on transforms defined in schema fields. A user with permission to create or update a table’s schema can cause arbitrary code to run with the permissions of the process that ingests records using that schema. In 0.10.0, the issue affects deployments that explicitly disabled ingestion Groovy. From 0.11.0 onward, ingestion Groovy is disabled by default.



Workaround: Restrict access to controller schema validation, schema creation and updates, and table configuration changes to trusted administrators. Review stored schema transforms before using them in ingestion jobs.



Apache Pinot 1.6.1 is the first fixed release. Upgrade all controllers, servers, and minions to 1.6.1. If your deployment intentionally enables ingestion Groovy, set controller.disable.ingestion.groovy=false in cluster configuration before starting the rolling upgrade.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138350

### CVE-2026-138351 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-17T15:23:14.367
- Description: Apache Pinot 0.11.0 through 1.6.0 uses a fixed bootstrap password when a controller configured for ZooKeeper Basic Auth initializes an empty user store and the operator omits access.control.init.password. The controller creates administrator records for the controller, broker, and server with the same credential. A person with network access to a service that authenticates against an unchanged record can gain its administrative privileges without a previously issued account. ZooKeeper Basic Auth is opt-in. Broker and server exposure depends on their respective authentication configurations.

For a new deployment using this factory, set a unique, deployment-specific bootstrap password before initializing the user store. For an existing deployment, check all three component records and rotate any default credentials. Editing the bootstrap configuration or restarting the controller does not rotate existing accounts. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1. This version requires a nonblank bootstrap password before creating the first user records. Upgrading does not rotate existing administrator passwords.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138351

### CVE-2026-138352 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-17T15:23:14.507
- Description: In Apache Pinot versions 1.2.0 through 1.6.0 inclusive, the Protobuf codegen decoder allowed a realtime table configuration to select a Java JAR from a location writable by an untrusted party. A caller able to configure such a table and supply the JAR could execute arbitrary code with the operating-system privileges of the Pinot Server when it initialized the decoder. In deployments where the Controller management API was reachable and permitted anonymous table and segment writes, a remote caller could exercise those privileges without credentials.

The reporter demonstrated the issue on 1.6.0. The affected range is based on release source. On December 1, 2026, the reporter verified that the fix merged into master (commit c3cf244) prevented code execution in the reported deployment. Apache Pinot 1.6.1, released December 16, 2026, is the first Apache Pinot release containing this fix.

On affected releases, restrict Controller access to trusted operator and service networks, enforce Controller authentication, and limit table configuration and segment writes to trusted identities. Review realtime tables using ProtoBufCodeGenMessageDecoder. Where compatible, use ProtoBufMessageDecoder with an operator-controlled descriptor.

Upgrade to Apache Pinot 1.6.1. If you use the Protobuf codegen decoder, configure the Server JVM property pinot.protobuf.codegen.decoder.allowed.jar.locations on each consuming Server before rolling out the upgrade. Allow only directories or storage prefixes writable by trusted administrators. Exclude segment storage and tenant-writable locations. The property has no effect on 1.6.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138352

### CVE-2026-140173 — HIGH (CVSS: 8.1)

- Published: 2026-12-17T15:23:17.200
- Description: Apache Pinot 0.11.0 through 1.6.0 insufficiently validates copy sources for segment metadata uploads. A caller who can upload segments can cause the controller to copy full contents of files it can read into deep storage using the controller’s credentials. Retrieving the copy requires access to the destination segment or its stored object. Controller access is permissive by default. Operators can reduce exposure by restricting segment upload and download privileges and limiting the controller’s access to files and storage. Apache Pinot 1.6.1, released on December 16, 2026, is the first fixed release. It includes the primary fix in #20428 (3b35a6be50) and its companion #20427 (90b7488ffb). Users should upgrade to Apache Pinot 1.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140173

### CVE-2026-140174 — HIGH (CVSS: 8.1)

- Published: 2026-12-17T15:23:17.333
- Description: The Apache Pinot controller omits the table-scoped DeleteSegment authorization check for time-window segment deletion. In deployments with a custom action-aware authorization provider, an authenticated caller who has coarse DELETE access on the table and passes the provider’s fallback check can delete matching segments despite a policy that denies both DeleteTable and DeleteSegment. The deletion can make the affected data unavailable or cause permanent data loss, depending on retention and recovery options. Built-in Basic Auth and ZooKeeper-backed Basic Auth use table scope and coarse CRUD permissions for these operations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140174

### CVE-2026-140182 — HIGH (CVSS: 7.5)

- Published: 2026-12-17T15:23:17.617
- Description: Apache Pinot 1.3.0 through 1.6.0 does not consistently confine broker filesystem response-store deletions to the configured response-store directory. The confirmed storage-layer defect can damage data accessible to the broker process or disrupt availability. Remote reachability through the broker HTTP API has not been established. Restrict response-store deletion to trusted identities and limit broker filesystem permissions. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140182

### CVE-2026-140183 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-17T15:23:17.747
- Description: Apache Pinot 0.5.0 through 1.6.0 can spend excessive controller worker time processing deeply nested archive paths during segment uploads. This can delay other controller work. Limit segment uploads to trusted ingestion principals and bound concurrent uploads. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140183

### CVE-2026-140191 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T15:23:18.007
- Description: Apache Pinot's controller did not adequately restrict the storage locations supplied with segment metadata uploads. An uploader may learn the existence or size of files outside the authorized storage location. Where access control is configured, the caller needs upload permission for the applicable endpoint. The default controller access-control implementation allows uploads.

Single-segment metadata uploads are affected from 0.11.0, batch metadata uploads from 1.3.0, and realtime reingestion from 1.4.0. Apache Pinot 1.6.0 is affected. Upgrade affected controllers to Apache Pinot 1.6.1, the first release containing the fix. Until all controllers are upgraded, restrict segment-upload access to trusted users and limit the controller's filesystem access to required storage.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140191

### CVE-2026-140444 — HIGH (CVSS: 8.7)

- Published: 2026-12-17T15:23:18.380
- Description: Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL request with a deeply nested input value.

Absinthe.Phase.Document.Validation.Result collects validation errors with Blueprint.prewalk/3, and for every node that has a raw field it also walks raw. The raw field of an input value holds the complete subtree below that value, so each nesting level walks everything beneath it again. The cost is quadratic in the depth for nested lists and cubic when a list type receives a single value. A document of 2.8 KB is sufficient. The same nesting in a variable value has the same cost, and the token_limit option does not count variable values.

This issue affects absinthe: from 1.4.13 before 1.14.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140444

### CVE-2026-141134 — HIGH (CVSS: 8.7)

- Published: 2026-12-17T15:23:18.777
- Description: Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document with many directives on one node.

Absinthe.Phase.Document.Validation.RepeatableDirectives checks each non-repeatable directive on a node by filtering the complete directive list of that node, so N directives cost N² comparisons. The built-in @skip and @include directives are sufficient, and the field that carries them does not need to exist in the schema. The phase runs before complexity analysis, so max_complexity does not limit it, and the token_limit option is :infinity by default.

This issue affects absinthe: from 1.6.0-rc.0 before 1.14.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141134

### CVE-2026-141223 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:23:19.037
- Description: Improper limitation of a pathname to a restricted directory in the file name conversion code (unicode.cpp) of RARLAB UnRAR and RAR for Unix before 7.30 allows an attacker to create a file at a chosen path outside the extraction directory, or to copy a file the extracting user can read from outside that directory into the extracted files, when a user extracts a crafted RAR5 archive whose file names bypass the path safety checks. Extraction with default options is enough to create new files; overwriting an existing file still requires the user's consent or an option such as -o+ or -y. Depending on where the file is written, this can lead to code execution as the extracting user. Builds for Windows and macOS do not use the affected conversion. The issue was confirmed in UnRAR releases from 5.60 beta 1 through 7.30 beta 2 and is fixed in 7.30.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141223

### CVE-2026-141224 — HIGH (CVSS: 8.5)

- Published: 2026-12-17T15:23:19.273
- Description: An out-of-bounds write in the RAR 2.9/3.x decompression code (unpack30.cpp) of RARLAB UnRAR and RAR before 7.30 allows an attacker to write past the end of a heap buffer when a user tests or extracts a crafted multi-volume RAR archive set, using the unrar command line or an application that uses the UnRAR library (libunrar). Default options are enough. The written bytes come from data the attacker controls. A crash was demonstrated; code execution was not demonstrated. The issue was confirmed in UnRAR 7.23 and 7.30 beta 2 on Linux and is fixed in 7.30.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141224
