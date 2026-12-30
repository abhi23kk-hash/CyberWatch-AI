# Critical Vulnerability Watch

Generated: 2026-12-30 12:06 UTC
Records included: 58

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-123821 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-23T12:18:17.457
- Description: DRIMO CMS provides an alternative method of gaining access to the system. The functionality is executed every time a login attempt fails. It takes the form of a hard-coded login and password that always grant access to the system. A remote unauthenticated attacker who obtains or guesses these credentials can log in, take full control of the system and access all data stored on it.


Product is in End Of Life phase and will not receive any updates.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123821

### CVE-2026-123822 — HIGH (CVSS: 8.7)

- Published: 2026-12-23T12:18:18.287
- Description: DRIMO CMS is vulnerable to SQL injection in the admin panel endpoint. Due to lack of proper input neutralization, the application returns detailed information when it encounters an SQL error. An unauthenticated remote attacker can abuse this mechanism to perform error-based SQL injection by deliberately crafting erroneous SQL queries so that the server returns the desired information in the error message (e.g., the database server version).



Product is in End Of Life phase and will not receive any updates.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-123822

### CVE-2026-158713 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T12:18:19.533
- Description: SeaweedFS through 4.59 contains an incorrect authorization vulnerability in S3 object retention and legal hold that accepts COMPLIANCE retention on versioned buckets lacking Object Lock configuration. Authenticated S3 identities with bucket write access can delete object versions reported as under COMPLIANCE retention or legal hold because enforceObjectLockProtections() skips checks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158713

### CVE-2026-158714 — HIGH (CVSS: 8.7)

- Published: 2026-12-23T12:18:19.740
- Description: Magic before 24.5.15 contains an incorrect authorization vulnerability in the Hyperlambda sandbox whitelist that allows authenticated users to reach the magic system database through database connect slots. Attackers can rewrite a row in the scheduler's tasks table, which Scheduler.ExecuteTaskAsync() later evaluates with the whitelist skipped, executing unrestricted Hyperlambda with server authority.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158714

### CVE-2026-158720 — HIGH (CVSS: 8.7)

- Published: 2026-12-23T12:18:20.703
- Description: valkey-search 1.1.0 through 1.3.0 contains an uncontrolled recursion vulnerability in src/expr/expr.cc that allows clients to crash valkey-server by sending long operator chains. Attackers can submit FT.AGGREGATE APPLY or FILTER expressions with many chained additions, bypassing the search.query-string-depth limit and exhausting the stack to cause a segmentation fault.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158720

### CVE-2026-148811 — HIGH (CVSS: 8.8)

- Published: 2026-12-23T13:18:11.550
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Apselo Authorsy authorsy allows Cross Site Request Forgery.This issue affects Authorsy: from n/a before 1.0.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148811

### CVE-2026-152343 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T13:18:15.970
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Serhii Pasyuk Gmedia Photo Gallery grand-media allows Reflected XSS.This issue affects Gmedia Photo Gallery: from n/a before 1.25.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152343

### CVE-2026-152476 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T13:18:16.320
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Datasolution Colissimo Officiel : Méthodes de livraison pour WooCommerce colissimo-shipping-methods-for-woocommerce allows Reflected XSS.This issue affects Colissimo Officiel : Méthodes de livraison pour WooCommerce: from n/a before 3.2.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152476

### CVE-2026-152492 — HIGH (CVSS: 8.8)

- Published: 2026-12-23T13:18:16.517
- Description: Cross-Site Request Forgery (CSRF) vulnerability in Aethonic Poptics poptics allows Cross Site Request Forgery.This issue affects Poptics: from n/a before 1.0.23.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152492

### CVE-2026-152493 — HIGH (CVSS: 8.8)

- Published: 2026-12-23T13:18:16.713
- Description: Cross-Site Request Forgery (CSRF) vulnerability in axew3.com WP w3all phpBB wp-w3all-phpbb-integration allows Cross Site Request Forgery.This issue affects WP w3all phpBB: from n/a before 3.2.8.26.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152493

### CVE-2026-152505 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T13:18:17.123
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in grooni Groovy Menu groovy-menu-free allows Reflected XSS.This issue affects Groovy Menu: from n/a before 1.4.11.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152505

### CVE-2026-152508 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T13:18:17.313
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ashan Perera EventON eventon-lite allows Stored XSS.This issue affects EventON: from n/a before 2.6.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152508

### CVE-2026-152518 — HIGH (CVSS: 8.8)

- Published: 2026-12-23T13:18:17.870
- Description: Cross-Site Request Forgery (CSRF) vulnerability in wpWax FormGent formgent allows Cross Site Request Forgery.This issue affects FormGent: from n/a before 1.12.7.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152518

### CVE-2026-152537 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T13:18:18.610
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ConversLabs WPSubscription subscription allows Reflected XSS.This issue affects WPSubscription: from n/a before 2.6.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152537

### CVE-2026-155801 — HIGH (CVSS: 7.8)

- Published: 2026-12-23T13:18:19.800
- Description: A flaw was found in Emacs. When opening a spreadsheet in Simple Emacs Spreadsheet (SES) mode, non-standard cell names are processed without proper input validation. An attacker could trick a user into opening a specially crafted spreadsheet file, resulting in arbitrary code execution with the privileges of the victim user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155801

### CVE-2026-158193 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T13:18:22.180
- Description: After the operator is installed a project administrator or editor can inherit write access to hawt.io custom resources through role aggregation. This grants the ability to create or delete a hawt.io custom resource (CR) in their own project without explicit administrator approval. The creation of these custom resources is limited to namespaces the user already has access to. It does not escalate privileges into new namespaces.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158193

### CVE-2026-158533 — HIGH (CVSS: 8.6)

- Published: 2026-12-23T13:18:23.120
- Description: A vulnerability was identified in TOTOLINK N350RT 9.3.5u.6466_B20250825. This vulnerability affects the function setPasswordCfg of the file cstecgi.cgi. Such manipulation of the argument admpass leads to stack-based buffer overflow. The attack may be performed from remote. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158533

### CVE-2026-158716 — HIGH (CVSS: 8.7)

- Published: 2026-12-23T13:18:24.540
- Description: D-Link DIR-819 firmware 1.06B05 through 1.06B06 contains an OS command injection vulnerability in /cgi-bin/webupg where the cmd parameter is passed to popen(). Unauthenticated attackers can send a POST with name=shell, key=twmode, and a forged Referer header to execute arbitrary commands as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158716

### CVE-2026-158774 — HIGH (CVSS: 8.7)

- Published: 2026-12-23T13:18:25.700
- Description: D-Link DIR-819 firmware 1.06B05 through 1.06B06 contains a missing authentication vulnerability in the /start_telnet endpoint that allows unauthenticated attackers to enable telnet by removing the iptables rule blocking TCP port 23. Attackers who can reach the web interface can open the telnet service and log in with stock admin/admin credentials to obtain an interactive device shell.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158774

### CVE-2026-158779 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-23T13:18:26.270
- Description: Smart Gateways Smart Meter Gateway firmware through 2026120201 contains a default credentials vulnerability that allows unauthenticated remote attackers to gain administrative access through the web interface. Attackers can log in with the unchanged default admin:smartgateways credentials, which stay active after commissioning without enforced password changes, to take administrative control of the gateway.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158779

### CVE-2026-10614 — HIGH (CVSS: 7.8)

- Published: 2026-12-23T14:19:17.440
- Description: huggingface/transformers v5.9.0 contains a vulnerability in the `compressed-tensors` quantization configuration. Specifically, the `sparsity_config.format` field in `config.json` is attacker-controlled and passed without validation to the `compressed_tensors` registry. This allows an attacker to specify a `"<file_path>:<attribute>"` plugin spec, leading to arbitrary file execution via the `exec_module` function during quantizer setup. This vulnerability enables remote code execution in the victim's process when loading a model repository using the `AutoModelForCausalLM.from_pretrained` API, even with `trust_remote_code` set to False. No valid model weights are required for exploitation, as the attack occurs before weights are loaded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-10614

### CVE-2026-12498 — HIGH (CVSS: 7.1)

- Published: 2026-12-23T14:19:19.653
- Description: A vulnerability in huggingface/transformers versions prior to 5.10.1 allows for path traversal in the BarkProcessor component. The BarkProcessor.from_pretrained method loads an untrusted JSON file, speaker_embeddings_path.json, from the model repository into self.speaker_embeddings. The top-level keys and per-prompt path values of this dictionary are used verbatim to construct filesystem paths without validation, enabling a path traversal attack (CWE-22). An attacker can exploit this vulnerability by publishing a malicious model repository, allowing them to write arbitrary .npy files outside the intended directory when the victim calls save_pretrained(), and read arbitrary np.load-parsable files from outside the repository when the victim uses one of its voice presets. This vulnerability can lead to overwriting existing files, dropping new files into writable locations, and leaking sensitive file contents. Exploitation requires the victim to load the attacker's model and perform routine follow-up actions, without requiring attacker access to the victim's host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12498

### CVE-2026-12499 — HIGH (CVSS: 7.8)

- Published: 2026-12-23T14:19:19.823
- Description: In huggingface/transformers versions prior to 5.12.0, a vulnerability in the `generate()` function allows arbitrary code execution when the `custom_generate` parameter is set to a local directory. The function imports and executes the `custom_generate/generate.py` file from the specified directory without requiring the `trust_remote_code` flag to be set to `True`. This bypasses the documented security control that is intended to prevent execution of untrusted code. The issue arises due to a combination of defects in the `load_custom_generate` function, including improper handling of local paths, a trust resolver that does not raise errors for local code, and the discarding of the resolver's return value. An attacker with control over the directory content can exploit this vulnerability to execute arbitrary OS commands, access in-process secrets, and perform other malicious actions within the victim's process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12499

### CVE-2026-12637 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:19.990
- Description: A Regular Expression Denial of Service (ReDoS) vulnerability exists in the TextTilingTokenizer component of nltk version 3.10.0. The tokenize() method of TextTilingTokenizer uses a paragraph-break regex to identify paragraph breaks in input text. When processing input containing a long run of horizontal whitespace without a blank line, the regex's finditer function exhibits quadratic backtracking behavior. This results in O(n^2) complexity, where n is the length of the input. An attacker can exploit this vulnerability by providing specially crafted input, causing significant CPU exhaustion and denial of service. This issue affects applications that use TextTilingTokenizer for topic segmentation on untrusted input.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12637

### CVE-2026-12641 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:20.633
- Description: A vulnerability in NLTK version 3.10.0 allows for remote code execution due to the way the MaltParser component handles the current working directory search path. Specifically, the application collects all JAR files in the current working directory and adds them to the Java classpath before executing the MaltParser main class. An attacker with the ability to write to the application's current working directory can introduce malicious JAR files with specific names (e.g., log4j, libsvm, liblinear, maltparser) that are loaded and executed in the Java Virtual Machine (JVM). This vulnerability can be exploited in scenarios where writable working directories are used, such as web-application working directories, data-pipeline scratch directories, upload-staging directories, or shared multi-user directories.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12641

### CVE-2026-12674 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:20.943
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in its downloader module where a lexical containment check fails to resolve symbolic links. This allows an attacker to create a symlink within the download directory that points outside of it, enabling arbitrary file writes with attacker-controlled content. The vulnerability can lead to remote code execution by writing malicious content to sensitive files such as shell startup files, SSH authorized-keys files, cron files, or autostart entries. The issue arises because the lexical check does not use realpath to resolve symlinks, unlike the ZIP extraction path, which is hardened against such attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12674

### CVE-2026-12675 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:21.110
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in the ReppTokenizer module where an untrusted search path is used to execute an external REPP binary. The program path is constructed by joining a chosen directory and a fixed subpath, which includes a separator. This causes the subprocess call to execute the binary relative to the current working directory instead of searching the PATH. An attacker with the ability to write an executable at the specified subpath within the application's current working directory can achieve arbitrary code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12675

### CVE-2026-12676 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:21.270
- Description: A vulnerability in NLTK version 3.10.0-rc1 allows for arbitrary code execution due to an untrusted search path in the Weka classifier module. The module prioritizes the current working directory when searching for the weka.jar file, allowing an attacker to place a malicious weka.jar in the working directory. This malicious file is executed by the Java Virtual Machine (JVM) when the Weka classifier is used for classification or training. The vulnerability does not require any environment variable or non-default argument, making it a genuine untrusted search path and unverified code load issue. Exploitation requires the attacker to have write access to the application's current working directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12676

### CVE-2026-12677 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:21.423
- Description: A vulnerability in the NLTK library, version 3.10.0-rc1, allows for arbitrary native code execution due to an untrusted search path issue in the Senna pipeline. The pipeline constructs the path to the external Senna executable by combining a caller-supplied directory with a fixed platform-specific binary name and executes it using a subprocess call. If the caller-supplied directory is a relative path, such as the current working directory, an attacker can place a malicious executable with the platform's Senna binary name in the application's current working directory. This executable will be executed as a native program, leading to arbitrary code execution. The vulnerability requires the application to construct the Senna pipeline with a relative directory argument and for the attacker to have write access to the application's current working directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12677

### CVE-2026-12678 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:21.587
- Description: A vulnerability in NLTK version 3.10.0-rc1 allows arbitrary native code execution when the Boxer module is configured with a relative bin_dir. Boxer locates its external candc and boxer executables from the caller-supplied bin_dir constructor argument and executes them using a subprocess call. If bin_dir is a relative path, the resulting program path contains a path separator, leading to the execution of binaries in the current working directory instead of consulting PATH. An attacker who can place malicious files named candc and boxer in the application's current working directory can exploit this behavior to execute arbitrary code as the user running the application. This vulnerability requires the application to construct Boxer with a relative bin_dir and for the attacker to have write access to the application's current working directory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12678

### CVE-2026-12829 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:22.350
- Description: A vulnerability in the VADER sentiment analyzer of nltk/nltk version 3.10.0-rc1 allows for a remote denial of service (DoS) attack. The issue arises from the algorithmic complexity of the scoring function, which processes user-supplied text. The function's core loop performs a linear index lookup for each token in a token list, resulting in quadratic time complexity. An attacker can exploit this by sending a moderate-sized HTTP request containing a few hundred kilobytes of distinct words, which ties up a CPU core for several seconds. Multiple concurrent requests can exhaust the worker pool, rendering the service offline. This vulnerability does not require authentication, user interaction, or non-default configurations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12829

### CVE-2026-12830 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:22.513
- Description: NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) attack due to an inefficient algorithmic complexity in the RIBES machine-translation metric. The vulnerability arises from the eager materialization of n-grams and subsequent operations that result in a worst-case quartic time complexity. This allows an attacker to send a small, unauthenticated request to any RIBES-scoring endpoint, consuming significant CPU resources and exhausting memory. This can lead to service unavailability or worker crashes. No authentication, user interaction, or non-default configuration is required to exploit this vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12830

### CVE-2026-12833 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:22.833
- Description: NLTK versions up to 3.10.0-rc1 are vulnerable to a Regular Expression Denial of Service (ReDoS) in the CCG lexicon parser. The parser processes combinatory categorial grammar lexicons and uses a module-level regular expression that exhibits quadratic complexity when parsing lines containing long runs of equals or dash characters without a closing arrow character. This results in excessive backtracking, causing significant CPU consumption. An attacker can exploit this vulnerability by supplying a specially crafted CCG lexicon, leading to a denial of service condition. No authentication, user interaction, or non-default configuration is required to exploit this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12833

### CVE-2026-12836 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:23.157
- Description: NLTK versions up to 3.10.0-rc1 are vulnerable to an exponential Regular Expression Denial of Service (ReDoS) in the XMLCorpusView module. The vulnerability arises from the use of a regular expression with catastrophic backtracking in the `_VALID_XML_RE` pattern. This pattern is used to validate fragments of XML corpus files read by the engine. An attacker can exploit this by providing a maliciously crafted corpus file, causing the validation process to consume excessive CPU resources. A single 250-byte malicious file can monopolize a CPU core indefinitely, leading to a denial of service. This issue affects applications that process untrusted corpora using the standard reader API, without requiring authentication, user interaction, or non-default configurations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12836

### CVE-2026-12837 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:23.317
- Description: A vulnerability in the alignment type parsing of word-alignment strings in the GIZA interchange format in nltk/nltk version 3.10.0-rc1 allows for unbounded memory allocation. The left index of each pair is converted with an unbounded integer conversion, and the maximum left index is used as the size of a dense list. This can result in a multi-gigabyte allocation from a single crafted pair with a large left index, leading to a denial of service. The issue is caused by the allocation of dense lists sized by the largest left index rather than the number of pairs, resulting in significant memory amplification. This vulnerability can be exploited without authentication, user interaction, or non-default configuration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12837

### CVE-2026-12838 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:23.490
- Description: NLTK version 3.10.0-rc1 is vulnerable to a quadratic-memory denial-of-service (DoS) in the `edit_distance` function. The function allocates a dynamic-programming matrix proportional to the product of the lengths of the two input strings, leading to excessive memory consumption. This vulnerability can be exploited by providing two moderately-long attacker-controlled strings, resulting in memory exhaustion and a denial-of-service condition. The issue arises because the function unnecessarily materializes the full matrix instead of using a more memory-efficient approach, such as two rolling rows. No authentication, user interaction, or non-default configuration is required to exploit this vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12838

### CVE-2026-12839 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:23.653
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in the ConfusionMatrix type where a short input sequence with all-distinct values can cause a quadratic memory allocation. The ConfusionMatrix constructor builds and retains a dense matrix whose dimensions are determined by the number of distinct values across the reference and test sequences. This results in memory exhaustion and a denial of service (DoS) when the number of distinct values is large, as the memory usage grows quadratically with the distinct-value count. This issue can be triggered without authentication, user interaction, or non-default configuration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12839

### CVE-2026-12840 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:23.827
- Description: NLTK version 3.10.0-rc1 is vulnerable to a denial-of-service (DoS) attack due to inefficient algorithmic complexity in its semantic model evaluation. The evaluate method processes logic formulas with recursive satisfaction checking, where nested quantifiers iterate over the entire domain and recurse into sub-formulas. This results in computational work proportional to the domain size raised to the power of the nesting depth. An attacker can craft a small formula with deeply nested quantifiers to exhaust CPU resources, causing unbounded computation. This vulnerability is exploitable without authentication, user interaction, or non-default configurations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12840

### CVE-2026-12861 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:23.990
- Description: In NLTK version 3.10.0-rc1, the `everygrams` utility in the `nltk.util` module is vulnerable to a denial of service due to improper validation of the default `max_len` parameter. By default, the `max_len` parameter expands to the full sequence length, causing the utility to generate all n-grams of every length up to the input length. Materializing the output results in memory allocation proportional to the cube of the input length. A small input of a few thousand tokens can exhaust system memory, leading to a denial of service. This vulnerability can be triggered without authentication, user interaction, or non-default configuration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12861

### CVE-2026-12870 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:24.640
- Description: A vulnerability in the `phrase_extraction` function of NLTK versions up to 3.10.0-rc1 allows for a denial of service (DoS) attack due to inefficient algorithmic complexity. The function extracts all consistent phrase pairs from a source and target sentence and a word alignment, with the maximum phrase length defaulting to the full sentence length. This results in a quadratic number of phrase pairs being enumerated, each storing a phrase string proportional to the sentence length, leading to cubic total work and memory usage. A modest sentence pair (a few hundred to a thousand words) can consume significant CPU time and memory, potentially causing the process to be pinned or terminated due to out-of-memory conditions. This vulnerability requires no authentication, user interaction, or non-default configuration to exploit.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12870

### CVE-2026-12871 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:24.807
- Description: A vulnerability in the `data.retrieve` function of nltk/nltk version 3.10.0-rc1 allows an attacker to bypass the file-access sandbox and perform arbitrary file writes. The function uses the built-in `open` for output paths instead of routing writes through the library's centralized file-access sentinel. This bypass neutralizes the file-access enforcement policy, enabling the creation of arbitrary local files outside the allowed data roots. An attacker can control both the destination path and the content, potentially leading to remote code execution through planted auto-executed files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12871

### CVE-2026-12873 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:24.963
- Description: NLTK version 3.10.0-rc1 is vulnerable to a quadratic time and memory Denial of Service (DoS) in the `resolve_anaphora` function of the Discourse Representation Theory (DRT) module. The vulnerability arises from the function's inefficient handling of pronoun conditions and discourse referents, where each pronoun condition scans all referents and builds a candidate list, leading to time and memory usage proportional to the square of the number of referents. This allows a small structured input string to consume excessive CPU and memory resources, potentially causing out-of-memory errors or process pinning. The issue can be exploited through the public parse-and-resolve interface without requiring authentication, user interaction, or non-default configurations.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12873

### CVE-2026-12886 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:25.123
- Description: NLTK version 3.10.0-rc1 is vulnerable to uncontrolled resource consumption in its ChartParser and its subclasses. When parsing a token sequence against a context-free grammar, a highly ambiguous grammar can cause the number of parses to grow exponentially with the sentence length. This results in unbounded runtime or memory exhaustion, leading to a denial of service. The vulnerability can be exploited by providing a tiny, untrusted grammar and a short sentence as input. This issue affects any endpoint that parses user-supplied sentences with user-supplied grammars, requiring no authentication, user interaction, or non-default configuration.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12886

### CVE-2026-12928 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:25.890
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in the NgramCounter component where memory allocation is unbounded during the training of a language model on attacker-controlled corpora. The n-gram counter stores every n-gram of every order in a nested dictionary tree without a cap on the number of entries. This allows an attacker to supply a corpus with a high number of distinct tokens, causing memory allocation proportional to the number of distinct n-grams. This can lead to memory exhaustion, triggering the out-of-memory killer and potentially taking down the worker and co-located processes on the host. The vulnerability requires no authentication or user interaction and is triggered when the model's fit method is called on the attacker-supplied corpus.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12928

### CVE-2026-12929 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:26.063
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in the METEOR scoring implementation. The word aligner compares every hypothesis token against every reference token, and when the hypothesis and reference share no tokens, the shrink step does not execute. This results in a nested loop running the full product of the hypothesis length and the reference length. Additionally, two subsequent stages rerun the same full scan over the leftover lists, with one stage also performing synonym lookups. This inefficient algorithmic complexity (CWE-407) allows an attacker to cause a denial of service (DoS) by submitting low-overlap text, which ties up a worker core for tens of seconds per scoring request. Repeated requests can exhaust the worker pool. No authentication or user interaction is required to exploit this vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-12929

### CVE-2026-13123 — HIGH (CVSS: 8.8)

- Published: 2026-12-23T14:19:27.673
- Description: In keras 3.15.0, the functions keras.utils.get_file with extract=True and keras.utils.extract_archive are vulnerable to a symlink directory traversal issue. The containment check for extracted files is implemented incorrectly, allowing an attacker to craft a malicious TAR archive containing a symlink and a file path that traverses outside the intended extraction directory. This vulnerability can be exploited to write files to arbitrary locations, potentially leading to remote code execution by placing files in auto-executed locations such as Python .pth files, shell rc files, or autostart entries.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-13123

### CVE-2026-13263 — HIGH (CVSS: 7.0)

- Published: 2026-12-23T14:19:27.993
- Description: In keras-team/keras version 3.15.0, the dataset loaders `keras.datasets.imdb.load_data` and `keras.datasets.reuters.load_data` use `np.load` with `allow_pickle=True`, which can lead to arbitrary code execution when loading maliciously crafted `.npz` files. This issue arises because these loaders rely on object-dtype arrays, which are serialized as pickle blobs. While similar vulnerabilities were addressed in other dataset loaders (e.g., mnist, boston_housing, california_housing) by setting `allow_pickle=False`, this fix cannot be directly applied to imdb and reuters due to their reliance on pickled object arrays. The vulnerability is classified as Low to Moderate severity, as the default configuration includes a pinned SHA256 hash that mitigates straightforward substitution attacks. However, the exposure remains in scenarios where the hash does not protect, such as compromised upstream artifacts or downstream wrappers that bypass the hash gate.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-13263

### CVE-2026-14284 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-23T14:19:28.467
- Description: A vulnerability in keras-team/keras versions prior to 3.12.3 and 3.15.0 allows for arbitrary code execution when deserializing attacker-controlled configurations using keras.Model.from_config() or keras.Sequential.from_config(). Specifically, a Lambda layer configuration that omits the 'module' key is routed to a legacy deserializer, which fails to enforce safe-mode protections. This results in the execution of marshalled Python bytecode during model graph construction. The issue arises because the safe_mode parameter defaults to None, which is treated as falsy, allowing the deserialization to proceed without safeguards. Other deserialization methods, such as keras.saving.load_model() and keras.models.model_from_json(), are not affected as they establish a SafeModeScope(True).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14284

### CVE-2026-14576 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:28.633
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in its first-order theorem provers, specifically in the `prove` method of the resolution and tableau provers. The `prove` method lacks iteration caps, clause or branch limits, and timeouts, allowing attacker-supplied formulas to drive unbounded proof searches. This results in a denial-of-service condition: the resolution prover saturates an ever-growing clause list, pinning a CPU core indefinitely, while the tableau prover either crashes with an uncaught recursion error or hangs indefinitely depending on the stack size. This vulnerability can be exploited in services that process untrusted logical input, such as natural-language-inference back-ends or semantic search systems, where a single malicious request can stall or crash the worker. No authentication or user interaction is required to exploit this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14576

### CVE-2026-14577 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:28.797
- Description: A vulnerability in the phonetic alignment function of nltk/nltk version 3.10.0-rc1 allows for a denial of service (DoS) attack. The function uses a similarity matrix with quadratic complexity relative to the input length and a recursive helper function without a depth bound. An attacker can exploit this by providing long input strings, causing excessive CPU consumption and eventually triggering an uncaught recursion error that crashes the application. This issue requires no authentication or user interaction and is classified as a secondary-severity vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14577

### CVE-2026-14578 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:28.947
- Description: A vulnerability in NLTK version 3.10.0-rc1 allows a denial of service (DoS) condition in the CHILDESCorpusReader.convert_age method. The issue arises from a NULL pointer dereference caused by an uncaught NoneType dereference when the method processes malformed age strings. Specifically, the method matches input strings against a rigid pattern and immediately dereferences the match result without verifying its success. If the match fails, an uncaught attribute error is raised, leading to a crash. This vulnerability can be exploited if an application calls the helper method on attacker-controlled strings. No authentication or user interaction is required to exploit this issue. The internal corpus walk is unaffected and does not crash.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14578

### CVE-2026-14579 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:29.110
- Description: NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) issue in its CoNLL and CMUdict corpus readers. These readers fail to validate the shape of a corpus line before splitting or indexing it, leading to an uncaught exception when encountering a malformed line. This exception propagates out of the standard public reader method, aborting iteration over the entire corpus. The vulnerability can be triggered by a single malformed line in a corpus file, provided the application reads user-supplied or third-party data in these formats. No authentication or user interaction is required to exploit this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14579

### CVE-2026-14588 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:29.283
- Description: In NLTK version 3.10.0-rc1, the LEPOR word aligner contains two vulnerabilities. First, an uncaught error occurs when a hypothesis token appears two or more times in the reference, leading to an out-of-range error due to improper initialization of a match-flag list. Second, the aligner exhibits quadratic complexity, as it counts occurrences of each hypothesis token in the reference in a manner that scales poorly with input length. These issues can result in a denial of service (DoS) when processing untrusted hypothesis text. No authentication or user interaction is required to exploit these vulnerabilities.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14588

### CVE-2026-14589 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:29.453
- Description: In nltk/nltk version 3.10.0-rc1, the PropBank instance parser fails to validate the sentence-number and word-number fields, as well as arguments split on a separator. This results in an uncaught exception when processing malformed corpus lines. The issue causes the entire corpus iteration to abort if a single malformed line is encountered. This vulnerability can be exploited when an application processes user-supplied or third-party data in the PropBank format, requiring no authentication or user interaction.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14589

### CVE-2026-14590 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:29.623
- Description: In nltk/nltk version 3.10.0-rc1, the NomBank instance parser fails to validate the sentence-number, word-number, and predicate fields in corpus lines. This results in an uncaught exception when processing malformed lines, causing the parser to abort iteration over the entire corpus. This vulnerability can be exploited by providing a single malformed line in a NomBank file, leading to a denial of service. No authentication or user interaction is required to trigger this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14590

### CVE-2026-14591 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:29.787
- Description: NLTK version 3.10.0-rc1 contains a divide-by-zero vulnerability in the pk segmentation metric. When the window size is not supplied, the metric calculates it by dividing the length by twice the count of the boundary symbol in the reference. If the reference contains no boundary symbol, this results in a zero divisor, causing an uncaught divide-by-zero error. This issue can lead to a denial of service when processing segmentation output derived from untrusted text. No authentication or user interaction is required to exploit this vulnerability.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14591

### CVE-2026-14593 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:29.957
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in its segmentation metrics, specifically in the window-difference and pk metrics. The implementation involves sliding a window across the segmentation and counting boundary symbols over the window slice, which is linear in the window size and runs once per position. With the window size proportional to half the segmentation length, the total computational complexity becomes quadratic in the segmentation length. Additionally, the per-position slice count is recomputed from scratch each time rather than being maintained incrementally, leading to inefficiency. This vulnerability can result in a denial of service, as processing large segmentations (e.g., about a megabyte) can consume significant CPU resources, potentially pinning a worker. The issue arises when these metrics are computed on segmentation output derived from untrusted text, without requiring authentication or user interaction.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14593

### CVE-2026-14594 — HIGH (CVSS: 7.5)

- Published: 2026-12-23T14:19:30.127
- Description: NLTK version 3.10.0-rc1 contains a vulnerability in the `Tree.un_chomsky_normal_form` method. The un-binarization process involves recursive structural comparisons for removing artificial Chomsky-normal-form nodes, leading to quadratic time complexity. This inefficiency can be exploited by an attacker supplying a small normal-form tree, causing the un-binarization pass to consume excessive CPU resources. This results in a denial of service (DoS) condition, where a worker core can be pinned for seconds or minutes depending on the input size. The vulnerability requires the application to un-binarize a parse tree or normal-form treebank entry derived from untrusted input, with no authentication or user interaction required.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-14594
