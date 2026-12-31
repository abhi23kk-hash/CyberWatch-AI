# Critical Vulnerability Watch

Generated: 2026-12-31 12:35 UTC
Records included: 47

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-133808 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T13:18:00.487
- Description: Dell SupportAssist for Aluminium OS, versions prior to 1.1.0, contain an Use of Hard-coded Cryptographic Key vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Information tampering.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133808

### CVE-2026-155576 — CRITICAL (CVSS: 9.2)

- Published: 2026-12-24T13:18:01.253
- Description: Joomla Extension - joomcoder.com - Unauthenticated remote code execution through file fields in JoomCCK extension 1.0-6.4.8 - The record copy task processed submitted file names of upload fields before the field access check and copied files without validating the source path or the target file extension. In combination with an Image field in upload mode, unauthenticated users can place an uploaded file with a PHP extension in the upload folder. The issue is fixed in version 6.4.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155576

### CVE-2026-155578 — HIGH (CVSS: 8.3)

- Published: 2026-12-24T13:18:01.507
- Description: Joomla Extension - joomcoder.com - Unauthenticated arbitrary file deletion through Image field in JoomCCK extension 1.0-6.4.8 - The stored file path of an Image field in upload mode was taken from the submitted form data and the file was deleted when the record was saved again with an empty value. Unauthenticated users who can submit records can delete arbitrary files below the Joomla root. The issue is fixed in version 6.4.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155578

### CVE-2026-155579 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T13:18:01.630
- Description: Joomla Extension - joomcoder.com - Unauthenticated arbitrary file download through Video field in JoomCCK extension 1.0-6.4.8 - The Video field stored unknown keys of the submitted field value, and the file download task treated them as file entries and added the referenced path, including directory traversal sequences, to the generated archive. Unauthenticated users who can submit records can read arbitrary files of the server. The issue is fixed in version 6.4.9.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155579

### CVE-2020-37295 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-24T14:19:32.363
- Description: node-git-lib through 1.6.0 contains an OS command injection vulnerability in the add() function in git.js that concatenates the files argument into a git add command. Attackers who control the value passed to add() can inject shell metacharacters such as semicolons to execute operating system commands with Node.js process privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2020-37295

### CVE-2026-128949 — HIGH (CVSS: 8.2)

- Published: 2026-12-24T14:19:33.600
- Description: Dell System Update, versions prior to 2.3.0.2, contains an Off-by-one Error vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to cause a denial of service condition.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128949

### CVE-2026-128953 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-24T14:19:33.767
- Description: Dell System Update, versions prior to 2.3.0.2, contains an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to read, modify and delete arbitrary files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128953

### CVE-2026-128955 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-24T14:19:33.940
- Description: Dell System Update, versions prior to 2.3.0.2, contains a Stack-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128955

### CVE-2026-133810 — HIGH (CVSS: 7.2)

- Published: 2026-12-24T14:19:34.270
- Description: Dell Container Storage Modules, versions prior to 1.19.0,  contain(s) an Improper Limitation of a Pathname to a Restricted Directory vulnerability. A high privileged attacker with remote access could potentially exploit this vulnerability, leading to Denial of service, Elevation of privileges, Filesystem access for attacker, Information disclosure, and Information tampering.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-133810

### CVE-2026-138777 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T14:19:34.450
- Description: Dell Container Storage Modules, versions prior to 1.19.0, contain(s) an Authorization Bypass Through User-Controlled Key vulnerability in the csi-powermax csireverseproxy component. A low privileged attacker with remote access could potentially exploit this vulnerability, leading to Elevation of privileges, Information disclosure, and Information tampering.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138777

### CVE-2026-159123 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T14:19:35.503
- Description: Uncontrolled Recursion vulnerability in Apache Commons Lang. Passing many different invalid values to LocaleUtils could lead to unreasonable memory and lookup times.



This issue affects Apache Commons Lang: before 3.21.0.



Users are recommended to upgrade to version 3.21.0 or later, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159123

### CVE-2026-159125 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T14:19:35.647
- Description: Uncontroller Resource Consumption vulnerability in Apache Commons Lang. Passing dates far in the future to DurationFormatUtils.formatPeriod would cause unreasonable resource use.



This issue affects Apache Commons Lang: before 3.21.0.



Users are recommended to upgrade to version 3.21.0 or later, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159125

### CVE-2026-159126 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-24T14:19:35.763
- Description: Improper neutralization of internal special elements vulnerability in Apache Commons Lang. An attacker that could influence the exception message of an exception formatted with ExceptionUtils.getRootCauseStackTrace could trick it into showing invalid frames and dropping valid frames.



This issue affects Apache Commons Lang: before 3.22.0.



Users are recommended to upgrade to version 3.22.0 or later, which fix the issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159126

### CVE-2026-159417 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-24T14:19:36.070
- Description: Convex Auth before 0.0.99 contains an improper authentication vulnerability in createVerificationCodeImpl() that lets unauthenticated attackers take over accounts by supplying an email parameter to phone providers. Attackers can submit a victim's email alongside their own phone number to sign in as the victim, or mark arbitrary phone numbers as verified on their own account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159417

### CVE-2026-159418 — HIGH (CVSS: 8.3)

- Published: 2026-12-24T14:19:36.260
- Description: Tianji before 2.1.1 contains a server-side request forgery vulnerability in the request() helper exposed to custom monitor scripts by runCodeInIVM() and runCodeInVM2(). Authenticated workspace writers can submit scripts via monitor.testCustomScript or custom monitors to reach loopback, internal, or cloud metadata addresses and read responses.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159418

### CVE-2026-159420 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-24T14:19:36.670
- Description: Convex Auth before 0.0.100 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() that keys failed-attempt limits on the client-supplied email param. Unauthenticated attackers can submit trimmed or case-varied email variants, each with separate counters, to brute-force emailed verify or reset codes and sign in as the user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159420

### CVE-2026-159421 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-24T14:19:36.853
- Description: Convex Auth 0.0.25 before 0.0.98 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() and verifyCodeOnly() that allows unauthenticated attackers to bypass sign-in rate limits. Attackers can submit sign-in requests carrying only a code param to brute-force short OTP, email verification, or password reset codes and sign in as the matched user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159421

### CVE-2026-159425 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-24T14:19:37.633
- Description: Certimate before 0.4.41 contains an improper certificate validation vulnerability in bizUploadNodeExecutor.Execute() that disables TLS verification when Upload workflow nodes download certificates and private keys from URLs. Man-in-the-middle attackers can present any certificate to read downloaded private keys or substitute attacker-chosen certificates and keys that Certimate stores and deploys.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159425

### CVE-2026-159426 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-24T14:19:37.820
- Description: Certimate through 0.4.42 contains a key exchange without entity authentication vulnerability that allows network attackers to impersonate SSH targets because the internal/tools/ssh client uses ssh.InsecureIgnoreHostKey() and defaults host key checking to none. Man-in-the-middle attackers between Certimate and a deployment target can capture configured SSH passwords, receive deployed certificate private keys, and run or alter deployment commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159426

### CVE-2026-159427 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T14:19:38.003
- Description: rpc-websockets before 10.0.5 contains an uncaught exception vulnerability in Server._runMethod() that allows unauthenticated WebSocket clients to crash the server via non-iterable params. Attackers can send rpc.on or rpc.off with a number or object as params, triggering an unhandled TypeError that terminates the Node.js process and disconnects all clients.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159427

### CVE-2026-159428 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T14:19:38.200
- Description: JsSIP before 3.14.2 contains an improperly controlled prototype attribute modification vulnerability in UA._findDialog() and UA._findSession() that allows remote unauthenticated attackers to crash hosting processes by resolving lookup keys to Object.prototype members. Attackers can send an in-dialog request or CANCEL whose Call-ID and From/To tags concatenate to a name like constructor, triggering an uncaught TypeError that terminates the Node.js process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159428

### CVE-2026-159430 — HIGH (CVSS: 8.6)

- Published: 2026-12-24T14:19:38.567
- Description: phpRedisAdmin through 1.29.0 contains a command injection vulnerability in export_redis() in export.php that escapes exported keys and values only with addslashes(), leaving newline characters intact. Attackers who can store keys or values in Redis can embed newlines followed by Redis commands that execute when an administrator replays the export with redis-cli.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159430

### CVE-2026-159431 — HIGH (CVSS: 8.6)

- Published: 2026-12-24T14:19:38.750
- Description: Zr.Admin.NET through 4.0.0 contains an SQL injection vulnerability in the scheduled-task stored-procedure path that bypasses the SqlTaskGuard keyword check for schema.procedure-shaped SqlText. Authenticated users with monitor:job:add and monitor:job:run permissions can create a task invoking sys.sp_executesql and run it via /system/Tasks/run to execute DDL and multi-statement SQL, potentially enabling xp_cmdshell under sysadmin logins.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159431

### CVE-2026-159432 — HIGH (CVSS: 8.6)

- Published: 2026-12-24T14:19:38.960
- Description: Zr.Admin.NET through 4.0.0 contains an authorization bypass vulnerability that allows authenticated operators to modify users outside their department data scope by supplying arbitrary UserId values. Attackers with restricted user-management permissions can send resetPwd, edit, changeStatus or delete requests targeting other users, including resetting the super administrator password for account takeover.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159432

### CVE-2026-159434 — HIGH (CVSS: 7.6)

- Published: 2026-12-24T14:19:39.390
- Description: OpenClaw mcporter 0.11.0 before 0.20.1 contains an origin validation error in serveHttp() that routes /mcp requests without checking Host or Origin headers or requiring authentication. Attackers can use DNS rebinding from a malicious website to call bridged MCP tools with arbitrary arguments, such as reading and writing files.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159434

### CVE-2026-159435 — HIGH (CVSS: 8.6)

- Published: 2026-12-24T14:19:39.580
- Description: rConfig Core 8.0.0 before 8.3.11 and rConfig Pro 8.0.0 before 8.5.1 contain an authentication bypass vulnerability in ResetPasswordController that signs users in without checking is_socialite_approved. Attackers who can sign in at the identity provider can let SSO create an unapproved account, reset its password, and gain an authenticated session without administrator approval.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159435

### CVE-2026-159436 — HIGH (CVSS: 8.5)

- Published: 2026-12-24T14:19:39.770
- Description: rConfig Core 8.0.0 before 8.3.11 on native installs contains an incorrect permission assignment in setup_apache.sh that lets the web server user control the symlinked Apache site configuration rconfig-vhost.local.conf. Attackers with code execution as the web server user can replace this file with a piped CustomLog command, which Apache runs as root on its next reload, including daily log rotation.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159436

### CVE-2026-159437 — HIGH (CVSS: 7.7)

- Published: 2026-12-24T14:19:39.970
- Description: rConfig Core 8.2.3 before 8.3.11 and rConfig Pro 8.0.0 before 8.4.1 Docker deployments contain an incorrect authorization vulnerability in the /log-viewer route, letting any authenticated user view logs. Standard users can read REST API tokens recorded from the apitoken query parameter in storage/logs/access.log and reuse them to create or delete administrator accounts.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159437

### CVE-2026-159440 — HIGH (CVSS: 7.1)

- Published: 2026-12-24T14:19:40.557
- Description: ESMira-web before 3.7.4 contains a path traversal vulnerability in the SaveStudy admin endpoint that allows authenticated users to write files by supplying unsanitized language keys. Users with write permission on one study can submit keys containing ../ segments to overwrite other researchers' study configurations or write attacker-controlled JSON to writable .json paths.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159440

### CVE-2026-159443 — CRITICAL (CVSS: 10.0)

- Published: 2026-12-24T14:19:41.143
- Description: facileManager before 6.0.11 contains an sql injection vulnerability that allows unauthenticated attackers to inject SQL through POST parameter names in admin-servers.php client registration. Attackers can use the default account key with addserial and update_from_client to read password hashes and SSH private keys via buildconf.php and activate unapproved servers.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159443

### CVE-2026-159444 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T14:19:41.333
- Description: Platypush before 1.4.2 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to inject script by embedding HTML in track artist and title metadata rendered with v-html in Music notifications. Attackers controlling stream metadata or an unauthenticated MPD instance can run script in the owner's panel and call /execute with shell.exec to run host commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159444

### CVE-2026-159452 — HIGH (CVSS: 8.5)

- Published: 2026-12-24T14:19:42.937
- Description: SQLite before 3.55.0 built with FTS5 contains a heap buffer overflow vulnerability in fts5PoslistFilterCallback() that allows attackers to corrupt heap memory via position lists containing incomplete varints. Attackers can supply a crafted database with a malformed FTS5 index or write FTS5 shadow tables, then issue a column-filtered MATCH query to corrupt memory and potentially execute code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159452

### CVE-2026-128930 — HIGH (CVSS: 8.1)

- Published: 2026-12-24T15:18:04.560
- Description: Dell System Update, versions prior to 2.3.0.2, contains an Improper Verification of Cryptographic Signature vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128930

### CVE-2026-128932 — HIGH (CVSS: 8.0)

- Published: 2026-12-24T15:18:04.730
- Description: Dell System Update, versions prior to 2.3.0.2, contains an Incorrect Permission Assignment for Critical Resource vulnerability. An unauthenticated attacker with local access could potentially exploit this vulnerability to escalate privileges.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128932

### CVE-2026-128940 — HIGH (CVSS: 8.1)

- Published: 2026-12-24T15:18:05.053
- Description: Dell System Update, versions prior to 2.3.0.2, contains an Integer Overflow or Wraparound vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128940

### CVE-2026-128946 — HIGH (CVSS: 7.7)

- Published: 2026-12-24T15:18:05.210
- Description: Dell System Update, versions prior to 2.3.0.2, contains a Heap-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128946

### CVE-2026-143922 — HIGH (CVSS: 7.2)

- Published: 2026-12-24T15:18:05.380
- Description: Dell Unisphere for PowerMax contains a path traversal vulnerability in the performance database backup restore functionality. A high-privileged remote attacker with the Storage Administrator role could potentially exploit this vulnerability by uploading a crafted archive and restoring it, leading to arbitrary file write on the Unisphere server, which could result in arbitrary code execution with the privileges of the Unisphere service account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143922

### CVE-2026-143923 — HIGH (CVSS: 8.8)

- Published: 2026-12-24T15:18:05.567
- Description: Dell Unisphere for PowerMax contains an SQL injection vulnerability in the system database backup REST API. An authenticated remote attacker could potentially exploit this vulnerability by supplying a crafted backup name, leading to execution of arbitrary SQL commands against the Unisphere database and, through the database server, execution of arbitrary operating system commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-143923

### CVE-2026-152239 — HIGH (CVSS: 7.6)

- Published: 2026-12-24T15:18:05.907
- Description: Dell System Update, versions prior to 2.3.0.2, contains an Improper Neutralization of Special Elements used in an OS Command vulnerability. A high privileged attacker with remote access could potentially exploit this vulnerability to execute arbitrary commands.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-152239

### CVE-2026-155451 — HIGH (CVSS: 8.3)

- Published: 2026-12-24T15:18:06.080
- Description: Netskope is notified about the Broken Object Level Authorization (BOLA) issue on Netskope Private Access (NPA) enrollment endpoint in which JWT claims are not validated properly for the requested user. A successful exploit can potentially result in providing access to the NPA user certificates for a user in any tenant and may result in the establishment of new NPA tunnels. The issue impact NPA version before R144
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-155451

### CVE-2026-157950 — HIGH (CVSS: 8.8)

- Published: 2026-12-24T15:18:06.620
- Description: A flaw was found in the Model Context Protocol (MCP) server implementation within the Quarkus MCP extension. The issue occurs because transient notification connections use predictable sequential identifiers and lack proper ownership validation. An authenticated attacker can exploit this to intercept, modify, or terminate notification streams belonging to other users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157950

### CVE-2026-159036 — HIGH (CVSS: 7.0)

- Published: 2026-12-24T15:18:07.633
- Description: These cases affect Windows. The first group concerns two things: connections enlisted in an MSDTC distributed transaction, and the XA library pgxalib that MSDTC loads. The second concerns the driver's log files.

Work committed after the distributed transaction was aborted. When a distributed transaction was aborted before it was prepared, for example by an MSDTC timeout, the driver put the enlisted connection back into autocommit mode. The statements that the application then executed for the aborted transaction succeeded and were committed one by one, while the statements before the abort were rolled back. Another database user who can lock a table that the application reads in the transaction could choose when this happened.

Recovery reads memory of the MSDTC service. pgxalib accepted a prepared transaction whose name has an empty part before the - as one of its own. When MSDTC resolved it, pgxalib sent uninitialized bytes of the stack of the MSDTC service to the server and could write past the end of a stack buffer. A hostile server could send such names, and an ordinary database role can prepare a transaction with such a name.

Recovery fails for every transaction. pgxalib read the names of all prepared transactions of the cluster, and one name that the server could not convert to the client encoding failed the whole recovery. For almost any failed connection, pgxalib also reported an empty list of prepared transactions. In both cases the transactions left in doubt stayed prepared on the server and kept their locks. Any role that can connect to a database of the cluster could cause the first, and a role that holds all connection slots could cause the second.

A log file owned by an impersonated client. In a service that makes ODBC calls while it impersonates its clients, a log file was created with a client as its owner when that client's request was the first to write to the log. That client could then read the statements, and with Debug the fetched values, that the driver logged for every other client of the service. This needs Debug or CommLog switched on and a log folder in which clients can create files.

A log file that another user holds an oplock on. The call that opens such a log file waited for as long as that user kept the oplock, so the application hung at its first log line, and with MsdtcLog the MSDTC service stopped resolving transactions through pgxalib. This needs logging switched on and a log folder in which other users can create files.

This is fixed in psqlODBC 18.00.0010.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159036

### CVE-2026-159037 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T15:18:07.873
- Description: An application that binds a result column as SQL_C_DEFAULT sizes its buffer from the type the driver described for the column. In the cases below the driver wrote a wider type into that buffer, or read a wider type from it. The bytes written past the buffer come from the type and the value of the column. The owner of a table, view or function that the application reads chooses them. So does a hostile server. The application can crash, and its memory can be changed. The check that 18.00.0007 added for CVE-2026-136512 did not cover these cases.

A column that became wider after it was bound. The check added in 18.00.0007 compared a column only with the last description of the statement's current result. An application could run its query again, move to the next result with SQLMoreResults, or fetch rows by bookmark with SQLBulkOperations, and not bind the column again. If the table's owner had changed the column's type, the wider value was written past the buffer. SQLGetData with SQL_C_DEFAULT was affected in the same way.

A procedure call with an output parameter. A call such as {? = call f()} stored its result row into the column bindings left on the statement handle from an earlier query, as soon as it was executed. A function that returns a wider type than the bound column wrote past the buffer, and the function's owner chose the bytes.

A constant in the select list, and columns described before execution. On an updatable static or keyset-driven cursor, or with Parse=1, the driver could describe a string constant in the select list, or a table column, with a type other than the one the server returned. After the table's owner added or changed a column in another session, the fetch stored the other column's value into the buffer sized for the described type.

Old lengths for a changed column (since 18.00.0007). After the owner of a table changed the types of two or more of its columns in another session, the driver reported the new type with the old type's lengths for some of them. An application that sized its buffer from that length had the fetched value written past it.

bit(n) columns. The driver described a bit(5) column as SQL_BIT while it fetched it as a string. An application that bound such a column as an array of one-byte values had each row's string written past the array. The owner of a table could cause this by changing a column's type.

SQLSetPos and SQLBulkOperations read past the buffer. SQLSetPos with SQL_UPDATE and SQLBulkOperations with SQL_ADD read a column bound as SQL_C_DEFAULT as a different C type from the one the fetch stores into it. This happened for a money column and for a column whose type the table's owner changed in another session. They sent the bytes after the buffer to the server, where the owner could read them back from the table.

NULL dates in a row array. With the NULL date option (AB=0x8), the driver fetched a NULL date into a column-wise bound array. It found each row's element from BufferLength, not from the element size. A NULL in the second or a later row wrote zeros past the array or over another row. Any user who can store a NULL date in a table the application reads could cause this.

NULL timestamps as SQL_C_DEFAULT. With the same option, a NULL in a timestamp column bound as SQL_C_DEFAULT cleared only the date fields of the structure. The time fields kept the bytes the buffer held before, such as the values of an earlier row. This case does not write past the buffer.

SQLSpecialColumns. With SQL_BEST_ROWID, two result columns that ODBC defines as Smallint were returned as 4-byte integers. An application that bound them as SQL_C_DEFAULT to SQLSMALLINT variables had 2 bytes written past each variable. A hostile server could write more.

This is fixed in psqlODBC 18.00.0010.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159037

### CVE-2026-159038 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T15:18:08.067
- Description: An application may use one connection from several threads, each with its own statement handle. In the cases below the driver did not lock the data that the threads share. Two threads could free the same memory, or one could read memory that the other had freed, so the application could crash or have its memory changed. In two cases rows were lost while every call and the commit reported success. These cases need a driver manager that does not serialize the calls on a connection, such as unixODBC without Threading=2.

Another thread's rollback state. A call that does not send a query, such as SQLGetData on a row already fetched, took the rollback state of the statement another thread was executing. When the call failed, it could roll back the other thread's transaction while that thread's calls and its commit returned success, or send its rollback while the other thread was using the connection.

Diagnostics after a lost connection. After the connection was lost, SQLCancel and other statement functions replaced a statement's diagnostics without the statement's lock, and two threads could free the same message. A server or a network peer that closes the connection could cause this in an application that calls SQLCancel from another thread.

The cached column list of a table. With Parse=1, the driver replaced its cached column list for a table while statements on other threads read it. A statement on another thread could then write past the memory it had allocated for its columns. The owner of such a table could cause this by adding columns to it.

Settings that the server reports. A statement was scanned for parameter markers while another thread's query could receive a new value of a reported setting, which freed the memory being read. A view or function that changes such a setting could cause this.

Closing cursors at the end of a transaction. A commit or rollback closes the cursors of every statement of the connection, while the thread that owns a statement could be closing the same cursor. Both threads then freed the cursor's name, which could fail the commit and crash the application.

The connection's error message. A statement's diagnostics copied the connection's error message while another thread freed it. SQLGetDiagRec could return text from another use of that memory, such as the SQL of another thread's statement.

A parameter array interleaved with another thread's statement. With autocommit off, SQLExecute released the connection while its savepoint stayed in use. A statement on another thread could run between two rows of a parameter array. When it failed, its rollback removed the rows inserted so far, although SQLExecute reported every row as inserted and the commit succeeded.

The table name kept for SELECT @@IDENTITY. Two threads that inserted at the same time could free the same memory twice.

The XA library for MSDTC (Windows). pgxalib searched its table of resource managers without the lock that guards it, and could read freed memory or crash the MSDTC process. xa_close could also free the entry of a resource manager while a call on another thread was using it.

This is fixed in psqlODBC 18.00.0010.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159038

### CVE-2026-159039 — HIGH (CVSS: 8.1)

- Published: 2026-12-24T15:18:08.260
- Description: The driver keeps the rows and the keys of a scrollable or updatable cursor in caches of its own. In the cases below it read or wrote outside those caches, freed one of them twice, or used one after it was freed. The application can crash, its memory can be changed, and a fetch can return other memory of the process as column data. Some cases need a hostile server, or someone on the network who poses as the server on a connection without sslmode=verify-full. Others need only a database user who can change the tables that the application reads.

A forged row count for a backward scroll. With UseDeclareFetch=1, the driver accepted a reply in which the cursor had moved more rows than the driver asked for. A hostile server could make SQLFetchScroll return wrong rows or other memory of the process as column data, or crash the application.

A failed move to the end of a result. With UseDeclareFetch=1, when the move that finds the end of a result failed, the driver continued as if it had succeeded. A hostile server could make the driver write past its row cache or free it twice. Without a hostile server, a query that failed at a later row returned the last row read so far as the last row of the result.

Going back to the first rowset of a keyset-driven cursor. After an update or delete through the cursor was rolled back, a fetch of the first rowset could write before the start of the driver's row cache and free a value it read from there. This needs a table whose rows the driver caches only in part: one with an int4 serial or identity key, with OIDs, or with an inheritance child.

A cursor that a rollback closed after rows were added through it. With UseDeclareFetch=1, the driver could keep using a cursor that a rollback of the whole transaction had closed. A later SQL_ADD wrote past the end of the driver's keyset, and SQL_UPDATE or SQL_DELETE changed a different row from the one the application showed.

A result without data columns. When the result of a keyset-driven cursor had only the key columns that the driver adds, a fetch freed the row cache twice and aborted the application. Another session can cause this by dropping all columns of a table with an inheritance child, and so can a hostile server.

SQLSetPos after a change of the rowset size. When the application changed the rowset size after a fetch, SQLSetPos used the new size. SQL_REFRESH wrote past the application's bound arrays, and SQL_UPDATE and SQL_DELETE changed rows outside the rowset.

SQLBulkOperations on a read-only cursor. SQL_ADD and SQL_UPDATE_BY_BOOKMARK on a cursor that the driver had made read-only, such as one for a query that starts with WITH, could crash the application, or could send the INSERT or UPDATE before they failed.

A failed reload of the rows of a keyset-driven cursor. When the driver failed to read some rows again, the cursor was left with only the rows of the failed reply. Positioned operations then acted on rows other than the ones the application had been shown, and a later fetch could read past the driver's keyset and crash the application. A database user who can insert a row that makes an expression of the query fail could cause this.

This is fixed in psqlODBC 18.00.0010.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159039

### CVE-2026-159508 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T16:19:06.233
- Description: RuView wifi-densepose-sensing-server 0.3.1 through 0.3.4 contains a missing authentication vulnerability in the require_bearer() middleware that leaves streaming endpoints unprotected when RUVIEW_API_TOKEN is set. Unauthenticated network attackers can connect to /ws/sensing or the exempted /api/v1/stream/pose endpoint to read live presence, pose and vital-sign streams.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159508

### CVE-2026-159510 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T16:19:06.710
- Description: treg (tools-registry) 0.1.0 before 0.28.0 contains an argument injection vulnerability in run_tool_server() that allows authenticated org members to execute commands by bypassing catalog deny patterns. Attackers with tool-registration rights can send POST /run with subcommands like doppler run to an allow-listed CLI, launching arbitrary programs as the treg server user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159510
