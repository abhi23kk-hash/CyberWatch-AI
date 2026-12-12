# Critical Vulnerability Watch

Generated: 2026-12-12 19:55 UTC
Records included: 53

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-107442 — HIGH (CVSS: 7.5)

- Published: 2026-12-05T23:18:27.367
- Description: Crypt::OpenPGP versions before 1.22 for Perl allow memory exhaustion via unbounded inflation of compressed data packets in decompress.

A compressed data packet is inflated in a single Compress::Zlib call with no limit on the output size, and the whole output is held in memory before any packet in it is parsed. Both handle and verify inflate a leading compressed packet before any signature is checked. After decryption, decrypt inflates one too, and with public-key encryption anyone holding the recipient's public key can produce a message that decrypts.

A remote attacker who supplies a message to handle, verify or decrypt can exhaust the process's memory with a small packet.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-107442

### CVE-2026-125429 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-05T23:18:30.630
- Description: Crypt::OpenPGP versions before 1.22 for Perl accept any signature type as a document signature in verify.

The signature packet's type is read only to decide whether the data is canonicalised as text and is never checked against the document signature types. The digest covers the supplied data followed by the signature's own trailer, so a user ID certification, subkey binding, direct key or revocation signature verifies over a document consisting of the key and user ID material it covers.

An attacker holding any signature a key has issued, such as the self-certification on a published key, can pair it with that document, and verify reports a valid signature by the key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125429

### CVE-2026-134622 — HIGH (CVSS: 7.5)

- Published: 2026-12-05T23:18:32.120
- Description: Crypt::OpenPGP versions before 1.22 for Perl let a key with a colliding short key ID stand in for the intended key in encrypt and verify.

find_keyblock_by_keyid matches a key when the trailing bytes of its key ID equal the ID given, however short. key_by_id falls back to the last 4 bytes when the full 8-byte key ID has no match. The key server lookup cuts the key ID to its last 4 bytes before querying and takes the first key returned. No lookup compares a fingerprint.

encrypt treats a Recipients entry of 8 hex digits as a 4-byte key ID and encrypts to every key in the keyring whose ID ends in those bytes. verify fetches the signer's key from the key server by its last 4 bytes when AutoKeyRetrieve is set and the keyring has no match.

An attacker who places a key with a colliding 32-bit key ID in the keyring or on the key server in use gets a copy of each message encrypted to the short ID, and has signatures made with that key reported valid under a user ID of their choosing.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134622

### CVE-2026-134727 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-05T23:18:32.223
- Description: Crypt::OpenPGP versions before 1.22 for Perl decrypt messages that carry no modification detection code, so changes an attacker makes to the ciphertext alter the plaintext undetected.

Whether the plaintext is checked against a modification detection code is decided by the type of the encrypted data packet in the message. A Symmetrically Encrypted Data packet carries none, and decrypt, and handle which calls it, accept one with no option to require the code. encrypt produces this packet type unless MDC is set.

An attacker who can alter a message before it is decrypted can flip chosen bits of the plaintext, as the data is encrypted in CFB mode, and the caller gets the changed plaintext with no error.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134727

### CVE-2026-134728 — HIGH (CVSS: 7.5)

- Published: 2026-12-05T23:18:32.333
- Description: Crypt::OpenPGP versions before 1.22 for Perl use a subkey without checking its binding signature, so a signature by a subkey added to a key block verifies as the key's owner.

A key block takes every subkey packet that follows its primary key as one of its keys. A subkey is tied to the primary key by a binding signature the primary key makes over both, and nothing checks for one. key_by_id, signing_key and encrypting_key return such a subkey, and find_keyblock_by_keyid matches a key block through it.

An attacker who can change a keyring file or a key server's response can add a subkey of their own to another key block. A message signed with it then verifies as signed by that key's owner, and a message encrypted to the owner can go to the attacker's subkey when the primary key cannot encrypt.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134728

### CVE-2026-134725 — HIGH (CVSS: 7.5)

- Published: 2026-12-06T00:17:23.643
- Description: Crypt::OpenPGP versions before 1.22 for Perl die on malformed messages in verify and decrypt instead of returning an error.

verify and decrypt, and handle which calls them, use packets from the message and from the decrypted content as the expected kind without checking what they are. A signature with no issuer subpacket, a one-pass signature packet with no signature after it, a message or decrypted content with no data packet where one is expected, a session key packet with an unsupported or mismatched algorithm, and a signature that names a key that cannot sign each make Perl die rather than return an error. These are reached before any cryptographic check, or with no more than the recipient's public key.

The documented contract is to return undef and set errstr, so a remote attacker who supplies such a message ends a process that calls verify, decrypt or handle without eval.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134725

### CVE-2026-134729 — HIGH (CVSS: 7.5)

- Published: 2026-12-06T00:17:24.633
- Description: Crypt::OpenPGP versions before 1.22 for Perl accept a signature over text to which trailing whitespace has been added, as verify tries the hash with and without it.

For a text signature, verify hashes the data twice, with and without whitespace at the end of each line removed, and accepts the signature if either hash matches. Whether the data is hashed as text follows the mode of the literal data packet, which the signature does not cover, rather than the signature type. A binary signature over data that text canonicalisation leaves unchanged therefore accepts the same addition once the packet is marked as text.

An attacker who can alter a signed message can add whitespace at the end of any line, and verify still reports the signature valid.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134729

### CVE-2026-134760 — HIGH (CVSS: 7.5)

- Published: 2026-12-06T00:17:24.743
- Description: Crypt::OpenPGP versions before 1.22 for Perl report a valid signature for data the signer did not sign when the input to verify carries a signed message of its own.

verify, and handle which calls it, hash the data carried next to the signature whenever the input has any. Data or Files given with a signature that is not detached are ignored in favour of the data inside the signed message. When the signature block of a clear-signed message holds a whole signed message or a compressed packet, the packets in the block are verified and the displayed text is ignored. Message parsing looks for armour anywhere in the input, including in decompressed data, so armoured text inside a binary packet is parsed and verified in place of the packets around it.

An attacker who supplies the signature input and holds any signed message from a key the verifier trusts can have an arbitrary file or arbitrary displayed text reported as signed by that key.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134760

### CVE-2026-134869 — HIGH (CVSS: 7.5)

- Published: 2026-12-06T00:17:24.853
- Description: Crypt::OpenPGP versions before 1.22 for Perl exit pgplet --decrypt with status 0 and no warning when the signature on a signed and encrypted message cannot be verified.

pgplet --decrypt prints the text decrypt returns, which it does whether or not the signature on it is good. The warning for a signature that could not be verified compares errstr, which ends in a newline, against a bare string, so it never fires. A signature that verifies as bad is reported, but with exit status 0, the same as a good one. pgplet run on the file with no command refuses a message whose signature cannot be verified.

An attacker with the recipient's public key and any signed message from the claimed sender can alter the signed text and encrypt it to the recipient, and pgplet --decrypt prints it with nothing to tell it from text that was never signed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-134869

### CVE-2026-137701 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-06T00:17:24.963
- Description: Crypt::OpenPGP versions before 1.22 for Perl report a user ID as the signer without checking its self-certification, so a rewritten user ID names the signer of a genuine signature.

A key block's primary user ID is the first user ID packet in the block, whatever it says. A user ID is tied to the key by a certification signature the primary key makes over both, and nothing checks for one. verify returns the primary user ID as its result for a good signature, and sign, encrypt and decrypt attach it to the key as its owner.

An attacker who can change a keyring file or supply a key block for import can rewrite a key's user ID without touching key material, and a genuine signature by that key then verifies with the attacker's text returned as the signer.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137701

### CVE-2026-145578 — HIGH (CVSS: 8.9)

- Published: 2026-12-06T01:18:09.620
- Description: Dockhand from 1.0.18 before 1.0.50 contains a command injection vulnerability that allows non-administrator users to execute shell commands by crafting Docker network names evaluated by the self-update helper. In the Enterprise edition, users granted networks:create and networks:connect can attach a malicious network to the Dockhand container, executing commands with Docker socket access when an administrator runs self-update.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145578

### CVE-2026-145581 — HIGH (CVSS: 8.7)

- Published: 2026-12-06T01:18:10.153
- Description: Dockhand before 1.0.43 contains a missing authorization vulnerability in the server.js WebSocket terminal handler that allows low-privilege users to bypass the containers:exec permission check. Attackers with any environment role can open a WebSocket upgrade to /api/containers/{id}/exec with user=root to obtain an interactive root shell inside containers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145581

### CVE-2026-145582 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:10.353
- Description: Crawl4AI before 0.9.6 contains a denial of service vulnerability that allows authenticated API clients to exhaust browser page permits by setting an unbounded screenshot_wait_for value. Attackers can send 40 POST /screenshot requests with huge wait times to block all crawls, screenshots, and PDFs for days while health checks pass.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145582

### CVE-2026-145584 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:10.747
- Description: Crawl4AI before 0.9.6 contains a denial of service vulnerability that allows authenticated API clients to stall the Docker server by setting fetch_ssl_certificate in crawl requests. SSLCertificate.from_url() runs blocking socket and TLS handshake calls on the single asyncio event loop, so crawls targeting unresponsive hosts freeze all requests, including health checks, for about 10 seconds each.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145584

### CVE-2026-145585 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:10.977
- Description: Crawl4AI before 0.9.6 contains a denial of service vulnerability in the Docker API server's BodySizeLimitMiddleware, which only enforces limits.max_body_bytes against the Content-Length header. Authenticated attackers can send oversized bodies with chunked transfer encoding to endpoints like POST /crawl, exhausting memory and stopping the single-worker API.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145585

### CVE-2026-145587 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:11.453
- Description: Crawl4AI before 0.9.6 contains an uncontrolled resource consumption vulnerability in AsyncUrlSeeder and DomainMapper that allows hostile sites to exhaust memory through unbounded sitemap index following. Attackers can serve self-referencing sitemap indexes or gzip bombs to seeding jobs, causing endless fetching, unbounded decompression, and process hangs or crashes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145587

### CVE-2026-145588 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:11.647
- Description: Crawl4AI Docker server before 0.9.6 contains a memory exhaustion vulnerability that allows authenticated API clients to crash workers by passing unchecked DefaultMarkdownGenerator options to html2text. Attackers can set the internal blockquote counter to a huge value via /crawl, /crawl/stream, /crawl/job, or the MCP crawl tool to repeatedly kill workers and deny service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145588

### CVE-2026-145589 — HIGH (CVSS: 7.7)

- Published: 2026-12-06T01:18:11.837
- Description: Crawl4AI before 0.9.6 declares a brotli>=1.1.0 dependency that permits, and its Docker image ships, brotli versions affected by CVE-2026-111497, an out-of-bounds write in the Brotli decoder. A malicious web server that Crawl4AI crawls can return a crafted Content-Encoding: br response that aiohttp decodes with the vulnerable brotli package, corrupting memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145589

### CVE-2026-145590 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:12.033
- Description: Crawl4AI before 0.9.6 contains a ReDoS gate bypass in _has_regex_field() in crawl4ai/async_configs.py, which rejects only the plain string "regex" and not list-form field types in JSON CSS, XPath and lxml extraction schemas. Authenticated API clients can send a field type of ["text", "regex"] with a catastrophic-backtracking pattern to stall the server, including /health.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145590

### CVE-2026-145593 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:12.637
- Description: WWBN AVideo before 29.9.0 contains a missing authorization vulnerability in playlist management that allows registered users to access restricted video content without playback permission. Attackers can add protected videos to playlists to retrieve media metadata for videos restricted by user group or video password.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145593

### CVE-2026-145600 — HIGH (CVSS: 8.8)

- Published: 2026-12-06T01:18:14.013
- Description: SiYuan before 3.8.12 contains an OAuth mix-up vulnerability in the MCP OAuth callback route that accepts state-valid authorization responses lacking the iss parameter despite metadata advertising issuer-response support. Malicious MCP operators can cross-wire authorization-server metadata so the honest issuer's code and PKCE verifier are sent to an attacker-controlled token endpoint, potentially obtaining tokens for user-approved scopes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145600

### CVE-2026-145601 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:14.220
- Description: SiYuan before 3.8.12 contains a missing authorization vulnerability that allows authenticated Reader users to read indexed asset content from publish-disabled documents through nested Attribute View rollups. Attackers can send the asset path to /api/search/getAssetContentByPath because recursive Relation and Rollup traversal skips publish filtering, disclosing private attachment content.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145601

### CVE-2026-145602 — HIGH (CVSS: 7.7)

- Published: 2026-12-06T01:18:14.450
- Description: SiYuan from 3.8.10 before 3.8.12 contains a DOM-based cross-site scripting vulnerability in AgentSessionPanel.ts, where model-generated session titles are inserted into an aria-label without escaping double quotes. Attackers can use prompt injection in a document to make the model return a title carrying an event handler, executing script and, on desktop, OS-level code via Node.js when the user hovers the session row.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145602

### CVE-2026-145603 — HIGH (CVSS: 8.2)

- Published: 2026-12-06T01:18:14.650
- Description: Guzzle before 7.16.5 and 8.5.4 contains a proxy bypass vulnerability in its built-in cURL handlers, which pass malformed proxy URLs to libcurl unvalidated. Proxy URLs with percent-encoded control characters, multiple @ signs, or empty hosts make certain libcurl releases silently drop the proxy, sending requests directly or to another host and evading proxy filtering and logging.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145603

### CVE-2026-145605 — HIGH (CVSS: 7.6)

- Published: 2026-12-06T01:18:14.823
- Description: Adminer before 6.3.1 contains a remote code execution vulnerability that allows authenticated users to create arbitrary files by passing a file: URI database name that satisfies the check_sqlite_name() suffix check. Attackers can force the PDO_SQLite backend, create a .php file in the web root, and write PHP code via CREATE TABLE to execute commands as the web server user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145605

### CVE-2026-145606 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-06T01:18:15.000
- Description: Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates plaintext, unverified swap, home, srv, var, and var/tmp partitions found on the root disk. A malicious host can append such partitions to inject filesystem content into the guest, or add swap and induce memory pressure to read guest memory, including workload secrets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145606

### CVE-2026-145607 — HIGH (CVSS: 8.5)

- Published: 2026-12-06T01:18:15.203
- Description: MONAI before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleAlgo.get_score() that evaluates the ckpt_path value from configs/hyper_parameters.yaml with Python eval(). Attackers can supply a crafted work directory whose ckpt_path begins with '$', executing Python code when import_bundle_algo_history() or AutoRunner reads its score.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145607

### CVE-2026-145608 — HIGH (CVSS: 8.5)

- Published: 2026-12-06T01:18:15.397
- Description: MONAI from 1.0.0 before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleGen that allows attackers to execute arbitrary Python code by supplying a crafted algos dict parsed through ConfigParser. Attackers can place $-prefixed expressions or malicious _target_ directives in an input.yaml consumed by AutoRunner, or pass them to the BundleGen API or CLI, to run code via eval() or pydoc.locate() in the MONAI process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145608

### CVE-2026-145609 — HIGH (CVSS: 7.2)

- Published: 2026-12-06T01:18:15.590
- Description: MONAI before 1.6.2 contains an unsafe class loading vulnerability in nnunet_bundle.py that allows attackers to invoke arbitrary callables via an attacker-controlled plans.json network_class_name. Attackers can distribute a malicious nnUNet bundle whose class name is resolved by pydoc.locate, overwriting arbitrary files and potentially achieving code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145609

### CVE-2026-145610 — HIGH (CVSS: 8.5)

- Published: 2026-12-06T01:18:15.793
- Description: MONAI before 1.6.2 contains a code injection vulnerability in monai.auto3dseg.utils.algo_from_json(), which copies _state_.template_path from an algo JSON file into a ConfigParser that evaluates '$' expressions with eval(). Attackers can supply a crafted algo_object.json with a legitimate BundleAlgo _target_ to bypass the Algo subclass check and execute arbitrary Python code when it is loaded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145610

### CVE-2026-145611 — HIGH (CVSS: 8.7)

- Published: 2026-12-06T01:18:16.000
- Description: MONAI before 1.6.2 contains a path traversal vulnerability in BundleAlgo.export_to_disk() that fails to verify that a caller-supplied algo_name stays under output_path. Attackers who control algo_name, or an algos mapping key passed to BundleGen, can supply '../' sequences or absolute paths to recursively delete directories and copy template files outside the output directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145611

### CVE-2026-145613 — HIGH (CVSS: 7.3)

- Published: 2026-12-06T01:18:16.400
- Description: MONAI from 1.0.0 before 1.6.2 contains an OS command injection vulnerability in Auto3DSeg AutoRunner that allows attackers to execute commands via the work_dir field. Attackers can supply a YAML configuration with shell metacharacters in work_dir, which NNI runs through a shell-interpreted trialCommand, executing commands as the pipeline user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145613

### CVE-2026-145614 — HIGH (CVSS: 8.7)

- Published: 2026-12-06T01:18:16.593
- Description: MONAI before 1.6.2 contains an arbitrary code execution vulnerability in monai.apps.mmars.load_from_mmar(), which imports and instantiates any callable named by the path and args fields of an untrusted checkpoint's train_conf data without restriction. Attackers can supply a malicious MMAR checkpoint specifying subprocess.Popen with arbitrary arguments, executing commands when it is loaded despite torch.load weights_only=True.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145614

### CVE-2026-145617 — HIGH (CVSS: 8.3)

- Published: 2026-12-06T01:18:17.183
- Description: Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability in BulkUsersController::destroy() that allows company-scoped users to delete other companies' accessory checkout rows and pending acceptances. Attackers with users.update and accessories.checkin permissions can POST a floater user to /users/bulksave under FMCS floater mode to silently remove cross-tenant records without audit logging.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145617

### CVE-2026-145618 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:17.377
- Description: Snipe-IT before 8.8.0 contains an authorization flaw in BulkUsersController::destroy that allows authenticated users to forge cross-tenant audit entries via unscoped pivot table queries. Company-A users with users.edit and checkin permissions can POST a company-B user id to /users/bulksave, writing fake 'checkin from' entries into company B's audit log.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145618

### CVE-2026-145620 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-06T01:18:17.767
- Description: Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded once but parsed twice, via the gallery lightbox anchor's data-footer attribute and the ekko-lightbox modal footer. Authenticated users with a {resource}.files permission can store a crafted note that executes JavaScript in an administrator's session when the file is opened in the gallery lightbox.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145620

### CVE-2026-145627 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-06T01:18:19.123
- Description: Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS sanitizer by using CSS-escaped at-keywords. Attackers can save escaped @import rules in branding settings to load external stylesheets in other users' browsers and exfiltrate CSRF tokens via attribute selectors.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145627

### CVE-2026-145629 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:19.530
- Description: Snipe-IT before 8.8.0 contains a broken state machine vulnerability in LicenseCheckoutController that allows users with license checkout permission to assign unavailable seats by specifying an explicit seat id. Attackers can target retired unreassignable or occupied seat ids to exceed license activation counts or silently displace holders without checkin records.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145629

### CVE-2026-145630 — HIGH (CVSS: 8.2)

- Published: 2026-12-06T01:18:19.743
- Description: Snipe-IT from 8.7.0 before 8.8.0 contains a custom CSS sanitizer bypass vulnerability that allows superusers to inject external stylesheet references by using hex-escaped @import or url keywords or scheme-only URLs without authority slashes. Attackers can plant branding CSS that loads attacker-controlled resources on every authenticated page, exfiltrating values such as CSRF tokens when the content security policy is disabled.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145630

### CVE-2026-145631 — HIGH (CVSS: 7.4)

- Published: 2026-12-06T01:18:22.130
- Description: Snipe-IT before 8.8.0 contains an authentication bypass vulnerability in the snipe-it:ldap-sync command that matches local usernames via case/accent-folding collation without an exact-match guard. Attackers controlling a directory entry with a folded variant username such as admín can overwrite the local admin account's identity fields, then log in via LDAP as that superadmin.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145631

### CVE-2026-145635 — HIGH (CVSS: 8.3)

- Published: 2026-12-06T01:18:23.387
- Description: Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows authenticated users with assets.edit permission to re-parent maintenances across companies by supplying item_id instead of asset_id. Attackers can send PATCH requests to /api/v1/maintenances/{id} with another company's asset item_id under Full Multiple Company Support to attach maintenance records to other tenants' assets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145635

### CVE-2026-145637 — HIGH (CVSS: 8.3)

- Published: 2026-12-06T01:18:24.070
- Description: Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows non-superusers with companies.edit permission to re-parent their company under a foreign tenant by submitting an unscoped parent_id. Attackers can send a PATCH request to the companies API endpoint setting parent_id to another top-level company, exposing their company's assets, users, and licenses to that tenant's members under Full Multiple Companies Support.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145637

### CVE-2026-145639 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:24.800
- Description: Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability that allows authenticated users without the licenses.keys permission to read license product keys by bypassing the viewKeys check. Attackers with licenses.view or reports.view can query /api/v1/licenses/{id}/history, the activity report API and CSV, or /reports/export/licenses to recover unmasked keys.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145639

### CVE-2026-145643 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:25.833
- Description: Snipe-IT before 8.8.0 contains an authorization bypass vulnerability in the CSV importer that allows authenticated users with the import permission to write records into other tenants under Full Multiple Company Support. Attackers can name a foreign company or location in the CSV Company or location columns, which ItemImporter resolves without scope checks, to inject assets, consumables, components, accessories, or licenses into other tenants.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145643

### CVE-2026-145650 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-06T01:18:27.100
- Description: pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write files outside the store via a crafted manifest version string. When enable-global-virtual-store is enabled, fresh or resolving installs build slot paths from the unvalidated version, letting attackers overwrite files such as git hooks for code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145650

### CVE-2026-145651 — HIGH (CVSS: 7.6)

- Published: 2026-12-06T01:18:27.293
- Description: Obot before 0.28.2 contains a cross-site request forgery vulnerability that allows same-site attackers to perform actions as signed-in users by abusing session or bootstrap cookies without origin checks. Attackers on sibling subdomains can send text/plain POST requests without CORS preflight to create local admin accounts, add malicious MCP servers, or redirect model providers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145651

### CVE-2026-145652 — HIGH (CVSS: 7.0)

- Published: 2026-12-06T01:18:27.497
- Description: Obot from 0.12.0 before 0.28.2 contains a URL template injection vulnerability that allows authenticated users to redirect remote MCP server connections by supplying crafted template values. Attackers can inject URL syntax into host template variables to route connections to attacker-controlled hosts and capture admin-set static headers such as shared API keys or bearer tokens.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145652

### CVE-2026-145653 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-06T01:18:27.697
- Description: Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user who started it, so the upstream token is stored for the initiator. An authenticated attacker can start a sign-in and send the authorization link to a signed-in Obot user, then run MCP tool calls as the victim at the upstream service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145653

### CVE-2026-145654 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-06T01:18:27.903
- Description: Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip MCP server access checks by renaming themselves to anonymous. Attackers who know a target MCP server ID can connect and call its tools, bypassing ownership, access rules, virtual server profiles, and API key scopes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145654

### CVE-2026-145657 — HIGH (CVSS: 7.7)

- Published: 2026-12-06T01:18:28.493
- Description: Trigger.dev before 4.7.4 contains an improper token revocation vulnerability in CLI sign-in that allows revoked CLI personal access tokens to be reactivated when the user signs in again. Attackers who already possess a copy of a revoked token can reuse it after reactivation to regain authenticated access to the victim's account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145657

### CVE-2026-145658 — HIGH (CVSS: 7.1)

- Published: 2026-12-06T01:18:28.697
- Description: BaaRai ARTEX before 0.7.0 contains an authorization bypass vulnerability that allows task agents or operators to read out-of-scope assets by submitting OR expressions in the asset DSL. The OR clause lacks parentheses before the per-task scope AND clause is appended in QueryDSLInScope, letting list_assets queries return other tasks' assets.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145658

### CVE-2026-145659 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-06T01:18:28.877
- Description: ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the target gate's approved-address check. Requests routed through the recording proxy or a per-tool proxy bypass intercept.PinnedDialer, so DNS rebinding or a misdirecting proxy can reach unapproved addresses.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145659

### CVE-2026-145661 — HIGH (CVSS: 8.7)

- Published: 2026-12-06T01:18:29.230
- Description: ARTEX before 0.7.0 exposes the capture-proxy MITM CA private key because the workspace file API resolves paths under the data directory without excluding platform-internal subtrees such as traffic/_ca. Authenticated users can list, download, overwrite, or delete the CA files via /api/workspace endpoints, enabling decryption of captured HTTPS traffic and impersonation of intercepted hosts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145661
