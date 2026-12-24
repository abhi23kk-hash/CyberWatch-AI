# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-24 20:05 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2021-25632 — HIGH (CVSS: 8.8)

- Published: 2026-12-17T20:17:48.837
- Description: LibreOffice has a feature where hyperlinks in a document can be activated by CTRL+click. Under macOS the link can be passed to the system 'open' utility for handling. LibreOffice contains a denylist of extensions that it blocks from passing to 'open' to avoid attempting to launch executables. In the LibreOffice 7-1 series in versions prior to 7.1.3, and in the 7-0 series in versions prior to 7.0.6, the denylist did not include the .fileloc extension, which could be used to launch an executable on the system.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2021-25632

### CVE-2025-71503 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-17T20:17:51.810
- Description: Ashampoo ZIP FREE 1.0.7 for Windows, in builds released before 2026-12-15, contains a Mark-of-the-Web bypass vulnerability because it does not propagate the Zone.Identifier alternate data stream from a downloaded archive to the files it extracts. Files extracted from an Internet-zone archive are written without Mark-of-the-Web, so Windows does not display the open-file security warning or perform a SmartScreen reputation check when they are run. An attacker who delivers a crafted archive through phishing or a download link can cause a user to extract and run a malicious .bat, .cmd, .js or .hta script without these protections. The vendor fixed the issue in the 1.0.7 installer signed on 2026-12-15 (ashampoo_zip_free_28561.exe) without changing the version number.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2025-71503

### CVE-2026-119314 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-17T20:17:58.130
- Description: A command injection vulnerability exists in the AD Events Listener of Tenable Identity Exposure on-premises versions 3.93.5 and earlier and 3.77.17 and earlier. An authenticated, remote attacker could execute arbitrary commands on the host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119314

### CVE-2026-119315 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-17T20:17:58.310
- Description: Tenable Identity Exposure on-premises versions 3.93.5 and earlier and 3.77.17 and earlier do not adequately limit resource use in the GraphQL API. An authenticated, remote attacker could degrade availability with crafted requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119315

### CVE-2026-119316 — MEDIUM (CVSS: 4.1)

- Published: 2026-12-17T20:17:58.570
- Description: Tenable Identity Exposure on-premises versions 3.93.5 and earlier and 3.77.17 and earlier write the Secure Relay linking key to an error log. A local user with access to the log could read the key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119316

### CVE-2026-119605 — LOW (CVSS: 3.7)

- Published: 2026-12-17T20:18:00.720
- Description: A flaw was found in the keycloak-services component of Keycloak, an open-source identity and access management solution. The issue occurs when the OAuth 2.0 token endpoint processes an invalid authorization code, incorrectly treating it as a code reuse attempt and detaching the associated client session before verification. This can allow an attacker to prematurely terminate a user's session for a specific client, leading to a denial of service for that user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119605

### CVE-2026-129922 — HIGH (CVSS: 8.7)

- Published: 2026-12-17T20:18:02.697
- Description: ServiceNow has addressed a cross-site scripting security issue that was identified in the ServiceNow AI Platform. This issue could enable an unauthenticated user, in certain circumstances, to cause script content to execute in the browser of another user who visits an affected page.  

ServiceNow deployed an update to hosted instances and provided the update to our partners and self-hosted customers. Further, the issue is addressed in the listed patches and hot fixes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129922

### CVE-2026-130022 — MEDIUM (CVSS: 4.6)

- Published: 2026-12-17T20:18:02.867
- Description: Nessus versions prior to 10.12.7 do not neutralize HTML in the names of saved filters. An authenticated, remote user could store HTML that is rendered in the browsers of other users who view the filter.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130022

### CVE-2026-130023 — LOW (CVSS: 2.8)

- Published: 2026-12-17T20:18:03.083
- Description: On Linux and macOS, Nessus versions prior to 10.12.7 create bug-report archives with world-readable permissions. A local user could read the contents of the archive.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130023

### CVE-2026-131869 — MEDIUM (CVSS: 6.4)

- Published: 2026-12-17T20:18:03.413
- Description: Tenable OT Security versions prior to 4.8.66 do not properly escape certain user input fields. An authenticated, remote user could store HTML that is rendered in the sessions of other users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131869

### CVE-2026-131870 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-17T20:18:03.577
- Description: Tenable OT Security versions prior to 4.8.66 do not enforce certain role restrictions on the server side. An authenticated, remote user could perform actions their role does not allow by sending requests directly to the server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131870

### CVE-2026-131878 — HIGH (CVSS: 7.7)

- Published: 2026-12-17T20:18:03.733
- Description: An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the handling of credential preferences. An authenticated, remote attacker with low privileges could inject SQL and read data belonging to other organizations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131878

### CVE-2026-131880 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-17T20:18:03.903
- Description: Tenable Security Center versions prior to 6.10.0 contain an incorrect authorization check in the API key management function. An authenticated, remote user could delete API keys belonging to other users in the same organization.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131880

### CVE-2026-131881 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-17T20:18:04.057
- Description: Tenable Security Center versions prior to 6.10.0 do not enforce ownership checks on certain export actions. An authenticated, remote user could export content belonging to groups they are not authorized to access.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131881

### CVE-2026-131882 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-17T20:18:04.230
- Description: Tenable Security Center versions prior to 6.10.0 do not properly restrict the policy copy action. An authenticated, remote user could copy and view scan policies belonging to other groups.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131882

### CVE-2026-131883 — HIGH (CVSS: 7.4)

- Published: 2026-12-17T20:18:04.423
- Description: Tenable Security Center versions prior to 6.10.0 do not invalidate login tokens when a user logs out or an account is locked. An attacker who obtained a token could continue to use it to access the application after the session should have ended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131883

### CVE-2026-131884 — MEDIUM (CVSS: 5.4)

- Published: 2026-12-17T20:18:04.580
- Description: An XML external entity (XXE) vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the scan result import function. An authenticated, remote user could cause the server to read local files or make requests to internal systems.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131884

### CVE-2026-131885 — LOW (CVSS: 2.7)

- Published: 2026-12-17T20:18:04.787
- Description: Tenable Security Center versions prior to 6.10.0 do not validate the owner value when objects are created. An authenticated Security Manager restricted to certain groups could create objects in groups they are not permitted to manage.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131885

### CVE-2026-131886 — MEDIUM (CVSS: 5.0)

- Published: 2026-12-17T20:18:04.967
- Description: Tenable Security Center versions prior to 6.10.0 do not neutralize control characters in alert messages sent to syslog. An authenticated, remote user could inject crafted content into the syslog stream, which could be used to forge or obscure log entries.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131886

### CVE-2026-131887 — LOW (CVSS: 3.8)

- Published: 2026-12-17T20:18:05.133
- Description: Tenable Security Center versions prior to 6.10.0 contain a permission check bypass in role management. An authenticated user with the role manager privilege could grant their own role scanning rights that they were not authorized to hold.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131887

### CVE-2026-131888 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-17T20:18:05.300
- Description: An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in a vulnerability analysis filter. The injected SQL runs with elevated database privileges, so an authenticated, remote user with low privileges could read data belonging to other organizations and read files on the host, and could modify data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131888

### CVE-2026-131889 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-17T20:18:05.457
- Description: A command injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the handling of uploaded request data used by a background job. An authenticated, remote user with administrative privileges could execute arbitrary operating system commands as the Security Center service account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131889

### CVE-2026-131890 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-17T20:18:05.613
- Description: Tenable Security Center versions prior to 6.10.0 do not perform an authorization check when reading repository attachments. An authenticated, remote user could read attachments belonging to other organizations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131890

### CVE-2026-133518 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-17T20:18:07.383
- Description: ServiceNow has remediated an access control security issue that was identified in the ServiceNow AI Platform. This security issue could enable an unauthenticated user, in certain circumstances, to create, modify, or delete instance data beyond what was intended. 

ServiceNow deployed an update to hosted instances, and provided the update to our partners and self-hosted customers. Further, the vulnerability is addressed in the listed patches and hot fixes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133518

### CVE-2026-138442 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-17T20:18:10.357
- Description: ServiceNow has remediated a sandbox escape security issue that was identified in the ServiceNow AI Platform. This issue could enable an unauthenticated user to bypass script sandbox restrictions and execute arbitrary code on the affected instance. 
 
ServiceNow deployed an update to hosted instances, and provided the update to our partners and self-hosted customers. ServiceNow detected limited exploitation of this vulnerability prior to remediation, and customers identified as affected were notified directly. We recommend customers promptly apply appropriate updates or upgrade to a patched release if they have not already done so.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138442

### CVE-2026-148256 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-17T20:18:12.257
- Description: IBM Engineering AI Hub 1.0.0 could allow a remote authenticated attacker to inject forged log entries due to improper output neutralization for logs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148256

### CVE-2026-148257 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-17T20:18:12.467
- Description: IBM Engineering AI Hub 1.0.0 could allow a remote authenticated attacker to obtain sensitive information due to generation of error messages containing sensitive information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148257

### CVE-2026-148258 — LOW (CVSS: 3.3)

- Published: 2026-12-17T20:18:12.673
- Description: IBM Engineering AI Hub 1.0.0 could allow a local attacker to obtain sensitive information due to insertion of sensitive information into log files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148258

### CVE-2026-149929 — HIGH (CVSS: 8.9)

- Published: 2026-12-17T20:18:14.870
- Description: Unverified ownership of the default S3 bucket in the training and AI Registry workflows in AWS SageMaker Python SDK before 3.22.1 might allow a remote unauthenticated actor to receive customer training data and replace model artifacts used by downstream workflows via a pre-created bucket that matches the SDK's predictable default bucket name.



To remediate this issue, users should upgrade to version 3.22.1 or later. Users of affected versions should also confirm that their account owns the default SageMaker bucket in each region they use.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149929

### CVE-2026-150239 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-17T20:18:15.223
- Description: rsyncwrapper versions prior to 4.0.0 contain an OS command injection vulnerability in lib/rsyncwrapper.js. The library always assembles the rsync invocation as a single command string and executes it through a shell, using /bin/sh -c on POSIX systems and cmd.exe /s /c on Windows. Its only sanitizer, escapeSpaces(), escapes space characters only and is applied only to the src, dest, include, exclude and excludeFirst options, while the host, port, privateKey and sshCmdArgs options are interpolated without any escaping. Shell metacharacters such as ;, |, &, $(), backticks, redirection operators and newlines therefore pass through unmodified. An attacker who can influence any option value passed to rsyncwrapper by a consuming application, such as a user-supplied file path or host name in a backup, sync or deployment service, can execute arbitrary operating system commands with the privileges of the Node.js process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150239

### CVE-2026-150240 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-17T20:18:15.430
- Description: Tapflow @tapflowio/android-agent versions prior to 0.35.0 contain an OS command injection vulnerability in the Android agent's adb wrapper. Values received from the relay, including the bundleId of an app:clear-state action and the url of an open-url action, are validated only as generic strings and placed unquoted after adb shell in AdbWrapper.ts (pm clear and am start -d). adb joins these arguments with spaces and the device shell parses the line again, so shell metacharacters such as ; are interpreted. An authenticated dashboard or MCP client holding a device session, or a user with the builds:write scope who uploads an APK whose manifest declares a crafted package name, can execute arbitrary commands as the shell user on the connected Android device or emulator. The open-url path was fixed in 0.34.0 and the package name paths were fixed in 0.35.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150240

### CVE-2026-150241 — HIGH (CVSS: 8.2)

- Published: 2026-12-17T20:18:15.637
- Description: OpenWebRX+ versions 1.2.125 prior to 1.2.134 contain an incorrect authorization vulnerability in the remote push-to-talk (PTT) feature that allows unauthenticated listeners to key a connected transceiver without the magic key. Only the txcontrol WebSocket message checks the magic key before setting the rig_transmit property, while the dspcontrol and connectionproperties handlers in owrx/connection.py pass client-supplied parameters to DspManager.setProperties(), where rig_transmit is an accepted property wired to the rigctl T 1 command. In addition, RigControl.stop() in owrx/rigcontrol.py terminates rigctl without sending T 0, so a transmitter keyed by a client stays keyed after that client disconnects. On receivers where the administrator has enabled rig control and transmit, an unauthenticated remote attacker can cause the attached radio to transmit and remain transmitting.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150241

### CVE-2026-150242 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-17T20:18:15.837
- Description: OpenWebRX+ versions 1.2.116 prior to 1.2.134 contain a stored cross-site scripting vulnerability in the Meshtastic message panel. MeshtasticMessagePanel.formatAttr() and pushMessage() in htdocs/lib/MessagePanel.js insert node names and other fields decoded from received Meshtastic packets, including long_name, short_name, nickName, dstNickName, type, longName and comment, into the page as raw HTML. An attacker within radio range can transmit a Meshtastic packet whose node name contains HTML or script, which is decrypted with the default channel key and executes in the browser of every user viewing the Meshtastic panel of an OpenWebRX+ receiver that decodes it, without authentication.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150242

### CVE-2026-150292 — MEDIUM (CVSS: 6.2)

- Published: 2026-12-17T20:18:16.023
- Description: Use of non-canonical URL paths in the credential scope check in Strands Shell before 0.7.2 might allow an actor who can influence the URLs an agent requests to have a path-scoped credential attached to requests for other paths on the same origin, via a crafted request URL.



To remediate this issue, users should upgrade to version 0.7.2 or later. Applications that embed Strands Shell should update the bundled dependency and redeploy.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150292

### CVE-2026-150370 — MEDIUM (CVSS: 4.8)

- Published: 2026-12-17T20:18:16.213
- Description: Use of non-canonical URL paths in the URL allowlist check in Strands Shell before 0.7.2 might allow an actor who can influence the URLs an agent requests to reach paths outside a path-scoped allowlist entry on an allowed private destination, via a crafted request URL.



To remediate this issue, users should upgrade to version 0.7.2 or later. Applications that embed Strands Shell should update the bundled dependency and redeploy.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150370
