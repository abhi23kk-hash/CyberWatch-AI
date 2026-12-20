# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-20 18:41 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-150742 — LOW (CVSS: 2.1)

- Published: 2026-12-13T19:17:52.373
- Description: A vulnerability was identified in Shinobi-Systems Shinobi up to 2.0.0. This impacts an unknown function in the library libs/socketio.js of the component Socket.IO Live-Stream Subscription Handlers. The manipulation of the argument ID leads to missing authorization. The attack may be initiated remotely. The exploit is publicly available and might be used. The identifier of the patch is b5ad2a54eaa86d1a580e35224064a9379ebd6afc. It is recommended to apply a patch to fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150742

### CVE-2026-150743 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-13T19:17:52.630
- Description: A security flaw has been discovered in Artifex MuJS up to 1.3.11. Affected is the function itflatten of the file jsproperty.c. The manipulation results in uncontrolled recursion. The attack may be launched remotely. The patch is identified as e9090f1829b31d4d89ea2536a67ac39cf31dba68. Applying a patch is advised to resolve this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150743

### CVE-2026-150744 — LOW (CVSS: 2.0)

- Published: 2026-12-13T19:17:52.907
- Description: A weakness has been identified in verot class.upload.php up to 1.1.2/2.1.6. Affected by this vulnerability is the function init of the file src/class.upload.php of the component SVG Handler. This manipulation causes cross site scripting. Remote exploitation of the attack is possible. The exploit has been made available to the public and could be used for attacks. Upgrading to version 1.1.3 and 2.1.7 addresses this issue. Patch name: b26bbd54114537bc21671fe570cc4077b086c483. Upgrading the affected component is recommended.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150744

### CVE-2026-150745 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T19:17:53.163
- Description: A security vulnerability has been detected in hua1995116 webchat up to 2.2.0. Affected by this issue is some unknown functionality of the file config/jwt.js of the component JWT Authentication. Such manipulation leads to use of hard-coded cryptographic key . The attack can be executed remotely. The exploit has been disclosed publicly and may be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150745

### CVE-2026-151096 — HIGH (CVSS: 8.7)

- Published: 2026-12-13T19:17:53.570
- Description: MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a CRLF injection vulnerability that allows authenticated client accounts to execute operating system commands via unfiltered voicemail display names. Attackers can embed CRLF characters in their account firstname or lastname, which AsteriskAccess::generateSipPeers() writes into voicemail_magnus.conf, adding an externnotify command that runs through /bin/sh as the asterisk user when voicemail is left.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151096

### CVE-2026-151097 — HIGH (CVSS: 8.7)

- Published: 2026-12-13T19:17:53.760
- Description: MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a missing authorization vulnerability in the DID Destination module that allows authenticated client accounts to inject Asterisk dialplan by setting the free-text context field. Attackers can store dialplan calling System() in extensions_magnus_did.conf and call their own DID to execute operating system commands as the asterisk user and read database credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151097

### CVE-2026-150746 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T20:17:40.320
- Description: A vulnerability was detected in itsourcecode Laundry Management System 1.0. This affects an unknown part of the file /manage_inv.php. Performing a manipulation of the argument ID results in sql injection. The attack is possible to be carried out remotely. The exploit is now public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150746

### CVE-2026-150747 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-13T20:17:41.497
- Description: A vulnerability has been found in pyrogram 2.0.106. This issue affects the function download_media of the file pyrogram/methods/messages/download_media.py of the component methods/messages/download_media. The manipulation of the argument file_name leads to path traversal. It is possible to initiate the attack remotely. This vulnerability only affects products that are no longer supported by the maintainer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150747

### CVE-2026-150748 — LOW (CVSS: 2.1)

- Published: 2026-12-13T20:17:41.810
- Description: A vulnerability was found in zhangbw409 library_manager_system f6c9d9c96bf5d2a32ef741daeaa29d80e6db166b/56514767a5207caf5e04c2cea379dfaa8cb5f00b. Impacted is the function updateAdmin of the file src/main/java/com/zbw/controller/AdminController.java. The manipulation results in cross-site request forgery. It is possible to launch the attack remotely. The exploit has been made public and could be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150748

### CVE-2026-150749 — LOW (CVSS: 2.1)

- Published: 2026-12-13T20:17:42.070
- Description: A vulnerability was determined in zhangbw409 library_manager_system f6c9d9c96bf5d2a32ef741daeaa29d80e6db166b/56514767a5207caf5e04c2cea379dfaa8cb5f00b. The affected element is the function findAllBookCategory of the file src/main/resources/static/scripts/admin/showBooks.js of the component Admin Book Category Management. This manipulation of the argument categoryName causes cross site scripting. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150749

### CVE-2026-150750 — LOW (CVSS: 2.1)

- Published: 2026-12-13T21:17:41.013
- Description: A vulnerability was identified in zhangbw409 library_manager_system f6c9d9c96bf5d2a32ef741daeaa29d80e6db166b/56514767a5207caf5e04c2cea379dfaa8cb5f00b. The impacted element is the function adminLogin of the file src/main/java/com/zbw/controller/AdminController.java. Such manipulation leads to session fixiation. The attack can be launched remotely. The exploit is publicly available and might be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150750

### CVE-2026-150751 — LOW (CVSS: 2.1)

- Published: 2026-12-13T21:17:41.273
- Description: A security flaw has been discovered in 2017YANR02 CubeRoot up to a6d0a81e16cbbd27b1b2def8390b2eec2b0fe412. This affects the function signSocialState of the file core/apps/api/src/utils/social_login.ts of the component Social OAuth Account Linking. Performing a manipulation of the argument state results in cross-site request forgery. The attack may be initiated remotely. The exploit has been released to the public and may be used for attacks. The patch is named c0ca3a01cbd6977c53d13c66054fe2e725d66d79. It is suggested to install a patch to address this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150751

### CVE-2026-150753 — LOW (CVSS: 2.0)

- Published: 2026-12-13T21:17:41.553
- Description: A weakness has been identified in Youseries UReport up to 2.2.9. This impacts the function buildStyle of the file ureport2-core/src/main/java/com/bstek/ureport/definition/ReportDefinition.java. Executing a manipulation of the argument font-family can lead to cross site scripting. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150753

### CVE-2026-150754 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-13T21:17:41.837
- Description: A security vulnerability has been detected in HumHub cfiles up to 0.19.2. Affected is an unknown function of the file views/move/directory_tree_item.php of the component Files Move Dialog. The manipulation of the argument Title leads to cross site scripting. Remote exploitation of the attack is possible. Upgrading to version 0.19.3 is able to address this issue. The identifier of the patch is 123cc41397a97c91b9aefcceb42b0490b1dd37aa. It is advisable to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150754

### CVE-2026-150755 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T22:17:43.010
- Description: A vulnerability was detected in aligungr UERANSIM 3.3.0/3.4.0. Affected by this vulnerability is the function extractSliceInfoAndModifyPdu of the file src/gnb/ngap/nas.cpp. The manipulation results in uncaught exception. The attack can be executed remotely. The exploit is now public and may be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150755

### CVE-2026-150756 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-13T22:17:43.270
- Description: A flaw has been found in ggml-org whisper.cpp up to 1.9.6. Affected by this issue is the function whisper_encode_internal of the file src/whisper.cpp of the component whisper-server. This manipulation of the argument offset_t causes out-of-bounds read. The attack is possible to be carried out remotely. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150756

### CVE-2026-150757 — LOW (CVSS: 2.1)

- Published: 2026-12-13T22:17:43.530
- Description: A vulnerability has been found in Ali Irani Auto Upload Images up to 3.4.1. This affects the function isHostSafe of the file src/ImageUploader.php. Such manipulation leads to server-side request forgery. The attack may be performed from remote. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150757

### CVE-2026-150767 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T22:17:43.780
- Description: A vulnerability was found in C4illin ConvertX up to 0.20.0. This vulnerability affects unknown code of the file src/services/user.ts. Performing a manipulation results in hard-coded credentials. It is possible to initiate the attack remotely. The exploit has been made public and could be used. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150767

### CVE-2026-150768 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T23:18:10.993
- Description: A vulnerability was determined in Aklivity Zilla 2.6.0/2.7.1/2.8.4. This issue affects the function enterQualified_name of the file incubator/binding-pgsql/src/main/java/io/aklivity/zilla/runtime/binding/pgsql/parser/listener/SqlCreateZtableTopicListener.java of the component binding-risingwave. Executing a manipulation can lead to sql injection. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150768

### CVE-2026-150769 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T23:18:11.243
- Description: A vulnerability was identified in samanhappy MCPHub up to 1.3.1. Impacted is the function resolveBetterAuthUser of the file src/services/betterAuthSession.ts of the component Better Auth SSO Session Resolution. The manipulation leads to improper authentication. The attack can be initiated remotely. The exploit is publicly available and might be used. Upgrading to version 1.3.2 is recommended to address this issue. The identifier of the patch is 318ae22b5e2fe6125807bc784743eacdd36a0de8. Upgrading the affected component is advised.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150769

### CVE-2026-150770 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T23:18:11.520
- Description: A security flaw has been discovered in EKKOLearnAI ekko-studio up to 0.8.41. The affected element is the function bootstrapDefaultSuperAdmin of the file packages/server/src/modules/studio/repositories/users-store.ts of the component Studio Authentication. The manipulation results in hard-coded credentials. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150770

### CVE-2026-150771 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-13T23:18:11.790
- Description: A weakness has been identified in whiteguo233 OpenBiliClaw up to 0.3.228. The impacted element is the function bilibili_auth_export of the file src/openbiliclaw/api/app.py of the component API. This manipulation causes missing authentication. The attack may be initiated remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 0.3.229 is sufficient to resolve this issue. Patch name: be26764283f00ee928b84fd70e1dcb98615b19f2. You should upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-150771

### CVE-2026-151084 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-13T23:18:12.040
- Description: Image::ExifTool versions from 13.20 before 13.68 for Perl evaluate Perl code from a JSON object in image metadata when copying tags.

Image::ExifTool reads and writes meta information.

GetValue treats a hash value of any tag with a ValueConv as the tags a Composite tag requires, and calls itself on each entry. An entry that is itself a hash is taken as tag information, and its ValueConv string is passed to eval. With the Struct option set, the JSON reader stores a JSON object as such a hash, and the AdjustmentsSettingsStatisticsLightMap tag has a ValueConv. A JPEG can carry the JSON in EXIF tag 0x9999 (XiaomiSettings).

SetNewValuesFromFile, which serves exiftool -tagsFromFile and tag redirections, enables Struct by default.

An attacker who supplies an image or JSON file can run arbitrary Perl code as the user who copies its tags or reads it with the Struct option.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151084

### CVE-2026-124547 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:47.153
- Description: Date::Parse versions before 2.37 for Perl take quadratic time to strip nested parenthesised comments in str2time and strptime.

Date::Parse parses date strings into time values.

Comments are stripped one innermost parenthesised group at a time, each time rescanning from the start of the string. A run of nested opening parentheses followed by as many closing ones is rescanned once per level, so the time grows with the square of the nesting depth. Nothing limits the length of the date string. The Date::Language parsers are built from the same code.

An attacker who can supply a date string can exhaust CPU.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124547

### CVE-2026-124548 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:47.280
- Description: Date::Parse versions before 2.37 for Perl take quadratic time to parse a number followed by a long run of whitespace in str2time and strptime.

Date::Parse parses date strings into time values.

The regex that matches a day before a month name has two \s* quantifiers separated only by an optional ordinal suffix such as "st" or "th". When a number is followed by a long run of whitespace and no month name, the regex engine tries every split of the run between the two quantifiers before failing, so the time grows with the square of the run's length. Nothing limits the length of the date string. The Date::Language parsers are built from the same code.

An attacker who can supply a date string can exhaust CPU.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124548

### CVE-2026-129847 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-14T00:17:47.387
- Description: Mail::DKIM2 versions from 0.22 before 0.35 for Perl allow a signed message to be altered without breaking its signature by adding a header line that is not a header field.

Mail::DKIM2 signs and verifies email with DKIM2.

The header parser drops a line in the header section that does not parse as a field, such as a line with no colon, without hashing or reporting it. Other mail parsers still read such a line, for example as part of the previous field's value.

An attacker who can modify a message in transit can change what a recipient reads in a signed field, such as Subject, while verification still passes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129847

### CVE-2026-129848 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:47.497
- Description: Mail::DKIM2 versions from 0.20 before 0.35 for Perl allow CPU exhaustion via long runs of white space inside DKIM2 tag values in split_tag_list.

Mail::DKIM2 signs and verifies email with DKIM2.

The tag-list parser trims a value's trailing white space with a regular expression that takes quadratic time in a run of white space inside the value. The run can be built from folded lines, so no single line is long. The verifier parses DKIM2-Signature and Message-Instance fields while it reads the header section, before any signature or key check.

Any sender can make verification of one message take minutes of CPU time.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129848

### CVE-2026-129849 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:47.607
- Description: Mail::DKIM2::Validate versions from 0.18 before 0.35 for Perl allow CPU exhaustion via many DKIM2-Signature fields in report.

Mail::DKIM2::Validate builds a per-level report of a message's DKIM2 signature chain for display in a validator.

report walks the chain one level for each i= value it finds on a DKIM2-Signature field, and parses the whole message again at every level. It does not apply the 32-level chain limit, so it walks messages the verifier has already rejected for exceeding it.

A remote attacker who can submit a message to report can consume minutes of CPU time with one request.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129849

### CVE-2026-149260 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:47.717
- Description: ClearPress::authenticator::db versions before 2026.12.13 for Perl store passwords as unsalted single-iteration digests, SHA-1 by default.

ClearPress is a web application framework.

Every password scheme supported by ClearPress::authenticator::db is one call to a fast digest (MD5, SHA-1, SHA-2 or the MySQL PASSWORD functions) over the password alone. None takes a salt or an iteration count, and no adaptive scheme is available to select instead.

An attacker who obtains the password table can recover passwords with precomputed tables or fast brute force, and users who share a password have the same stored hash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149260

### CVE-2026-149261 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-14T00:17:47.837
- Description: ClearPress::authenticator::session versions before 2026.12.13 for Perl use a hard-coded default session key, allowing forged session cookies.

ClearPress is a web application framework.

Session tokens are encrypted with a key the application may supply. When it does not, key() returns the constant "topsecretkey" from the published source. ClearPress::authdecor creates the session authenticator without a key and takes the username from whatever its session cookie decrypts to.

A remote attacker can forge a session cookie for any username and be authenticated as that user, in applications that use ClearPress::authdecor or create the session authenticator without a key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149261

### CVE-2026-149263 — HIGH (CVSS: 8.1)

- Published: 2026-12-14T00:17:47.940
- Description: ClearPress::authenticator::session versions before 2026.12.13 for Perl do not authenticate session tokens, allowing a user to change the username in their own token.

ClearPress is a web application framework.

A session token is the CBC-mode encryption of a YAML dump of the user's details, and decode_token decrypts and parses it with no integrity check. The login script shipped with ClearPress puts the username and password in the token, so a user knows the plaintext of their own token. Appending ciphertext blocks that decrypt to a second username line makes the parser return that username instead. Only the last appended block decrypts to chosen text, which limits the new username to a few characters, such as root.

An authenticated user can become another user without knowing the session key, even when the application sets its own.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149263

### CVE-2026-149264 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:48.057
- Description: ClearPress::controller versions before 2026.12.13 for Perl skip request cleanup when a request is rejected, leaking a database handle per request under mod_perl2.

ClearPress is a web application framework.

When process_request rejects a request, handler calls handle_error, which runs process_request again outside an eval. The second failure propagates out of handler before the session is saved and before the util object's cleanup runs. Under mod_perl2, ClearPress::util keeps each request's util object, with the database handle the controller opened, in a process-wide table that only cleanup removes. Any rejected request triggers this without authentication, for example a method that does not match the aspect.

A remote attacker can exhaust database connections, file descriptors and worker memory by repeating rejected requests. Under CGI the process exits without a response.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149264

### CVE-2026-149265 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:48.160
- Description: ClearPress versions before 2026.12.13 for Perl generate a standalone server that allows path traversal by removing "../" from the request path in a single pass.

ClearPress is a web application framework.

The clearpress script writes a standalone development server into each application it creates. The server maps the request path under htdocs and removes "../" with one substitution, so "....//" becomes "../", and serves the result if it is a regular file. It listens on all interfaces. The GrandKids example in the distribution has the same code.

A remote attacker can read files outside htdocs that the server user can read, such as the application's data/config.ini with its database credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149265

### CVE-2026-149266 — HIGH (CVSS: 7.5)

- Published: 2026-12-14T00:17:48.267
- Description: ClearPress::controller versions before 2026.12.13 for Perl interpolate the first URL path segment into a regular expression unescaped, allowing denial of service in process_request.

ClearPress is a web application framework.

process_request takes the entity name from the first segment of the request path and matches the path against a regular expression built from that name without \Q. The client therefore supplies the pattern: one with catastrophic backtracking holds the match, and an invalid one makes it die. This happens for every request, before view lookup or authentication.

A remote attacker can occupy every worker for as long as they choose with a few short requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149266

### CVE-2026-149267 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-14T00:17:48.367
- Description: ClearPress versions before 2026.12.13 for Perl allow cross-site scripting via a percent-encoded id in the URL path.

ClearPress is a web application framework.

ClearPress::controller::process_request checks the id path segment against a character class that admits "%", and percent-decodes it afterwards, so any character can be written as %XX. The templates generated by the clearpress script print the id without an HTML filter, in links, the edit form action and a script string. A missing record does not stop the page from rendering.

A remote attacker can run script in the application's origin for anyone who follows a crafted link, with the id double-encoded so that it survives the web server's own decoding.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149267
