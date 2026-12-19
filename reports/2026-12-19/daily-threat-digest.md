# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-19 18:39 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-130877 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-12T19:19:44.563
- Description: A flaw was found in external-secrets-operator. This issue allows privilege escalation when an authenticated user with permissions to manage secret resources configures provider settings that force the controller to send its internal service account token to an attacker-controlled destination. An attacker can use this intercepted credential to access sensitive cluster data and obtain full cluster administrator privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130877

### CVE-2026-134902 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-12T19:19:44.917
- Description: Inefficient algorithmic complexity vulnerability in elixir-mint mint allows a malicious HTTP/1 server to consume CPU on the client host and cause a denial of service.

Mint.HTTP1 keeps an incomplete response line in the connection buffer and parses it again from the start each time more bytes arrive. A server that sends a status line, header or trailer line, or chunk extension a few bytes per read makes each read cost time proportional to the bytes received so far, so a line up to the default max_header_list_size of 262,144 bytes costs quadratic CPU time. Sent one byte per read, a 262,100-byte line costs the client about 120 s of CPU for a status line, 128 s for a chunk extension and 9 s for a header line. A header folded over many lines (obs-fold) is decoded again for every continuation line, even when each read carries a complete one: 65,000 continuation lines of " a\r\n" cost 151 s.

This issue affects mint: from 0.1.0 before 1.12.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134902

### CVE-2026-140329 — HIGH (CVSS: 8.2)

- Published: 2026-12-12T19:19:45.357
- Description: Allocation of resources without limits vulnerability in elixir-mint mint allows a malicious HTTP/2 server to exhaust memory on the client host and cause a denial of service.

Mint.HTTP2 bounds a pending header block by counting the bytes of its HEADERS and CONTINUATION fragments against max_header_list_size. Each fragment is a sub-binary of the socket read it arrived in, and a sub-binary longer than 64 bytes keeps that whole read alive. A server that sends HEADERS without END_HEADERS, then repeats one 65-byte CONTINUATION followed by empty CONTINUATIONs, makes the client hold one socket read per 65 counted bytes. With default options, a client capped at 1 GiB was killed by the out-of-memory handler in 6 of 6 runs while the counter stood at a few percent of the limit.

This issue affects mint: from 0.1.0 before 1.12.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-140329

### CVE-2026-142018 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-12T19:19:45.610
- Description: Inefficient algorithmic complexity vulnerability in elixir-mint mint allows a malicious HTTP/2 server to consume CPU on the client host and cause a denial of service.

Mint.HTTP2 accepts a content-length header with as many digits as fit in the header list limit, about 262,000 at the default. When the stream ends with a body that doesn't match, Mint builds the error message with the content-length value interpolated, and converting an integer of that size to a string costs quadratic time. With server push enabled, which is the default, a server can repeat this on pushed streams without further requests.

This issue affects mint: from 1.11.0 before 1.12.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142018

### CVE-2026-143856 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-12T19:19:45.787
- Description: Missing timeout vulnerability in elixir-mint mint allows a malicious HTTP/2 server to block the calling process indefinitely, including past the timeout given to Mint.HTTP.recv/3.

Mint.HTTP2 acknowledges every PING frame with a blocking send from inside stream/2 and recv/3. The transport sets no send timeout, so when the server stops reading and the socket's send buffer is full, the send never returns. A server that floods PING frames and never reads makes the next acknowledgement block forever, and neither the caller's own receive timeout nor the timeout passed to recv/3 can fire.

This issue affects mint: from 0.1.0 before 1.12.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143856

### CVE-2026-144881 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-12T19:19:45.973
- Description: Inefficient algorithmic complexity vulnerability in elixir-mint mint allows a malicious HTTP/1 server to consume CPU on the client host and cause a denial of service.

Mint.HTTP1 appends the tokens of every connection header line, and the value of every transfer-encoding line, to the list built from the earlier lines with ++, which copies the whole list each time. A response with many such lines costs time quadratic in their number. The 256 KiB max_header_list_size bounds one header section, but every 1xx informational response resets both the size count and the lists, so a server can repeat the work indefinitely on a single request.

This issue affects mint: from 0.1.0 before 1.12.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144881

### CVE-2026-144982 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-12T19:19:46.163
- Description: Improper certificate validation vulnerability in elixir-mint mint allows a network attacker to impersonate any host to a client whose trust store contains an end-entity certificate, and read and modify its traffic.

Mint installs a default partial_chain handler that returns as the trusted anchor any certificate in the server's chain whose public key matches a certificate in the trust store. When that certificate is the server's own end-entity certificate, OTP validates an empty path from it and doesn't check the hostname. A client that trusts an end-entity certificate, for example to pin one server, therefore accepts that server for every hostname, as long as the server sends its issuer's certificate after it. The holder of that certificate's key can also sign a new certificate for any hostname with it and send the new certificate followed by the trusted one, which the handler then returns as the anchor.

This issue affects mint: from 0.1.0 before 1.12.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144982

### CVE-2026-150427 — LOW (CVSS: 2.1)

- Published: 2026-12-12T19:19:46.383
- Description: A flaw has been found in everestthemes Everest Backup Plugin up to 2.3.16 on WordPress. Impacted is the function create_item_permissions_check of the file inc/core/controllers/v1/class-schedule-backup-controller.php of the component REST API Schedule Backup Endpoint. This manipulation causes missing authorization. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150427

### CVE-2026-150428 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-12T19:19:46.650
- Description: A vulnerability has been found in ADSLR HV MB4P up to 20261112. The affected element is an unknown function of the file /var/html/webserver of the component Firmware Upload Handler. Such manipulation leads to os command injection. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150428

### CVE-2026-150432 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-12T19:19:46.910
- Description: A vulnerability was determined in OutSystems Ultimate PDF and UltimatePDF_ExternalLogic up to 14.0.1/15.0.1. This affects the function IsValidHttpsUri of the file src/UltimatePDF_ExternalLogic/Utils/UrlUtils.cs of the component PrintPDF_ToRest/PrintPDF_ToS3/ScreenshotPNG. Executing a manipulation of the argument url can lead to server-side request forgery. The attack can be executed remotely. Upgrading to version 16.0.0 mitigates this issue. Upgrading the affected component is recommended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150432

### CVE-2026-150434 — LOW (CVSS: 1.9)

- Published: 2026-12-12T19:19:47.163
- Description: A vulnerability was found in modified eCommerce Shopsoftware up to 3.3.0. This issue affects some unknown processing of the file admin/tax_classes.php of the component Tax Classes. The manipulation of the argument tax_class_title/tax_class_description results in cross site scripting. The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150434

### CVE-2026-150435 — LOW (CVSS: 2.1)

- Published: 2026-12-12T19:19:47.417
- Description: A vulnerability was determined in modified eCommerce Shopsoftware up to 3.3.0. Impacted is an unknown function of the file admin/modules.php of the component Admin Module Management. This manipulation of the argument Error causes cross site scripting. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150435

### CVE-2026-150436 — LOW (CVSS: 1.9)

- Published: 2026-12-12T19:19:47.673
- Description: A security flaw has been discovered in modified eCommerce Shopsoftware up to 3.3.0. The impacted element is an unknown function of the file admin/zones.php of the component Administration Zones Handler. Performing a manipulation of the argument zone_name/zone_code results in cross site scripting. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150436

### CVE-2026-150703 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-12T19:19:47.927
- Description: The Postiz support bot serves the Postiz community server on Discord. Its administrator commands, its web configuration panel and its billing commands decided who may use them only by asking whether the person held the Administrator permission in the server where the command was run. The bot did not check which server that was, registered its commands in every server it joined, kept one set of settings for all of them, and did not leave servers other than the Postiz one.

Anyone who held the Administrator permission in another server the bot had joined could therefore use every administrator function: change the bot's integrations and settings, add themselves to the billing dashboard's allowed users, and use the billing commands that refund payments and cancel or change subscriptions of Postiz customers.

Discord applications can be added to any server by anyone unless the application's owner turns off public installation, which is the default for a new application.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150703

### CVE-2026-150704 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-12T19:19:48.110
- Description: Gin through 1.12.0 contains an improper input validation vulnerability that allows unauthenticated remote attackers to bypass struct-tag validation because bsonBinding.BindBody in binding/bson.go skips validate(obj). Attackers can send request bodies with Content-Type application/bson to handlers using ShouldBind or Bind so the application accepts values violating binding tags like required or max.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150704

### CVE-2026-150705 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T19:19:48.287
- Description: goshs 2.1.1 through 2.1.9 contains an authorization bypass vulnerability in the bulkDownload handler that fails open when the .goshs ACL file cannot be read. Unauthenticated attackers can request ?bulk ZIP downloads to retrieve files and subtrees protected by unreadable or malformed .goshs auth or block list rules.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150705

### CVE-2026-150706 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-12T19:19:48.480
- Description: Goshs 2.0.0-beta.1 through 2.1.9 contains a missing authorization vulnerability in the ?goshs-info endpoint that ignores the webroot .goshs authentication rule. Unauthenticated attackers can request /?goshs-info to obtain server information JSON disclosing webroot path, TLS key paths, process user, tunnel URL, and listening ports.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150706

### CVE-2026-150707 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-12T19:19:48.670
- Description: goshs 2.0.0-beta.2 through 2.1.9 contains an incorrect authorization vulnerability in the SMTP catch-all server that never applies the -smtp-domain recipient restriction. Unauthenticated remote attackers can connect to the SMTP listener to have mail for any recipient domain accepted, captured, and forwarded to the web UI and webhook.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150707

### CVE-2026-150711 — HIGH (CVSS: 8.6)

- Published: 2026-12-12T19:19:48.863
- Description: D-Link DIR-865L rev A1 firmware 1.08B01 through 1.20B01 beta01 contains an OS command injection vulnerability that allows authenticated administrators to execute commands by supplying a crafted service name. Attackers can inject shell metacharacters into the service name processed by webinc/wand.php during configuration activation, which is written into a generated shell script executed as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150711

### CVE-2026-150712 — HIGH (CVSS: 8.5)

- Published: 2026-12-12T19:19:49.060
- Description: GNU a2ps through 4.15.8 contains an OS command injection vulnerability that allows attackers to execute commands by crafting input file names passed to delegations. The $f and $N meta-sequences expand unescaped into popen() commands in subcontract(), so names containing single quotes, $(), or backticks run commands as the user invoking a2ps.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150712

### CVE-2026-150729 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-12T19:19:49.233
- Description: The Postiz support bot imports feedback sent from the Postiz web app through Sentry into the support desk. Feedback reaches Sentry with a public key that every visitor's browser holds, so the sender, the email address and the account details in it are not verified. The bot nevertheless attached each feedback to the support contact with that email address, created the conversation as written by that customer, and recorded the account details from the feedback on the customer's contact.

Anyone could therefore open a conversation that support saw as coming from a real customer, for example asking to cancel a subscription or change account details, and overwrite the account details shown on that customer's contact. Replies went to the real customer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150729

### CVE-2026-150730 — HIGH (CVSS: 8.7)

- Published: 2026-12-12T19:19:49.357
- Description: The Postiz support bot includes a billing dashboard for staff, with an administrator role and an operator role that may only read and queue actions for an administrator. The dashboard checked the role for actions sent through its billing action queue, but the actions of its individual sections went to Stripe directly without checking the role.

A signed-in operator could therefore run administrator-only actions: create a Stripe webhook endpoint at an address of their choice and receive its signing secret, so that every later billing event, including customer names, email addresses and card details shown in events, was sent there; create coupons and promotion codes; start, cancel or reverse payouts; grant credit; link or delete customers; and act on disputes.

Only people on the dashboard's allowed users list could sign in.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150730

### CVE-2026-150731 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-12T19:19:49.473
- Description: The Postiz support bot links a Discord account to a Postiz account so that support tickets and billing requests know who the customer is. A member starts the link in Discord and approves it in the browser. The bot tied the link to the Discord member who started it, not to the person finishing it in the browser, and did not show that person which Discord account would be linked.

A member could therefore send their link to a Postiz customer. If the customer, signed in to Postiz, approved it, the customer's Postiz account and billing record were linked to the member's Discord account. The member could then open support tickets that appeared to come from the customer, see the customer's latest charge, and use the self-service billing requests on the customer's subscription.

Refunds still went to the customer's own card. The customer had to open the link and approve access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150731

### CVE-2026-150732 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-12T19:19:49.587
- Description: When the Postiz support bot refused a self-service refund, it posted a notice in the ticket asking staff to approve or deny the refund with a command. To find the refund to approve, the bot also accepted any of its own messages that started like that notice. A customer's question is posted by the bot itself when a ticket opens, so a customer could write a question that read like the notice and named any charge.

When a staff member then approved it, the bot refunded the named charge in full, without the self-service limits on amount, charge age, plan length or earlier refunds, and without showing the real amount first. A charge of another customer could be named too: it was refunded to that customer's card, and the requesting customer's own subscription was cancelled.

A staff member had to approve the request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150732

### CVE-2026-150437 — LOW (CVSS: 2.0)

- Published: 2026-12-13T02:18:01.480
- Description: A weakness has been identified in modified eCommerce Shopsoftware up to 3.3.0. This affects an unknown function of the file admin/includes/graphs/banner_daily.php of the component Banner Statistics. Executing a manipulation of the argument Year can lead to sql injection. The attack can be launched remotely. The exploit has been made available to the public and could be used for attacks. This patch is called 08aa9d6c43b4bff8d0b3b63f62c0c430d8afaf58. It is advisable to implement a patch to correct this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150437

### CVE-2026-150438 — LOW (CVSS: 1.9)

- Published: 2026-12-13T02:18:01.757
- Description: A security vulnerability has been detected in modified eCommerce Shopsoftware up to 3.3.0. This impacts an unknown function of the file admin/parcel_carriers.php of the component Parcel Carrier Management. The manipulation of the argument carrier_name/carrier_tracking_link leads to cross site scripting. The attack may be initiated remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150438

### CVE-2026-150439 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T02:18:02.017
- Description: A vulnerability was detected in OutSystems Ultimate PDF up to 15.0.1. Affected is an unknown function of the file /UltimatePDF_Management/Home of the component UltimatePDF_Management. The manipulation results in missing authorization. The attack may be launched remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150439

### CVE-2026-150440 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T02:18:02.277
- Description: A flaw has been found in PromtEngineer localGPT-Vision up to f9fa76c55a8b512a2dd3e23e00bb864994acecbe. Affected by this vulnerability is the function chat of the file app.py. This manipulation of the argument session_id causes missing authentication. Remote exploitation of the attack is possible. The exploit has been published and may be used. This product follows a rolling release approach for continuous delivery, so version details for affected or updated releases are not provided. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150440

### CVE-2026-150454 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-13T02:18:02.543
- Description: A vulnerability has been found in NASA Core Flight System up to 7.0.2-rc2-oss. Affected by this issue is the function TO_LAB_ProcessGroundCommand of the file apps/to_lab/fsw/src/to_lab_dispatch.c. Such manipulation leads to improper input validation. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150454

### CVE-2026-150455 — LOW (CVSS: 2.0)

- Published: 2026-12-13T02:18:02.790
- Description: A vulnerability was found in FusionPBX up to 5.5.7/5.6.5. This affects an unknown part of the file core/contacts/contact_view.php of the component Contacts Module. Performing a manipulation results in cross site scripting. The attack is possible to be carried out remotely. The exploit has been made public and could be used. The patch is named 215a38f5cfbc5f42d80ea8181a201764d55191b7/76a996a6e9b5adef88c9b28bdda1316fbb20c1ad/45df9bc2a58cb214438ef7b5599dd3694e5b5b2a. It is suggested to install a patch to address this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150455

### CVE-2026-150456 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-13T02:18:03.100
- Description: A vulnerability was determined in Microweber up to 2.0.20. This vulnerability affects unknown code. Executing a manipulation can lead to missing authentication. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. Upgrading to version 2.0.21 is able to resolve this issue. This patch is called e639d26e61b989b100f8b6f6bb78c0cecca79b99. Upgrading the affected component is advised.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150456

### CVE-2026-150457 — HIGH (CVSS: 8.5)

- Published: 2026-12-13T02:18:03.357
- Description: A vulnerability was identified in BlackVue DR590X-2CH 1.010. This issue affects some unknown processing of the file /mnt/nand/System/main_app. The manipulation of the argument sta_ssid leads to os command injection. An attack has to be approached locally. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150457

### CVE-2026-150458 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-13T02:18:03.613
- Description: A security flaw has been discovered in BlackVue K970X Plus 1.003. Impacted is the function main of the file /res/System/www/blackvue_gps.cgi. The manipulation of the argument del results in stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150458

### CVE-2026-150462 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T02:18:03.863
- Description: A vulnerability was detected in code-projects Inventory Management System 1.0. This affects an unknown function of the file /php_action/fetchSelectedUser.php. Performing a manipulation of the argument userid results in sql injection. The attack may be initiated remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150462

### CVE-2026-150463 — LOW (CVSS: 2.9)

- Published: 2026-12-13T02:18:04.140
- Description: A flaw has been found in BeikeShop up to 2.0.0.30. This impacts the function add/updateQuantity of the file beike/Shop/Services/CartService.php of the component Checkout Stock Validation. Executing a manipulation of the argument quantity can lead to race condition. The attack may be launched remotely. A high complexity level is associated with this attack. The exploitability is said to be difficult. The exploit has been published and may be used. Upgrading to version 2.0.0.31 will fix this issue. This patch is called 51bceb24cd66b3eadc92877da29f34a826642062. It is recommended to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150463
