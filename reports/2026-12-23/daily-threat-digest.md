# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-23 20:03 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-128092 — HIGH (CVSS: 8.4)

- Published: 2026-12-16T21:21:23.310
- Description: In single-application-slot builds with MCUBOOT_VALIDATE_PRIMARY_SLOT_ONCE (CONFIG_BOOT_VALIDATE_SLOT0_ONCE), MCUboot caches a successful signature check in the primary slot trailer. If the magic is good and image_ok is set, boot_image_validate_once() skips bootutil_img_validate(). The serial recovery upload handler bs_upload() in boot/boot_serial/src/boot_serial.c stops an upload from writing the trailer magic, but it does not always clear the trailer before writing a new image to the primary slot.

On storage without explicit erase (CONFIG_MCUBOOT_STORAGE_WITHOUT_ERASE), boot_erase_region() does nothing, so the slot erase at the start of an upload leaves the trailer in place. With MCUBOOT_ERASE_PROGRESSIVELY on erasable flash, only the sectors covered by image data are erased, and since v2.3.0 single-slot builds no longer erase the trailer sector when the upload finishes. In both cases an unauthenticated serial recovery client can upload an arbitrary image smaller than the slot, and the magic and image_ok flags written when the previous, legitimately signed image was validated are left in place.

At the next boot, boot_image_validate_once() reads the stale marker and boots the unsigned image without checking its signature. This bypasses secure boot (image authenticity). It requires the non-default validate-once option together with serial recovery. The fix scrambles the trailer from boot_swap_info_off() to the end of the slot at the start of every upload.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128092

### CVE-2026-144191 — HIGH (CVSS: 8.7)

- Published: 2026-12-16T21:21:31.413
- Description: Joomla Extension - joomlatools.com - Unauthenticated file read across file containers in FILEman extension < 6.1.5 - The frontend permission check only excluded the thumbnail containers instead of restricting requests to the extension's own containers, allowing unauthenticated attackers to read files from other containers and from private folders of other users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144191

### CVE-2026-144192 — HIGH (CVSS: 8.4)

- Published: 2026-12-16T21:21:31.533
- Description: Joomla Extension - joomlatools.com - Missing authorization in copy, move, add and attachment actions in FILEman extension < 6.1.5 - Missing or incorrect permission checks for the copy, move and add actions and for attachments allowed unauthenticated attackers to copy, move and add files and to read attachments, and allowed authenticated users to add, edit or delete attachments.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144192

### CVE-2026-145524 — HIGH (CVSS: 8.4)

- Published: 2026-12-16T21:21:32.237
- Description: Joomla Extension - joomlatools.com - Stored XSS through uploaded HTML, XML and SWF files in FILEman extension < 6.1.5 - Uploaded HTML, XML and SWF files were allowed by default and served inline with their own content type, allowing users with upload permission to execute script code in the context of the site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145524

### CVE-2026-145525 — HIGH (CVSS: 7.0)

- Published: 2026-12-16T21:21:33.870
- Description: Joomla Extension - joomlatools.com - Exposure of Connect token in frontend folder views in FILEman extension < 6.1.5 - The Connect token of the image editor was included in frontend folder views, allowing users with create permission to read and overwrite images and to download arbitrary files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145525

### CVE-2026-145526 — HIGH (CVSS: 7.6)

- Published: 2026-12-16T21:21:33.990
- Description: Joomla Extension - joomlatools.com - Exposure of login token to third-party document viewer in file preview in FILEman extension < 6.1.5 - The file preview passed a login token of the current user in the URL sent to an external document viewer service, exposing a credential that could be used to sign in as that user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145526

### CVE-2026-145527 — LOW (CVSS: 2.3)

- Published: 2026-12-16T21:21:34.110
- Description: Joomla Extension - joomlatools.com - Authorization bypass through partial user folder name comparison in FILEman extension < 6.1.5 - User folders were matched by name prefix, allowing authenticated users to access the folder of another user whose username starts with their own username.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145527

### CVE-2026-145543 — HIGH (CVSS: 8.6)

- Published: 2026-12-16T21:21:34.217
- Description: Joomla Extension - joomlatools.com - Authenticated SQL injection in plugin toggle in LOGman extension < 6.1.5 - The administrator configuration controller built an SQL query on the extensions table from request data without a permission check, allowing backend users with manage permission to inject SQL.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145543

### CVE-2026-145544 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-16T21:21:34.327
- Description: Joomla Extension - joomlatools.com - Unauthenticated disclosure of logged content titles in linker endpoint in LOGman extension < 6.1.5 - The frontend linker endpoint lacked a permission check, allowing unauthenticated attackers to list the titles of logged content regardless of its access level.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145544

### CVE-2026-146474 — HIGH (CVSS: 7.5)

- Published: 2026-12-16T21:21:35.977
- Description: Joomla Extension - joomlatools.com - Authentication bypass through document permalink tokens in DOCman extension < 6.2.3 - Document permalink tokens were signed with the same key as framework login tokens and used the document alias as subject, allowing users with create permission to obtain a token that signs in as another user by creating a document whose alias matches that username.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146474

### CVE-2026-146475 — HIGH (CVSS: 7.0)

- Published: 2026-12-16T21:21:36.093
- Description: Joomla Extension - joomlatools.com - Exposure of Connect token in frontend forms in DOCman extension < 6.2.3 - The Connect token was included in frontend document and category forms and was accepted for reading and overwriting images, downloading arbitrary documents and submitting scan results that trigger a server-side request to a user-supplied URL.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146475

### CVE-2026-146778 — HIGH (CVSS: 8.2)

- Published: 2026-12-16T21:21:36.543
- Description: Joomla Extension - joomlatools.com - Missing authorization in multi-document download in DOCman extension < 6.2.3 - The multi-document download did not check the download permission for each requested document, allowing unauthenticated attackers to download restricted documents if multi-download is enabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146778

### CVE-2026-146779 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-16T21:21:36.660
- Description: Joomla Extension - joomlatools.com - Exposure of unpublished guest-submitted documents in DOCman extension < 6.2.3 - Guests were treated as owners of all guest-submitted documents, allowing unauthenticated attackers to download unpublished guest submissions.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146779

### CVE-2026-146784 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-16T21:21:36.777
- Description: Joomla Extension - joomlatools.com - Missing category restriction in document submit form in DOCman extension < 6.2.3 - The submit form accepted an arbitrary category from the request, allowing users with submit permission to add documents to categories they are not permitted to submit to.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146784

### CVE-2026-146785 — HIGH (CVSS: 8.4)

- Published: 2026-12-16T21:21:36.890
- Description: Joomla Extension - joomlatools.com - Stored XSS through uploaded HTML, XML and SVG files in DOCman extension < 6.2.3 - Uploaded HTML, XML and SVG files were served inline with their own content type, allowing users with upload permission to execute script code in the context of the site.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146785

### CVE-2026-146786 — HIGH (CVSS: 8.4)

- Published: 2026-12-16T21:21:37.010
- Description: Joomla Extension - joomlatools.com - Stored XSS in titles, author names and file extensions in DOCman extension < 6.2.3 - Category titles, document titles, author names and remote link extensions were output without escaping in administrator and frontend views.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146786

### CVE-2026-146787 — LOW (CVSS: 2.1)

- Published: 2026-12-16T21:21:37.120
- Description: Joomla Extension - joomlatools.com - Incorrect authorization in delete own documents in DOCman extension < 6.2.3 - The delete own permission was evaluated using the edit own setting, allowing users to delete their own documents although deleting own documents is not permitted.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146787

### CVE-2026-146788 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-16T21:21:37.250
- Description: Joomla Extension - joomlatools.com - Missing authorization in document version revert in DOCman extension < 6.2.3 - Reverting a document to a previous version lacked an edit permission check.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146788

### CVE-2026-146789 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-16T21:21:37.397
- Description: Joomla Extension - joomlatools.com - Unauthenticated path traversal in layout parameter in Joomlatools Framework < 6.1.5 - The layout validation was applied before the Joomla router restored the raw request value, allowing unauthenticated attackers on sites with search engine friendly URLs to load template files and HTML files outside of the intended layout directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146789

### CVE-2026-146790 — HIGH (CVSS: 7.5)

- Published: 2026-12-16T21:21:37.553
- Description: Joomla Extension - joomlatools.com - Stored XSS in activity stream, select list labels and locked by names in Joomlatools Framework < 6.1.5 - Names in the activity stream, select list labels and locked by information were output without escaping.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146790

### CVE-2026-146791 — HIGH (CVSS: 8.3)

- Published: 2026-12-16T21:21:37.673
- Description: Joomla Extension - extensionsforjoomla.com - Authentication bypass through predictable operator fingerprint cookie in Vik Booking extension 1.0.0-1.18.23 - The operator fingerprint cookie was derived from the operator id and email address only, allowing unauthenticated attackers who know the email address of an operator to sign in to the frontend operator area as that operator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146791

### CVE-2026-146792 — HIGH (CVSS: 8.3)

- Published: 2026-12-16T21:21:37.807
- Description: Joomla Extension - extensionsforjoomla.com - Takeover of existing customer records in frontend booking in Vik Booking extension 1.0.0-1.18.23 - The frontend booking process matched existing customers by email address and a partial name comparison, allowing unauthenticated attackers who know the email address of a customer to overwrite the customer record, link it to their own account and view the bookings of that customer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146792

### CVE-2026-146793 — HIGH (CVSS: 7.0)

- Published: 2026-12-16T21:21:37.933
- Description: Joomla Extension - extensionsforjoomla.com - CSRF in invoke_report task in Vik Booking extension 1.0.0-1.18.23 - The administrator invoke_report task lacked a CSRF token check and allowed calling arbitrary public methods of a report object with request arguments, allowing attackers to truncate arbitrary writable files through a forged request of an administrator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146793

### CVE-2026-146794 — HIGH (CVSS: 8.7)

- Published: 2026-12-16T21:21:38.060
- Description: Joomla Extension - extensionsforjoomla.com - Unauthenticated stored XSS in room day notes in Vik Booking extension 1.0.0-1.18.23 - The frontend add_roomdaynote task stored the note type without sanitization and without requiring an operator login, and the value was output in inline event handlers of administrator views.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146794

### CVE-2026-146795 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-16T21:21:38.180
- Description: Joomla Extension - extensionsforjoomla.com - Missing authorization in saveoperator task in Vik Booking extension 1.0.0-1.18.23 - The administrator saveoperator task did not check the create permission, allowing backend users without that permission to add operators.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146795

### CVE-2026-146796 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-16T21:21:38.303
- Description: Joomla Extension - extensionsforjoomla.com - Reflected XSS in order confirmation and price views in Vik Booking extension 1.0.0-1.18.23 - Keys of the split_stay request parameter and further request values were output without escaping in the oconfirm and showprc views.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146796

### CVE-2026-146797 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-16T21:21:38.427
- Description: Joomla Extension - extensionsforjoomla.com - External control of attachment path in guest chat in Vik Booking extension 1.0.0-1.18.23 - The guest chat send task built attachments from request data without path or file type checks, allowing arbitrary files of the site to be attached to the notification mail sent to the host or operator.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146797

### CVE-2026-146798 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-16T21:21:38.540
- Description: Joomla Extension - joomboost.com - Server-side request forgery and storage of non-font files in Easy Local Google Fonts plugin 1.0.0-6.0.1 - Font and style sheet URLs found in the page content were downloaded and stored without restricting the host and the file type, allowing text in a page to make the server request arbitrary addresses and save the responses in the cache folder.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146798

### CVE-2026-146799 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-16T21:21:38.660
- Description: Joomla Extension - joomboost.com - Missing authorization and open redirect in clear cache task in Easy Local Google Fonts plugin 1.0.0-6.0.1 - The clear cache task lacked authorization and CSRF token checks and did not validate its return URL, allowing unauthenticated attackers to empty the font cache and to redirect visitors to external sites.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146799

### CVE-2026-146800 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-16T21:21:38.783
- Description: Joomla Extension - joomboost.com - Missing SSL certificate validation for font downloads in Easy Local Google Fonts plugin 1.0.0-6.0.1 - Downloads of fonts and style sheets did not validate the SSL certificate of the remote server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146800

### CVE-2026-147463 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-16T21:21:40.360
- Description: Observable timing discrepancy in the login handling of the middleware (auth.login_ex) in TrueNAS 25.04.1 through 25.10.9 and in TrueNAS 27.0 before 27.1.0 allows remote attackers to determine whether a username exists via the time the server takes to reject a login attempt. A login for a name that does not exist was rejected at once, while a login for an existing user was rejected only after the failed-login delay.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147463

### CVE-2026-149391 — HIGH (CVSS: 7.5)

- Published: 2026-12-16T21:21:41.060
- Description: Missing Authentication for Critical Function Vulnerability in the SonicWall Email Security Capture ATP console allows a remote unauthenticated attacker to access sensitive information.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149391

### CVE-2026-149392 — HIGH (CVSS: 7.5)

- Published: 2026-12-16T21:21:41.227
- Description: Missing Authentication for Critical Function Vulnerability in the SonicWall Email Security Capture ATP console allows a remote unauthenticated attacker to modify Capture ATP sample verdicts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149392

### CVE-2026-149393 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-16T21:21:41.383
- Description: Generation of Error Message Containing Sensitive Information Vulnerability in the SonicWall Email Security Capture ATP console allows a remote unauthenticated attacker to obtain Capture ATP component version information and backend error details.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149393

### CVE-2026-149930 — HIGH (CVSS: 7.3)

- Published: 2026-12-16T21:21:41.813
- Description: Improper neutralization of special elements used in an OS command in the external alias argument handling in AWS CLI before 1.46.3 and 2.x before 2.39.2 on Windows might allow a context-dependent actor to execute arbitrary commands with the privileges of the local user via a crafted alias argument.



To remediate this issue, users should upgrade to AWS CLI version 2.39.2 or 1.46.3 or later.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-149930
