# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-04 22:05 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-138003 — CRITICAL (CVSS: 9.0)

- Published: 2026-11-27T22:17:54.837
- Description: A weakness has been identified in TRENDnet TEW-751DR 1.03B01. This impacts the function FUN_0040ed90 of the file wfadev.cgi of the component UPnP/WFA. This manipulation of the argument SOAPAction causes stack-based buffer overflow. The attack is possible to be carried out remotely. A high degree of complexity is needed for the attack. The exploitability is said to be difficult. The exploit has been made available to the public and could be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138003

### CVE-2026-107967 — LOW (CVSS: 0.9)

- Published: 2026-11-27T23:16:36.210
- Description: HCL Verse for Android included a decryption code for compatibility with locally stored values and attachment files created by older application versions (no longer used for data stored by newer versions). HCL Verse for Android version 14.5.16 (November 2026) removed the legacy decryption code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107967

### CVE-2026-138004 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-27T23:16:36.390
- Description: A security vulnerability has been detected in TRENDnet TEW-751DR and TEW-733GR 1.03B01. Affected is the function soapcgi_main of the file /soap.cgi of the component UPnP Igd Control Endpoint. Such manipulation of the argument service leads to os command injection. The attack may be performed from remote. The exploit has been disclosed publicly and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138004

### CVE-2026-107951 — LOW (CVSS: 3.1)

- Published: 2026-11-28T01:16:40.240
- Description: Improper Content Security Policy (CSP) configuration in the BigFix MCM WebUI allowed the data: URI scheme as a source in the img-src directive of the CSP header. This potentially weakens the application's defense-in-depth security mechanism.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107951

### CVE-2026-138117 — HIGH (CVSS: 8.5)

- Published: 2026-11-28T02:17:33.150
- Description: HyperSpy from 1.2.0 before 2.6.0 contains a code execution vulnerability that allows attackers to run Python code by embedding malicious expression strings evaluated with sympy.sympify(). Attackers can craft .hspy or .zspy files with malicious axis, Expression component, or twin function expressions that execute when victims call hs.load() or restore models.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138117

### CVE-2026-138118 — HIGH (CVSS: 8.5)

- Published: 2026-11-28T02:17:33.327
- Description: HyperSpy from 1.4.0 before 2.6.0 contains an insecure deserialization vulnerability that allows attackers to execute arbitrary Python code by supplying crafted stored-model data in .hspy or .zspy files. Attackers can embed a malicious pickle payload in a component's _class_dump or a 'fn'-flagged _whitelist entry, which cloudpickle.loads() (dill in 1.x) runs when the victim restores the model.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138118

### CVE-2026-138119 — HIGH (CVSS: 8.7)

- Published: 2026-11-28T02:17:33.497
- Description: Kestra before 1.3.36 contains a reflected cross-site scripting vulnerability that allows unauthenticated attackers to execute JavaScript by injecting HTML into the executions page sort parameter. Attackers can lure logged-in users to a crafted link whose invalid sort value is rendered unsanitized in an error toast, stealing the non-HttpOnly BASIC_AUTH credential cookie to take over the instance.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138119

### CVE-2026-138120 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-28T02:17:33.690
- Description: Kestra 1.3.24 before 2.0.0 contains a timing side-channel vulnerability in BasicAuthService.isAuthenticated() that allows unauthenticated attackers to enumerate the administrator username. Attackers can send Basic-auth requests with candidate usernames to protected API endpoints and detect slower bcrypt checks to identify the valid account for password guessing.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138120

### CVE-2026-138121 — HIGH (CVSS: 7.5)

- Published: 2026-11-28T02:17:33.887
- Description: Kestra 1.3.24 before 1.3.41 contains an insufficient credential expiration vulnerability that allows holders of a revoked administrator password to keep authenticating on peer webserver nodes through BasicAuthService's process-local verified-token cache. Attackers whose token remains cached on a peer node can call POST /api/v1/{tenant}/basicAuth to overwrite the shared administrator credentials and lock out the legitimate administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138121

### CVE-2026-138122 — LOW (CVSS: 2.3)

- Published: 2026-11-28T02:17:34.067
- Description: ClassroomIO through 1.0.0 contains an insecure direct object reference vulnerability that allows authenticated course members to access other tenants' newsfeed posts by supplying a foreign feedId under their own courseId. Attackers can read, react to, and comment on cross-organization posts, while team members or org admins can also overwrite content, pin flags, and delete them.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138122

### CVE-2026-138148 — MEDIUM (CVSS: 6.9)

- Published: 2026-11-28T02:17:34.257
- Description: picomatch through 4.0.7 contains a glob filter bypass vulnerability because globstar (**) patterns are compiled without the dotAll flag and fail to match line terminators. Attackers who control file, object key or archive entry names containing newline characters can evade ** deny patterns, causing excluded resources to be included and exposed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138148

### CVE-2026-138149 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-28T02:17:34.423
- Description: FeatBit before 6.1.3 contains an authorization bypass vulnerability that allows authenticated members of one organization to read other organizations' segments by supplying foreign segment identifiers. Attackers can query the SegmentController segment, by-ids, and flag-references endpoints with their own envId to retrieve end-user keys, targeting rules, and referencing feature flag keys.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138149

### CVE-2026-138150 — MEDIUM (CVSS: 6.8)

- Published: 2026-11-28T02:17:34.610
- Description: SimGear through 2024.1.7 contains an infinite loop vulnerability in sgSimpleBuffer::resize() where an unsigned 32-bit wraparound in the size-doubling loop leaves the size at zero. Attackers can supply a crafted .btg scenery file with an oversized byte count exceeding 2^31 to hang the loading process in FlightGear.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138150

### CVE-2026-138151 — HIGH (CVSS: 8.2)

- Published: 2026-11-28T02:17:34.767
- Description: bgpq4 before 1.17 contains an integer overflow vulnerability in expander.c that allows malicious IRR servers to corrupt heap memory by sending crafted A<len> replies. Attackers controlling the IRR server or tampering with the plaintext TCP connection can announce a ULONG_MAX or -1 length, wrapping the allocation to one byte and crashing bgpq4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138151

### CVE-2026-138152 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-28T02:17:34.930
- Description: Otter – Page Builder Blocks & Extensions for Gutenberg before 3.2.12 contains a server-side request forgery vulnerability that allows Contributor-level attackers to make the server contact arbitrary hosts via crafted Mailchimp API keys. Attackers can POST to the otter/v1/form/editor REST route with an apiKey whose data-center segment embeds a host, following redirects to internal services and reading partial responses.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138152

### CVE-2026-138153 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-28T02:17:35.093
- Description: Otter – Page Builder Blocks & Extensions for Gutenberg before 3.2.12 contains an incorrect authorization vulnerability in the Posts Grid block and Atomic Wind query loop that allows Contributor-level attackers to read non-public post type entries. Attackers can set the postTypes or queryPostType block attributes to types like flamingo_inbound or shop_coupon to expose titles and text, while the Atomic Wind custom_field path also leaks protected post meta.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138153

### CVE-2026-138154 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-28T03:17:06.863
- Description: POSTAL 2 before build 26810491 contains a sandbox escape vulnerability that allows malicious Steam Workshop mods to execute code by calling ConsoleCommand with a start file URI. Attackers can ship a batch file in a mod at the predictable workshop install path and launch it via ShellExecuteW, executing commands as the player on Windows.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138154

### CVE-2026-138158 — HIGH (CVSS: 7.0)

- Published: 2026-11-28T03:17:07.590
- Description: libgphoto2 through 2.5.34 contains a stack buffer overflow in sierra_get_string_register() that lets a malicious sierra-protocol camera or USB device overwrite stack memory. When files are listed, the device can answer the file-name register with an oversized packet, writing up to 32 KB past small stack buffers to cause crashes or possible code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138158

### CVE-2026-138159 — HIGH (CVSS: 7.7)

- Published: 2026-11-28T03:17:07.753
- Description: edbrowse through 3.8.19 contains an integer overflow in stringAndBytes() that allows malicious servers to write past a heap buffer by sending response bodies larger than 2 GB. When a user browses to an attacker-controlled HTTP, FTP, or gopher server, the oversized body skips reallocation and corrupts the heap, causing crashes or potentially code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138159

### CVE-2026-138160 — HIGH (CVSS: 8.5)

- Published: 2026-11-28T03:17:07.910
- Description: Gammu before 1.45.2 contains a stack-based buffer overflow vulnerability in ReadBackupTextLen() that allows attackers to overwrite stack memory via crafted backup files. Attackers can supply overlong quoted text values decoded into a 10,000-byte stack array during convertbackup, restore, or GSM_ReadBackupFile calls, causing crashes or potential code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138160

### CVE-2026-138161 — HIGH (CVSS: 8.5)

- Published: 2026-11-28T03:17:08.073
- Description: Gammu before 1.45.2 contains a buffer overflow vulnerability in LoadBackup() that allows attackers to corrupt memory by supplying an overlong MD5 value in a crafted backup file. Attackers can overwrite adjacent phonebook and calendar entry pointers via strcpy() into MD5Original when files are loaded with convertbackup or restore, causing crashes or potential code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138161

### CVE-2026-138162 — HIGH (CVSS: 7.3)

- Published: 2026-11-28T03:17:08.223
- Description: Gammu before 1.45.2 contains a stack-based buffer overflow vulnerability in ALCATEL_EncodeString() that allows attackers to overwrite stack memory via oversized encoded phonebook text. Attackers can supply a crafted backup restored with gammu restore or addnew to an attached Alcatel phone, using GSM extension characters to crash Gammu or potentially execute code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138162

### CVE-2026-138163 — HIGH (CVSS: 8.5)

- Published: 2026-11-28T03:17:08.383
- Description: Gammu before 1.45.2 contains a heap-based buffer overflow in ReadWAPSettingsEntry() that allows attackers to corrupt heap memory via crafted backup files with excess WAP or MMS settings entries. Attackers can supply a backup with more than four TitleNN keys in a [WAPSettings] or [MMSSettings] section, loaded via convertbackup, restore, or GSM_ReadBackupFile, causing crashes or potential code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138163

### CVE-2026-138164 — MEDIUM (CVSS: 4.8)

- Published: 2026-11-28T03:17:08.537
- Description: Gammu before 1.45.2 contains a stack-based buffer overflow vulnerability in SaveBackupText() in backtext.c that allows attackers to corrupt stack memory by supplying long text fields. Attackers can craft a backup with long calendar or note fields that, when converted with gammu convertbackup, writes hex digits past the 10,000-byte stack buffer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138164

### CVE-2026-112231 — MEDIUM (CVSS: 6.4)

- Published: 2026-11-28T06:16:40.583
- Description: The Popup Builder  WordPress plugin through 4.4.6 does not sanitise or escape a custom styling value before storing it and printing it back into the pages a popup loads on, allowing users who are allowed to manage popups (an ability that can be delegated to lower-privileged roles) to inject JavaScript that executes in the browser of every visitor, including logged-in administrators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112231

### CVE-2026-112232 — MEDIUM (CVSS: 6.8)

- Published: 2026-11-28T06:16:42.010
- Description: The Popup Builder  WordPress plugin through 4.4.6 does not properly sanitize and escape a popup shortcode attribute before it is reflected into a page and evaluated client-side, allowing users with the Contributor role and above to inject arbitrary JavaScript that executes in the session of any higher-privileged user, such as an administrator, who views the affected content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112232

### CVE-2026-112233 — MEDIUM (CVSS: 5.3)

- Published: 2026-11-28T06:16:42.110
- Description: The Popup Builder  WordPress plugin through 4.4.6 does not check the publish status or the visitor's capabilities before rendering a popup requested by its ID in the URL, allowing unauthenticated users to read the content and configuration of popups that are still drafts or are marked private.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112233

### CVE-2026-112234 — MEDIUM (CVSS: 4.1)

- Published: 2026-11-28T06:16:42.223
- Description: The Popup Builder  WordPress plugin through 4.4.6 does not validate a user-supplied URL before requesting it server-side and storing the fetched response so that it can be read back, allowing users with Administrator privileges to perform Server-Side Request Forgery (SSRF) attacks and read the responses of internal services.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112234

### CVE-2026-112235 — LOW (CVSS: 3.3)

- Published: 2026-11-28T06:16:42.327
- Description: The Popup Builder  WordPress plugin through 4.4.6 does not properly check authorization before allowing a user to store popup preview data against arbitrary posts, nor restrict who can read that content back on public requests, allowing users granted access to the Popup Builder  WordPress plugin through 4.4.6 to disclose the private and draft content of posts they do not own to unauthenticated visitors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-112235

### CVE-2026-123654 — HIGH (CVSS: 7.5)

- Published: 2026-11-28T06:16:42.433
- Description: Themify Base WordPress theme through 1.2.4 does not perform capability checks on its option save and read AJAX actions, which are protected only by a generic nonce that other  commonly expose on the front end, allowing users with a role as low as Subscriber to update arbitrary blog options such as the default role and open registration, and gain administrator access when such a  is active.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123654

### CVE-2026-138005 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-28T10:17:00.010
- Description: A vulnerability was detected in TRENDnet TEW-751DR 1.03B01. Affected by this vulnerability is the function gena.php::GENA_notify_init of the file htdocs/upnpinc/gena.php of the component UPnP Event Handler. Performing a manipulation of the argument uri results in os command injection. It is possible to initiate the attack remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138005

### CVE-2026-138036 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-28T10:17:00.503
- Description: A vulnerability was detected in Free5GC up to 4.3.0. The impacted element is the function PostPoliciesProcedure of the file internal/sbi/processor/ampolicy.go of the component PCF. Performing a manipulation of the argument supi results in incomplete cleanup. The attack is possible to be carried out remotely. The exploit is now public and may be used. The patch is named eba1c481300df4e7ac8000c99d0cc36dd73b941e. Applying a patch is the recommended action to fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138036

### CVE-2026-138037 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-28T12:17:41.370
- Description: A flaw has been found in Open5GS up to 2.8.0. This affects the function ogs_pfcp_handle_create_urr of the file lib/pfcp/handler.c of the component UPF PFCP N4. Executing a manipulation of the argument URR ID can lead to reachable assertion. The attack may be performed from remote. The exploit has been published and may be used. This patch is called 08e0940e14ec41284e4270084694549de43dc219. It is best practice to apply a patch to resolve this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138037

### CVE-2026-138038 — MEDIUM (CVSS: 5.5)

- Published: 2026-11-28T12:17:41.817
- Description: A vulnerability has been found in Open5GS 2.8.0. This impacts the function nrf_nnrf_handle_nf_discover of the file src/nrf/nnrf-handler.c of the component NRF. The manipulation leads to reachable assertion. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used. The identifier of the patch is dbc35e6aadeb3f6ef3e028a8b52ee3cf5920082e. It is recommended to apply a patch to fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138038

### CVE-2026-5771 — MEDIUM (CVSS: 4.3)

- Published: 2026-11-28T12:17:42.027
- Description: The Loco Translate plugin for WordPress is vulnerable to Arbitrary File Write/Overwrite via Path Traversal in all versions up to, and including, 2.8.4. This is due to the normalize() function processing '..' segments in user-supplied paths without verifying that the resolved absolute path remains within the base directory. This makes it possible for authenticated attackers, with Custom+ level access and above, to write translation files to arbitrary locations on the filesystem.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-5771
