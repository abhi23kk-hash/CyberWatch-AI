# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-25 19:59 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-144838 — HIGH (CVSS: 8.3)

- Published: 2026-12-18T20:19:13.010
- Description: In SUSE Rancher Fleet, in versions 0.13 before 0.13.19, 0.14 before 0.14.14, 0.15 before 0.15.10, 0.16 before 0.16.5 and 0.17 before 0.17.1 a local cluster could adjust its own namespace to point to other clusters, effectively allowing the attacker controlling one cluster to take control of all clusters.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144838

### CVE-2026-155221 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-18T20:19:14.430
- Description: Inclusion of functionality from an untrusted source exists in model loading in Amazon Deep Java Library before 0.37.0. This might allow an actor who controls a model package to run arbitrary code in the process that loads the model via Java source files bundled in the package.



To remediate this issue, users should upgrade Amazon Deep Java Library to version 0.37.0 or later, where compilation of bundled Java sources is disabled by default and must be explicitly enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155221

### CVE-2026-155222 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-18T20:19:14.603
- Description: Server-side request forgery exists in remote URL loading in Amazon Deep Java Library before 0.37.0. This might allow an actor who controls an artifact URL to send requests to non-public network destinations via a URL that points to one directly or through an HTTP redirect. These destinations include the cloud instance metadata service. The actor might also be able to learn each destination's reachability, error text, and a digest of the response.



To remediate this issue, users should upgrade to version 0.37.0 or later, which refuses non-public destinations for HTTP and HTTPS URLs. In 0.37.0 and later, host names are still resolved before the destination check, and file:// URLs passed to the model-loading API are still accepted because that API's caller is trusted, so applications should not pass untrusted URLs to it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155222

### CVE-2026-155337 — MEDIUM (CVSS: 5.7)

- Published: 2026-12-18T20:19:14.787
- Description: Vim is an open source, command line text editor. Prior to 9.2.1544, the netrw plugin interpolates directory paths into the commands of its Bookmarks, History and Targets menus in GUI Vim without neutralizing key notation, tabs or newlines, allowing a crafted directory path to execute arbitrary Ex and operating-system commands when the menus are rebuilt or an entry is selected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155337

### CVE-2026-155788 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T20:19:14.930
- Description: apexcharts.js 6.6.0 before 8.10.1 contains a stored cross-site scripting vulnerability in the default unit chart tooltip handler in src/modules/tooltip/Tooltip.js. Attackers who supply unit chart data with malicious name, label, x, value, y, or fillColor fields can execute JavaScript in browsers of users hovering over units.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155788

### CVE-2026-155789 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T20:19:15.137
- Description: apexcharts.js before 8.10.1 contains a stored cross-site scripting vulnerability in src/modules/tooltip/Labels.js that writes goals[].value into bar and XY chart tooltips via innerHTML without escaping. Attackers who can supply goal values in rendered chart data can execute arbitrary JavaScript in the browser of any user hovering over the bar.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155789

### CVE-2026-155790 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T20:19:15.337
- Description: apexcharts.js before 8.10.1 contains a stored cross-site scripting vulnerability in src/modules/tooltip/Labels.js that writes unescaped z values into the tooltip Size row via innerHTML. Attackers who supply non-numeric z values in chart data, such as bubble charts, can execute JavaScript in browsers of users hovering over the point.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155790

### CVE-2026-155791 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T20:19:15.523
- Description: apexcharts.js before 8.10.1 contains a cross-site scripting vulnerability in _getBoxTooltip of src/modules/settings/Defaults.js, which concatenates unescaped OHLC values into tooltip HTML. Attackers who can supply open, high, median, low or close string values in chart data can execute JavaScript in browsers of users hovering over the candle or box.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155791

### CVE-2026-155792 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T20:19:15.720
- Description: apexcharts.js 7.1.0 before 8.10.1 contains a stored cross-site scripting vulnerability in the endpointRow helper of the default dumbbell chart tooltip. Attackers controlling dumbbell chart series data can inject HTML into series names or colours to execute JavaScript when users hover over the chart.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155792

### CVE-2026-155793 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T20:19:15.893
- Description: apexcharts.js 7.1.0 before 8.10.1 contains a cross-site scripting vulnerability that allows attackers to inject script by supplying unescaped streamgraph series names. Attackers can store malicious series names that the tooltip handler in src/modules/settings/Defaults.js renders as HTML, executing JavaScript when users hover over the chart.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155793

### CVE-2026-155794 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T20:19:16.070
- Description: svglib before 2.6.0 contains an uncontrolled resource consumption vulnerability in svg2rlg() because the use clone budget in _UseExpansionCounter.allow_clone ignores element size. Attackers can supply a small SVG where many use elements reference one element with a huge d or points attribute, exhausting CPU and memory of the converting process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155794

### CVE-2026-155795 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T20:19:16.257
- Description: MoonShine 3.0.0 through 3.18.1, 4.0.0 before 4.21.1, and 5.0.0 before 5.1.0 contains a missing authorization vulnerability in PageController that lets authenticated admin users bypass resource policies. Attackers can send requests with the X-MS-Structure header and a JSON Accept header to read denied resources' records and component state from serialized page structures.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155795

### CVE-2026-155807 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-18T20:19:16.670
- Description: qcadoo MES before 3.2.3 contains a reflected cross-site scripting vulnerability in the login and password change pages of the qcadoo framework, where the targetUrl parameter of /login.html is written unescaped into a JavaScript string in login.jsp and the token parameter of /passwordChange.html is written unescaped into an HTML attribute in passwordChange.jsp. An unauthenticated attacker can send a crafted link that runs script in the browser of a user who opens it, which, when the user is signed in, can perform actions with that user's session, such as uploading a plugin through the plugin installer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155807

### CVE-2026-155808 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T20:19:16.890
- Description: qcadoo MES before 3.2.3 contains a missing authorization vulnerability in the report development console of the qcadoo framework, where ReportDevelopmentController checks only the showReportDevelopment setting, which the package, tomcat and partner distribution profiles ship as true, and performs no role check. A signed-in user without an administrative role can send a POST request to /developReport/generate.html with a JasperReports template whose expressions the server compiles and runs, resulting in arbitrary code execution in the application server, or send an HQL query to /developReport/hql.html to read the user table including password hashes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155808

### CVE-2026-155809 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T20:19:17.067
- Description: qcadoo MES before 3.2.3 contains a missing authorization vulnerability in the plugin installer of the qcadoo framework, where the performDownload.html action of PluginManagmentUrlController has no role check and the security configuration requires only an authenticated session. A signed-in user without an administrative role can upload a file containing JSP code and a plugin descriptor, which is kept under the web root in webapps/ROOT/tmp, then request it with a path parameter such as /tmp/name.jsp;a.html that ResourceFilter treats as an html resource, causing Tomcat to execute it as a JSP that also answers unauthenticated clients. This results in arbitrary code execution with the privileges of the application server process. The restart, enable, disable and uninstall plugin actions of the same controller also lack a role check and accept GET requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155809

### CVE-2026-29019 — HIGH (CVSS: 8.3)

- Published: 2026-12-18T20:19:17.257
- Description: ScreenTinker before 2.6.2 contains a server-side request forgery vulnerability in the AI routes, where endpointAllowed() in server/routes/ai.js checks only the hostname string of a workspace admin supplied endpoint URL and never resolves it, and requests are made with a plain fetch that follows redirects. In hosted mode, an authenticated workspace admin can configure an endpoint whose hostname resolves to an internal address (such as localtest.me), an IPv4-mapped or loopback IPv6 literal (such as [::ffff:7f00:1] or [::1]), or a URL that redirects inward, and then call POST /api/ai/models or /api/ai/generate-design to make the server reach loopback, private network or cloud metadata services and return the response content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-29019

### CVE-2026-32855 — HIGH (CVSS: 8.7)

- Published: 2026-12-18T20:19:17.470
- Description: IFM (Improved File Manager) before 4.2.0 contains a server-side request forgery vulnerability in the remoteUpload function in src/main.php, where checkUrlSsrf() validates the host returned by parse_url() on the raw URL but the cURL request is made to urldecode() of that URL. An attacker can submit a URL such as http://127.0.0.1:8099%2f@1.1.1.1/ that passes the check as a public host but connects to a loopback or internal address after decoding, causing the server to fetch internal resources and save the full response into the file manager root, where it can be downloaded. The check is also exposed to DNS rebinding because the hostname is resolved separately from the request. In the default configuration, which has authentication disabled and remote upload enabled, the issue is exploitable without authentication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-32855

### CVE-2026-32858 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T20:19:17.663
- Description: ServerKit before 1.7.114 contains a missing authorization vulnerability in the workspace creation endpoint, where create_workspace() in backend/app/api/workspaces.py is protected only by @jwt_required() and performs no role check. An authenticated user with the read-only viewer role can send a POST request to /api/v1/workspaces/ to create a workspace and become its owner, then add arbitrary users, including administrators, as members and mint workspace API keys with arbitrary scopes such as * and admin, escalating beyond the permissions the viewer role grants.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-32858

### CVE-2026-128887 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-18T21:18:04.893
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 uses weaker than expected cryptographic algorithms that could allow an attacker to decrypt highly sensitive information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128887

### CVE-2026-128888 — HIGH (CVSS: 8.8)

- Published: 2026-12-18T21:18:05.093
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a local attacker to gain elevated privileges due to improper access control.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128888

### CVE-2026-128889 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-18T21:18:05.283
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 improperly validates TLS certificate validation, which could allow an attacker to obtain sensitive information using man in the middle techniques.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128889

### CVE-2026-128890 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-18T21:18:05.480
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 improperly validates TLS certificate validation, which could allow an attacker to obtain sensitive information using man in the middle techniques.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128890

### CVE-2026-128891 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-18T21:18:05.667
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a remote attacker to execute arbitrary code due to use of a format string with an unbounded '%s' placeholder.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128891

### CVE-2026-128892 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-18T21:18:05.860
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 improperly validates TLS certificate validation, which could allow an attacker to obtain sensitive information using man in the middle techniques.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128892

### CVE-2026-131596 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T21:18:06.057
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a local attacker to gain elevated privileges due to improper access control.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131596

### CVE-2026-131597 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-18T21:18:06.270
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 uses weaker than expected cryptographic algorithms that could allow an attacker to decrypt highly sensitive information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131597

### CVE-2026-135087 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-18T21:18:07.063
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a remote attacker to obtain sensitive information due to the use of a broken or risky cryptographic algorithm.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135087

### CVE-2026-13085 — HIGH (CVSS: 7.8)

- Published: 2026-12-18T21:18:07.610
- Description: A flaw was found in PackageKit when used with the classic DNF backend. UpgradeSystem does not validate the caller-supplied distro_id before using it as release_ver in root-owned cache paths under /var/cache/PackageKit. A local unprivileged user can supply path-traversal sequences (for example ../) so that cache and download operations occur in an attacker-prepared directory. Combined with transactions that skip Polkit authorization when ONLY_DOWNLOAD or SIMULATE is set, librepo can follow an attacker-controlled symlink and write package bytes to an arbitrary root-owned path, enabling local privilege escalation. On distributions whose repository configuration interpolates $releasever into metalink URLs, the same unchecked value can also redirect metadata fetches.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-13085

### CVE-2026-144287 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-18T21:18:08.550
- Description: Use after free in the TCP listen handler in Amazon FreeRTOS-Plus-TCP from V4.2.0 before V4.4.3 might allow remote unauthenticated actor to crash the device or corrupt heap memory via a TCP connection request received while the device's heap is exhausted.



To remediate this issue, users should upgrade to V4.4.3 and apply the fix to any forked or derivative code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144287

### CVE-2026-144444 — MEDIUM (CVSS: 5.9)

- Published: 2026-12-18T21:18:08.790
- Description: IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 does not validate or improperly validates TLS certificate validation, which could allow an attacker to obtain sensitive information using man in the middle techniques.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144444

### CVE-2026-150244 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-18T21:18:11.113
- Description: phpIPAM before 1.9.4 contains a stored cross-site scripting vulnerability in the Vaults certificate views, where vault-items-certificates.php and vault-item-details-general.php print the subject, issuer and subjectAltName values returned by openssl_x509_parse() into the HTML response without escaping. A user with write access to a vault can import a certificate whose Common Name or other fields contain script, which executes in the browser of any user who opens the vault's certificate list or details view, allowing actions with that user's session and access to data shown in the unlocked vault.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150244

### CVE-2026-154233 — HIGH (CVSS: 8.8)

- Published: 2026-12-18T21:18:12.557
- Description: A heap-based buffer overflow in TCP reply option handling in FreeRTOS-Plus-TCP 4.0.0 through 4.4.2 might allow a remote unauthenticated actor to corrupt heap memory and stop the device's networking task. The issue affects builds that enable IPv6, use buffer allocation scheme 2, and use a network driver that sizes receive buffers to match the received frame.



To remediate this issue, users should upgrade to FreeRTOS-Plus-TCP V4.4.3 or later and rebuild and redeploy their firmware. Builds that use buffer allocation scheme 1, or drivers that allocate full-size receive buffers, are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154233

### CVE-2026-154234 — HIGH (CVSS: 7.1)

- Published: 2026-12-18T21:18:12.737
- Description: An untrusted pointer dereference in NetBIOS name service handling in FreeRTOS-Plus-TCP 4.0.0 through 4.4.2 might allow an adjacent network actor to stop the device's networking task on 32-bit builds that have NetBIOS name service and IPv6 support enabled, via a NetBIOS name service query sent over IPv6.



To remediate this issue, users should upgrade to FreeRTOS-Plus-TCP V4.4.3 or later and rebuild and redeploy their firmware. Builds with NetBIOS name service support disabled, which is the default, builds without IPv6 support, and 64-bit targets are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154234

### CVE-2026-154235 — MEDIUM (CVSS: 6.0)

- Published: 2026-12-18T21:18:12.913
- Description: A loop with an unreachable exit condition in DHCP reply handling in FreeRTOS-Plus-TCP 4.0.0 through 4.4.2 might allow an adjacent network actor to stop all network processing on devices that run both DHCP clients, via a DHCPv4 reply that reuses the transaction identifier of an in-progress DHCPv6 exchange.



To remediate this issue, users should upgrade to FreeRTOS-Plus-TCP V4.4.3 or later and rebuild and redeploy their firmware. Builds that run only one DHCP client are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154235

### CVE-2026-154623 — LOW (CVSS: 2.1)

- Published: 2026-12-18T21:18:13.260
- Description: A vulnerability was found in JetKVM up to 0.5.11. Affected by this issue is the function handleCloudRegister of the file ui/src/routes/adopt.tsx of the component Cloud Registration Endpoint. The manipulation of the argument tempToken/oidcGoogle/clientId results in cross-site request forgery. The attack may be launched remotely. The exploit has been made public and could be used. Upgrading to version 0.5.12 can resolve this issue. The patch is identified as 2b3bd2383705535105c361d49b478f997871efe3. You should upgrade the affected component. The vendor was contacted early, responded in a very professional manner and quickly released a fixed version of the affected product.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154623
