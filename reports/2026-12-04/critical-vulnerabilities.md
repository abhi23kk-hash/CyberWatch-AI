# Critical Vulnerability Watch

Generated: 2026-12-04 05:26 UTC
Records included: 44

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-124802 — HIGH (CVSS: 8.8)

- Published: 2026-11-27T06:17:08.353
- Description: The Dilemma Lite WordPress plugin through 1.1.1 does not sanitise or escape the choices of dilemmas submitted by visitors before outputting them in the admin dashboard and on the front end, allowing unauthenticated attackers to perform Stored Cross-Site Scripting attacks against administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124802

### CVE-2026-137721 — CRITICAL (CVSS: 10.0)

- Published: 2026-11-27T06:17:09.443
- Description: A vulnerability in the Platform component of Mitel OpenScape 4000 and OpenScape 4000 Manager could allow an attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit could allow an attacker to execute arbitrary commands within the context of the system. This vulnerability affects OpenScape 4000, versions V11 R0.22 through V11 R2.11 and V10 R1.68 and earlier, and OpenScape 4000 Manager, versions V11 R0.22 through V11 R2.11 and V10 R1.34 through V10 R1.68. This is MTLVULN-1786.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137721

### CVE-2026-137723 — CRITICAL (CVSS: 9.6)

- Published: 2026-11-27T06:17:09.587
- Description: A vulnerability in the Platform component of Mitel OpenScape 4000 and OpenScape 4000 Manager could allow an attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit could allow an attacker to execute arbitrary commands within the context of the system. This vulnerability affects OpenScape 4000, versions V11 R0.22 through V11 R2.11 and V10 R1.68 and earlier, and OpenScape 4000 Manager, versions V11 R0.22 through V11 R2.11 and V10 R1.34 through V10 R1.68. This is MTLVULN-1793.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137723

### CVE-2026-137724 — CRITICAL (CVSS: 10.0)

- Published: 2026-11-27T06:17:09.727
- Description: A vulnerability in the Platform component of Mitel OpenScape 4000, and OpenScape 4000 Manager could allow an unauthenticated attacker to conduct an unauthorized access attack due to improper authentication mechanisms. A successful exploit could allow an attacker to obtain sensitive information and gain unauthorized access to system. This vulnerability affects OpenScape 4000, versions V11 R0.22 through V11 R2.11 and V10 R1.68 and earlier, and OpenScape 4000 Manager, versions V11 R0.22 through V11 R2.11 and V10 R1.34 through V10 R1.68. This is MTLVULN-1785.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137724

### CVE-2026-137738 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-27T06:17:09.867
- Description: In RealVNC Server before 7.19.1, UDP-based connections could potentially be exploited without authentication to execute code remotely or cause the software to crash. This could allow an attacker to remotely execute code as root on certain platforms or perform a denial of service attack. This issue affects RealVNC Viewer: from 8.4.0 through 8.6.1; RealVNC Classic Viewer: from 6.4.0 through 7.18.2; RealVNC Server: from 6.4.0 through 7.19.0; RealVNC Connect App: through 8.6.1; RealVNC iOS Viewer: from 3.7.0 through 4.9.5; RealVNC Android Viewer: from 3.5.0 through 4.9.5; RealVNC iOS Server: through 2.8.1; RealVNC Android Server: through 2.8.3; On-Demand Assist: through 3.4.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137738

### CVE-2026-77682 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T07:17:03.603
- Description: A code injection vulnerability exists in Epiphany when the user invokes form autofill from the context menu on a page containing a malicious HTML form.

In embed/web-process-extension/resources/js/ephy_autofill.js, getSelector() builds a CSS selector by directly interpolating an element's id attribute:

    path.unshift(`#${el.id}`);

When the user selects an autofill entry, the browser process in embed/ephy-web-view.c previously constructed JavaScript using sprintf with the selector embedded in single quotes:

    EphyAutofill.fill(PAGE_ID, 'SELECTOR', FILL_CHOICE);

Because SELECTOR comes from attacker-controlled page content and is not escaped, a crafted id such as a'); PAYLOAD; var _=(' breaks out of the string literal and executes arbitrary JavaScript when the script is evaluated.

The injected code runs in Epiphany's private autofill script world, which hosts EphyAutofill credential APIs and password manager save/request handlers. The reporter demonstrated a proof of concept that injects credentials into another domain and uses Ephy.permissionsManager to enumerate domains with special permissions. Full exfiltration of all saved passwords was not demonstrated but may be possible given the privileges of this context.

Exploitation requires the victim to visit a malicious page, right-click on a form field, and choose an Autofill context menu item. This is a deliberate user action but does not require installing software or entering credentials manually.

Affected versions: Epiphany >= 47.beta.
Fixed upstream in epiphany 50.6 and 49.9 via merge request !2147, which replaces sprintf-based script evaluation with a WebKit user message and jsc_value_object_invoke_method() passing the selector as a typed string argument.
Upstream report: https://gitlab.gnome.org/GNOME/epiphany/-/issues/2921
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-77682

### CVE-2026-132890 — HIGH (CVSS: 8.3)

- Published: 2026-11-27T09:17:01.030
- Description: In Eclipse Dataspace Components (EDC) Connector 1.0.0-RC2 through 1.0.0-RC7, the HashiCorp Vault extension does not reject .. path segments in secret aliases. In a multi-participant (virtual) control plane where vault partitions share the runtime's Vault token, an authenticated participant can set a callback secret alias that escapes its own vault partition. The connector then reads secrets of other participants or of the runtime, such as STS client secrets or the encryption key, and sends them to an endpoint the attacker chooses.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132890

### CVE-2026-133842 — HIGH (CVSS: 8.2)

- Published: 2026-11-27T09:17:01.180
- Description: A flaw was found in Flatpak’s flatpak-system-helper. When a system-wide app, runtime, or extension uses the extra-data mechanism and its apply_extra logic creates a deeply nested directory tree, permission canonicalization can fail (for example with EMFILE). Affected Flatpak versions can still report success without clearing setuid/setgid bits, leaving a setuid-root executable under /var/lib/flatpak. A local attacker who can install or update such content system-wide, or who can already execute code as a local user in cooperation with that content, can escalate privileges to root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133842

### CVE-2026-133845 — HIGH (CVSS: 7.3)

- Published: 2026-11-27T09:17:01.363
- Description: A flaw was found in Flatpak’s flatpak-portal. When a sandboxed application invokes Spawn() and maps two different file descriptors to the same handle, dup2() can fail. Affected Flatpak versions do not handle that failure, so a file descriptor that was open inside flatpak-portal (commonly the unfiltered D-Bus session bus) can be passed into the subsandbox. A malicious or compromised Flatpak app with no special privileges can use this to escape the sandbox.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133845

### CVE-2026-133938 — HIGH (CVSS: 8.6)

- Published: 2026-11-27T09:17:01.530
- Description: The backend language switch action (quick_change_language) of the JTL-Shop administration backend is executed without a CSRF token check, and the supplied language value is neither validated against the installed backend languages nor encoded on output. The value is stored in the session and in the account data of the administrator and rendered without output encoding in JavaScript strings and HTML attributes of backend pages. An unauthenticated remote attacker can thereby cause script code to be executed in the browser of a logged-in administrator who opens a crafted web page; the code can perform actions with the privileges of that administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133938

### CVE-2026-133939 — HIGH (CVSS: 8.6)

- Published: 2026-11-27T09:17:01.753
- Description: The OPC (OnPage Composer) start menu, which JTL-Shop shows to logged-in backend users on storefront pages, writes the current page identifier (which contains the search term on search pages) and further values into single-quoted JavaScript strings without escaping. A single quote in the search term terminates the string. An unauthenticated remote attacker can thereby cause script code to be executed in the browser of a backend user who opens a crafted link while logged in to the backend in the same browser; the code runs with the privileges of that user and can use the backend session token contained in the same script to send requests to the backend. Visitors and customers do not receive the start menu and are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133939

### CVE-2026-133940 — HIGH (CVSS: 8.2)

- Published: 2026-11-27T09:17:01.970
- Description: The access rules of JTL-Shop (export/.htaccess and export/backup/.htaccess) release files with the extensions gz and zip for the export directory without withdrawing this release in the subdirectory export/backup, in which the shop stores database dumps and file backups. As a result, backup files in this directory can be downloaded without authentication by anyone who knows or guesses the file name. Up to version 5.5.5 the names of database backups consist only of a timestamp; from version 5.6.0 they contain a random component, which does not replace access control. The backups contain the complete shop database (customer data, orders, password hashes) and, for file backups, files of the shop. The access rules are only evaluated by Apache. On installations where another web server, for example nginx, delivers static files such as gz and zip directly (including nginx in front of Apache), the files remain accessible even with the corrected rules, unless the directory is blocked at server level.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133940

### CVE-2026-133941 — HIGH (CVSS: 8.6)

- Published: 2026-11-27T09:17:02.120
- Description: The country manager page of the JTL-Shop administration backend (/admin/countries) writes the request parameter activeSortOrder without output encoding into a single-quoted JavaScript string and into HTML attributes. The overview page requires no CSRF token. An unauthenticated remote attacker can thereby cause script code to be executed in the browser of a logged-in backend user who opens a crafted link in the same browser (the session cookie carries no SameSite attribute by default); the code runs with the privileges of that user and can use the backend token of the same page to send requests to the backend. Visitors and customers are not affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133941

### CVE-2026-59103 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-27T09:17:02.453
- Description: MONEO ERP exposes the Ping method of its _slave JSON-RPC service over WebSocket as @rpc.openpublic, so it can be called without a valid session. The method's only guard compares the calling application name with "_login", but that value is taken from the client-controlled params.appname field of the request. When the check passes, Ping stores an attacker-chosen session ID, user number and company in the server session store, and subsequent session validation accepts that session. An unauthenticated remote attacker can therefore create a valid session as any user, including administrators, in any company (tenant) hosted on the server and invoke authenticated RPC methods with that user's privileges, gaining read and write access to that company's data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-59103

### CVE-2026-80268 — HIGH (CVSS: 7.8)

- Published: 2026-11-27T09:17:03.140
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Exposure of Resource to Wrong Sphere vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Remote execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80268

### CVE-2026-80448 — HIGH (CVSS: 7.7)

- Published: 2026-11-27T09:17:03.407
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Server-Side Request Forgery (SSRF) vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Unauthorized access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80448

### CVE-2026-80450 — HIGH (CVSS: 7.7)

- Published: 2026-11-27T09:17:03.683
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Certificate Validation vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Elevation of privileges and Remote execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80450

### CVE-2026-80451 — HIGH (CVSS: 7.8)

- Published: 2026-11-27T09:17:03.817
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use of Hard-coded Cryptographic Key vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Remote execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80451

### CVE-2026-80453 — HIGH (CVSS: 8.4)

- Published: 2026-11-27T09:17:04.077
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Download of Code Without Integrity Check vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Unauthorized access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80453

### CVE-2026-80457 — HIGH (CVSS: 7.8)

- Published: 2026-11-27T10:17:28.610
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Incorrect Permission Assignment for Critical Resource vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80457

### CVE-2026-80459 — HIGH (CVSS: 7.3)

- Published: 2026-11-27T10:17:28.887
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Insecure Temporary File vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Filesystem access for attacker.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80459

### CVE-2026-80472 — HIGH (CVSS: 8.1)

- Published: 2026-11-27T10:17:29.417
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80472

### CVE-2026-80475 — HIGH (CVSS: 7.7)

- Published: 2026-11-27T10:17:29.807
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Server-Side Request Forgery (SSRF) vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Server-side request forgery.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80475

### CVE-2026-80477 — HIGH (CVSS: 8.4)

- Published: 2026-11-27T10:17:30.073
- Description: Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Script injection.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-80477

### CVE-2026-127118 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T11:17:05.393
- Description: RCDevs OpenOTP SMS integration connector does not validate the TLS certificate of the remote endpoint, and transmitted the connection credentials and the message content as parameters in the request URL. An attacker in a privileged network position can intercept or tamper with this traffic.


This issue was fixed in version 1.1
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127118

### CVE-2026-129052 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:05.543
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Greg Winiarski WPAdverts wpadverts allows Stored XSS.This issue affects WPAdverts: from n/a through 2.3.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129052

### CVE-2026-135941 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:05.693
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Booking Activities Team Booking Activities booking-activities allows Reflected XSS.This issue affects Booking Activities: from n/a through 1.19.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135941

### CVE-2026-135942 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:05.833
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Themeum Tutor LMS tutor allows Reflected XSS.This issue affects Tutor LMS: from n/a through 4.2.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135942

### CVE-2026-135949 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:05.973
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Themeisle MPG multiple-pages-generator-by-porthas allows Reflected XSS.This issue affects MPG: from n/a through 4.2.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135949

### CVE-2026-135951 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:06.117
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Designinvento DirectoryPress directorypress allows Reflected XSS.This issue affects DirectoryPress: from n/a through 3.6.27.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135951

### CVE-2026-135958 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:06.260
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in jgwhite33 WP Review Slider wp-facebook-reviews allows Stored XSS.This issue affects WP Review Slider: from n/a through 15.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135958

### CVE-2026-135961 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T12:17:06.530
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Continuous Image Carousel With Lightbox continuous-image-carousel-with-lightbox allows Stored XSS.This issue affects Continuous Image Carousel With Lightbox: from n/a through 2.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135961

### CVE-2026-106169 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-27T13:17:21.130
- Description: A Deserialization of Untrusted Data vulnerability in the eventbus execution in Google Cloud Application Integration versions prior to 2026-09-22 on Google Cloud Platform allows an authenticated attacker to achieve remote code execution using a crafted serialized Java object.


This vulnerability was patched on 22 September 2026, and no customer action is needed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-106169

### CVE-2026-133720 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:22.543
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Socio WP Telegram Widget and Join Link wptelegram-widget allows Reflected XSS.This issue affects WP Telegram Widget and Join Link: from n/a through 2.2.16.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133720

### CVE-2026-134717 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:22.707
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in wp.insider Simple Membership simple-membership allows Stored XSS.This issue affects Simple Membership: from n/a through 4.8.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134717

### CVE-2026-134939 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:22.877
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in David Lingren Media LIbrary Assistant media-library-assistant allows Reflected XSS.This issue affects Media LIbrary Assistant: from n/a through 3.43.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134939

### CVE-2026-134957 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:23.030
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Chill Image Photo Gallery Final Tiles Grid final-tiles-grid-gallery-lite allows DOM-Based XSS.This issue affects Image Photo Gallery Final Tiles Grid: from n/a through 3.6.18.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134957

### CVE-2026-134963 — CRITICAL (CVSS: 9.9)

- Published: 2026-11-27T13:17:23.347
- Description: Improper Control of Generation of Code ('Code Injection') vulnerability in Webdeclic WPMasterToolKit wpmastertoolkit allows Code Injection.This issue affects WPMasterToolKit: from n/a through 2.26.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134963

### CVE-2026-135911 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:23.670
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in PI Web Solution Product Enquiry for WooCommerce enquiry-quotation-for-woocommerce allows Stored XSS.This issue affects Product Enquiry for WooCommerce: from n/a through 2.2.34.64.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135911

### CVE-2026-135930 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-27T13:17:23.827
- Description: Authentication Bypass by Spoofing vulnerability in TMS Amelia ameliabooking allows Identity Spoofing.This issue affects Amelia: from n/a through 2.4.14.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135930

### CVE-2026-135933 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-27T13:17:23.983
- Description: Incorrect Privilege Assignment vulnerability in Tobias WebinarIgnition webinar-ignition allows Privilege Escalation.This issue affects WebinarIgnition: from n/a through 4.28.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135933

### CVE-2026-135948 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:24.147
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Themeisle MPG multiple-pages-generator-by-porthas allows Stored XSS.This issue affects MPG: from n/a through 4.2.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135948

### CVE-2026-135950 — HIGH (CVSS: 7.1)

- Published: 2026-11-27T13:17:24.307
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in fifu.app Featured Image from URL featured-image-from-url allows Stored XSS.This issue affects Featured Image from URL: from n/a through 6.1.8.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135950

### CVE-2026-137746 — HIGH (CVSS: 7.7)

- Published: 2026-11-27T13:17:24.907
- Description: A flaw has been found in Free5GC 4.3.0. This vulnerability affects unknown code of the component SMF. This manipulation causes resource consumption. The attack may be initiated remotely. The exploit has been published and may be used. The pull request to fix this issue awaits acceptance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137746
