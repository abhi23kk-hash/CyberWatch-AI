# Critical Vulnerability Watch

Generated: 2026-12-06 13:48 UTC
Records included: 46

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-138227 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T14:17:01.897
- Description: A vulnerability was found in D-Link R95 1.04B04Beta. This affects the function SetTimeSettings of the file /bin/ssi of the component DHMAPI. Performing a manipulation of the argument TZLocation results in os command injection. Remote exploitation of the attack is possible. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138227

### CVE-2026-138274 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T14:17:02.080
- Description: A weakness has been identified in Tenda W12 3.0.0.7. The affected element is the function loginCheck of the file /bin/httpd of the component Web Management Interface. This manipulation causes improper authentication. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138274

### CVE-2026-138374 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T14:17:03.563
- Description: AsyncSSH 2.7.0 before 2.24.2 contains an argument injection vulnerability that allows attackers supplying host or user names to add arguments to the local proxy program by embedding whitespace or quote characters substituted into %h, %n or %r ProxyCommand tokens before splitting. Attackers can inject an -o option into the common ssh -W %h:%p bastion ProxyCommand to make the local ssh client run attacker-chosen commands as the application user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138374

### CVE-2026-138376 — HIGH (CVSS: 7.4)

- Published: 2026-11-29T14:17:03.960
- Description: AsyncSSH 1.13.1 before 2.24.2 contains an improper authentication vulnerability in SSHConnection._match_known_hosts that accumulates trusted client host keys across host-based authentication attempts on one connection. With trust_client_host enabled, attackers holding one known client host's private key can retry naming another known host and log in as users authorized only from that host.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138376

### CVE-2026-138377 — HIGH (CVSS: 7.6)

- Published: 2026-11-29T14:17:04.123
- Description: AsyncSSH 1.13.1 before 2.24.2 contains an improper certificate validation vulnerability that allows remote clients to authenticate as users by abusing X.509 certificates matched in known_client_hosts. Attackers can make a failed host-based authentication attempt with any host key, adding host-only CA certificates to the trust anchors, then authenticate using user certificates issued under those CAs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138377

### CVE-2026-138378 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-29T14:17:04.280
- Description: react-native-pure-jwt before 3.1.1 on Android contains a signature verification bypass vulnerability that allows unauthenticated attackers to forge tokens because RNPureJwtModule decode() calls JJWT parse() without algorithm pinning. Attackers can craft a token with header alg none and an empty signature to have arbitrary claims accepted as verified, forging identities or roles.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138378

### CVE-2026-138278 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T15:16:56.913
- Description: A flaw has been found in D-Link DIR-X1860Z 1.0.7.260821.161908. This impacts the function hexString2bin of the file liblubus.so of the component routerd. Executing a manipulation of the argument key_index can lead to stack-based buffer overflow. The attack can be launched remotely. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138278

### CVE-2026-138279 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T15:16:58.010
- Description: A vulnerability has been found in D-Link DIR-X1860Z 1.0.7.260821.161908. Affected is an unknown function of the file /www/cgi-bin/telnet. The manipulation of the argument x leads to os command injection. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138279

### CVE-2026-138280 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T15:16:58.200
- Description: A vulnerability was found in Tenda FH1201 1.2.0.19(946). Affected by this vulnerability is the function authSecurityHandler of the file /login.asp. The manipulation results in improper authentication. The attack may be launched remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138280

### CVE-2015-20131 — HIGH (CVSS: 7.1)

- Published: 2026-11-29T16:17:50.200
- Description: D-Link DIR-820L rev A before 1.06B02 and rev B before 2.03B01 contain a missing authentication vulnerability in the ncc2 tftpd_ready hook that lets unauthenticated attackers start a TFTP server. Attackers can request tftpd_ready.txt over HTTP, then download /var/tmp/cfg.txt via TFTP to obtain plaintext admin credentials and gain router control.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2015-20131

### CVE-2017-20292 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T16:17:51.280
- Description: Cerio DT-300N CenOS 3.0 firmware through 1.1.12 and WP-300N CenOS 3.0 firmware through 1.0.4 contain an undocumented operator web account whose password falls back to 1234 when no OP_password value is configured, which is the case in the factory configuration. The account is not listed in the vendor manual and the management interface provides no field to change its password. Attackers can authenticate to the web management interface as operator, which Save.cgi handles with root-equivalent rights, to replace the root password, change management services, and reach the ping handler affected by CVE-2018-18852.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2017-20292

### CVE-2026-138282 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T16:17:51.550
- Description: A vulnerability was identified in Tenda FH1201 1.2.0.19(946). This affects the function TendaAte of the file /goform/ate. Such manipulation leads to stack-based buffer overflow. The attack can be executed remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138282

### CVE-2026-138284 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T16:17:54.677
- Description: A weakness has been identified in Tenda FH1201 1.2.0.19(946). This issue affects the function authSecurityHandler of the file /bin/httpd of the component Login Authentication Handler. Executing a manipulation of the argument mitUSERNAME can lead to stack-based buffer overflow. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138284

### CVE-2026-138285 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T16:17:55.013
- Description: A security vulnerability has been detected in Tenda FH1201 1.2.0.19(946). Impacted is the function webCgiGetUploadFile of the file /cgi-bin/UploadCfg of the component Httpd Service. The manipulation of the argument boundary leads to stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138285

### CVE-2026-138382 — HIGH (CVSS: 7.3)

- Published: 2026-11-29T16:17:55.203
- Description: Open Asset Import Library (assimp) 5.3.0 through 6.0.6 contains a use-after-free and double free vulnerability in the IRR importer (IRRLoader.cpp) caused by stale camera and light pointers. Attackers can supply a crafted .irr file with camera or light nodes to applications reusing an Importer instance, corrupting heap memory to cause crashes or potentially code execution.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138382

### CVE-2026-138286 — CRITICAL (CVSS: 10.0)

- Published: 2026-11-29T17:17:27.180
- Description: A vulnerability was detected in ComputerUseAgent AutoCua up to 0.1.9. The affected element is the function _is_owner_chat of the file AutoCua/mac/remote_connection/telegram/service.py of the component Telegram Remote-Control Service. The manipulation results in improper authentication. It is possible to launch the attack remotely. Upgrading to version 0.2.0 is sufficient to fix this issue. The patch is identified as c3191faadf0922f0a446196a0f4aec6877431a6f. It is advisable to upgrade the affected component.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138286

### CVE-2026-138287 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T17:17:28.297
- Description: A flaw has been found in D-Link DSL-2640B 3.0.6.0.41. The impacted element is the function cgiPortMapQrySwitch of the file portmapcfg.cmd of the component Endpoint. This manipulation of the argument pmapCfgName causes os command injection. The attack can be initiated remotely. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138287

### CVE-2026-138288 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T17:17:28.480
- Description: A vulnerability has been found in D-Link DSL-2640B 3.0.6.0.41. This affects the function cgiWanCfg of the file /wancfg.cmd. Such manipulation of the argument ifname leads to os command injection. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138288

### CVE-2026-138289 — HIGH (CVSS: 8.6)

- Published: 2026-11-29T17:17:28.667
- Description: A vulnerability was found in D-Link DSL-2640B 3.0.6.0.41. This impacts the function SecCfgMngr::setDmzHost of the component DMZ Host Handler. Performing a manipulation of the argument address results in os command injection. The attack may be initiated remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138289

### CVE-2026-138290 — CRITICAL (CVSS: 9.3)

- Published: 2026-11-29T18:17:07.420
- Description: A vulnerability was determined in D-Link DSL-2640B 3.0.6.0.41. Affected is the function scoutflt/scinflt of the component IP Filter. Executing a manipulation of the argument srcAddr can lead to os command injection. The attack may be launched remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138290

### CVE-2026-138408 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T18:17:08.923
- Description: In Forgejo before 15.0.12 and 16.x and 17.x before 17.0.2, email_verified can be spoofed, sometimes leading to account takeover in external services that rely on Forgejo for authentication. It allows an authenticated user to set an unverified secondary email address as their primary email address when [service] REGISTER_EMAIL_CONFIRM is enabled. Although the web UI hides the "Make primary" button for unverified addresses, the backend POST /user/settings/account/email handler (EmailPost in routers/web/user/setting/account.go) and MakeEmailAddressPrimary in services/user/email.go did not check whether the email address was activated. Because Forgejo's OpenID Connect (OIDC) provider derives the email_verified claim from user.IsActive rather than the primary email address's activation state, an attacker can obtain signed ID tokens asserting email_verified: true for an arbitrary unverified email address, and potentially take over accounts on external relying parties that match users by verified email.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138408

### CVE-2026-138406 — HIGH (CVSS: 7.3)

- Published: 2026-11-29T19:17:02.237
- Description: psqlODBC uses pgenlist.dll, which is installed with the driver, for MSDTC enlistment. It loads the DLL the first time an application enlists. On builds made with Visual C++ 14 or later, it loaded the DLL by name, not by its path. Windows then searched the application's directory, the current directory and the directories on PATH, and none of them is where the driver installs pgenlist.dll.

So another local user who could write to one of those directories could put their own pgenlist.dll there. The next time the application enlisted in MSDTC, that DLL's code ran in the application, under the application's account. On a server, that account can have more privileges than the attacker's own.

An application that never sets SQL_ATTR_ENLIST_IN_DTC does not load pgenlist.dll and is unaffected. Only the Windows builds of the driver use pgenlist.dll.

Versions up to and including psqlODBC 18.00.0007 are affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138406

### CVE-2026-104376 — HIGH (CVSS: 7.7)

- Published: 2026-11-29T21:17:01.013
- Description: The kernel object core framework (kernel/obj_core.c) linked every participating kernel object (semaphores, mutexes, message queues, stacks, pipes, events, and so on) into a per-type singly linked list through a sys_snode_t embedded in the object itself. k_obj_core_link() appended the object with sys_slist_append(), and nothing ever unlinked these objects except threads. When an object's storage was freed, went out of scope, or was reused while it was the list tail, the list kept pointing into dead memory. The next k_obj_core_init_and_link() (for example from k_sem_init()) then wrote a pointer through that stale node. Re-initializing the current tail object also made the list self-referential, so k_obj_type_walk_locked() / k_obj_type_walk_unlocked() loop forever.

When CONFIG_OBJ_CORE, CONFIG_USERSPACE and CONFIG_DYNAMIC_OBJECTS are all enabled, an unprivileged user-mode thread can trigger this through system calls alone. It allocates a semaphore with k_object_alloc(), initializes it with k_sem_init(), and releases it with k_object_release(). unref_check() then frees the object without unlinking it, and the thread's next k_sem_init() makes the kernel write a kernel pointer into the freed (and possibly reallocated) kernel heap chunk. In kernel-only builds with CONFIG_OBJ_CORE enabled, the same defect corrupts memory during ordinary operation, because k_work_flush() and k_work_cancel_sync() initialize semaphores on the caller's stack.

The result is supervisor-mode memory corruption that crosses the userspace isolation boundary. It can crash the system, corrupt unrelated kernel objects that reuse the freed memory, or hang any walker of the object-core lists. CONFIG_OBJ_CORE is disabled by default. The fix replaces the intrusive lists with a kernel-owned registry keyed by object address, so the code no longer writes into registered objects' storage.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104376

### CVE-2026-104378 — HIGH (CVSS: 8.8)

- Published: 2026-11-29T21:17:01.310
- Description: The Synopsys DesignWare I3C controller driver (drivers/i3c/i3c_dw.c) builds one command descriptor per target when issuing a direct CCC in dw_i3c_do_ccc(). It stored payload->targets.num_targets in xfer->ncmds and filled xfer->cmds[i] for every target without checking the count against the size of the cmds[] array (DW_I3C_MAX_CMD_BUF_SIZE, 16 entries). A direct CCC with more than 16 targets wrote command descriptors past the end of struct dw_i3c_xfer, which is embedded in the driver's per-instance struct dw_i3c_data.

i3c_do_ccc() is a system call. On builds with CONFIG_USERSPACE, a user-mode thread that has been granted access to the I3C controller device can supply the payload. In released versions the z_vrfy_i3c_do_ccc() handler only checked that the caller's target array was accessible user memory and placed no upper bound on num_targets; the driver therefore performed the out-of-bounds writes in supervisor mode. The only requirement for each target is an address the controller already knows (the same address may be repeated), and the writes happen before any bus transaction.

The overflowing descriptors contain values the caller largely controls (data length, defining byte, CCC id, a user buffer pointer and transfer lengths). They overwrite the rest of the driver data, including the device-index table, the deftgts_work work item and device pointer when both controller and target roles are enabled, and any memory that follows. This lets an unprivileged thread corrupt kernel memory, which can lead to privilege escalation or denial of service. In-kernel callers in the tree only issue single-target direct CCCs, so builds without CONFIG_USERSPACE are only exposed to their own application code.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-104378

### CVE-2026-105415 — HIGH (CVSS: 7.0)

- Published: 2026-11-29T21:17:01.883
- Description: The Espressif MCPWM PWM driver (drivers/pwm/pwm_mc_esp32.c) indexed its per-channel configuration array config->channel_config[] with the caller-supplied channel_idx in mcpwm_esp32_set_cycles() without any bounds check; the existing if (!channel) test can never fail. The driver then wrote channel->freq, channel->duty and channel->inverted through the out-of-bounds element and used out-of-bounds timer_id/operator_id/generator_id values to index MCPWM hardware registers.

pwm_set_cycles() is a system call, and neither z_vrfy_pwm_set_cycles() nor z_impl_pwm_set_cycles() validates the channel. With CONFIG_USERSPACE enabled on an Espressif RISC-V SoC with PMP (ESP32-C6, and ESP32-C5 in later code), an unprivileged user-mode thread that has been granted access to the MCPWM device can pass an arbitrary channel number and cause the kernel-mode driver to write outside the array.

The configuration object is a writable static in kernel RAM, so this gives a user thread a partially controlled kernel memory write (and stray peripheral register writes), which can crash the system and may be leveraged for privilege escalation. Builds without CONFIG_USERSPACE are not affected in a security sense, since only trusted code can call the driver. The fix adds a channel bounds check to mcpwm_esp32_set_cycles().
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-105415

### CVE-2026-130477 — HIGH (CVSS: 8.8)

- Published: 2026-11-29T21:17:02.033
- Description: In the kernel's user-mode object management, unref_check() in kernel/userspace/userspace.c frees a dynamically allocated kernel object as soon as its permission bitmap becomes empty. It does not check the object type or whether the kernel still uses the object. k_thread_create() keeps pointers to a dynamic struct k_thread (from k_object_alloc(K_OBJ_THREAD)) and a dynamic stack (from k_object_alloc_size(K_OBJ_THREAD_STACK_ELEMENT, ...) or k_thread_stack_alloc() with K_USER) for the whole life of the thread, but nothing in the bitmap records this. z_thread_user_init() gives the new thread permission on its own thread object only, not on its stack. When the thread terminates, halt_thread() calls z_thread_release(), and its z_thread_user_exit() drops all of the thread's permissions. If that leaves the bitmap empty, the thread's own struct k_thread (and a stack it holds the last permission on) is freed before the abort path and the context switch are done with it.

Any user thread with a resource pool can trigger this through syscalls it is allowed to make. If it creates a thread on a dynamic stack and then calls k_object_release() on the stack, or exits, the stack block is freed while the child still runs on it. With CONFIG_GEN_PRIV_STACKS that block also holds the privileged stack and z_stack_data, and the child keeps user-mode access to it. Once the creator has released a dynamic thread object, the thread itself can call k_object_release() on its own thread object and free its struct k_thread while it is running. z_vrfy_k_object_release() checks only that the caller holds permission on the object. If the creator has dropped its permissions, the child's ordinary termination frees the thread object inside halt_thread(). The kernel then still reads and writes the freed memory: thread->stack_obj, the thread state, swap_retval and switch_handle, and CPUs waiting for the halt spin on it. On SMP builds, another CPU can reallocate the memory in that window. All of this needs CONFIG_USERSPACE and CONFIG_DYNAMIC_OBJECTS.

Freed blocks go back to the thread's resource pool, which also serves later kernel allocations such as other dynamic kernel objects and their metadata. A user thread can then read and write kernel heap memory it was never granted, overwrite kernel data later placed there, or control the contents of a struct k_thread that the scheduler still uses. This breaks kernel integrity (P1) and user-mode isolation (P2) from an unprivileged user thread. The supervisor-only k_object_free() states that it is not exposed to user mode because the kernel cannot tell whether an object is still in use, and k_thread_stack_free() refuses to free a stack in use. Dropping permissions gets around both.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130477

### CVE-2026-138311 — HIGH (CVSS: 8.7)

- Published: 2026-11-29T21:17:02.387
- Description: A weakness has been identified in RT-Thread 5.3.0. This impacts the function get_rx_value64_of of the file components/dfs/dfs_v1/filesystems/9pfs/dfs_9pfs.c of the component 9PFS Filesystem Driver. This manipulation causes incorrect type conversion. Remote exploitation of the attack is possible. Patch name: 47831b738626b93c6d5700f41b7d52f9253f9625. It is recommended to apply a patch to fix this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138311

### CVE-2026-130488 — HIGH (CVSS: 8.8)

- Published: 2026-11-29T22:18:15.110
- Description: PAGI::FastAPI versions from 1.0.0 before 1.4.0 for Perl serve requests without registered authentication or CSRF middleware in applications built with to_app.

add_middleware keeps middleware objects in a separate stack. These include PAGI::Middleware classes such as Auth::Basic, and the CSRF middleware that enable_csrf installs. to_app, the entry point the documentation deploys with, never applies that stack, and nothing warns that the middleware does not run. Middleware registered as a code reference is unaffected.

A remote attacker can call protected routes without credentials and forge cross-site state-changing requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130488

### CVE-2026-138257 — HIGH (CVSS: 7.5)

- Published: 2026-11-29T23:17:00.347
- Description: HTTP::Message::Signature versions before 0.0.4 for Perl do not limit the number of public keys read from a signatures directory.

The directory is fetched from the host named in the request's Signature-Agent header. Every key in it is decoded and kept, and verify searches all of them for the signature's keyid.

A remote client can point the verifier at a directory holding a very large number of keys, using memory and CPU for each request it verifies.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138257

### CVE-2026-138258 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-29T23:17:00.477
- Description: HTTP::Message::Signature versions before 0.1.1 for Perl download public keys from a client-named host without a response size limit.

To verify a request, the module fetches the signatures directory from the host named in the Signature-Agent header. The default user agent sets no maximum response size, so the whole response is read into memory.

A remote client can send a signed request naming its own server, which then returns an arbitrarily large response and exhausts the verifier's memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138258

### CVE-2026-138259 — HIGH (CVSS: 7.5)

- Published: 2026-11-29T23:17:00.597
- Description: HTTP::Message::Signature versions from 0.1.0 before 0.1.1 for Perl decompress a downloaded signatures directory without a size limit.

The directory is fetched from the host named in the request's Signature-Agent header and decoded according to the response's Content-Encoding, with no limit on the decoded size.

A remote client can name a server that returns a small compressed response which expands to exhaust the verifier's memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138259

### CVE-2026-138444 — HIGH (CVSS: 8.4)

- Published: 2026-11-29T23:17:01.717
- Description: CHGNet through 0.4.2 contains an insecure deserialization vulnerability that allows attackers to execute code because CHGNet.from_file() calls torch.load() with weights_only=False. Attackers can supply a crafted .pth.tar model file containing a pickle __reduce__ gadget to execute code with the privileges of the user loading it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138444

### CVE-2026-138445 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-29T23:17:01.870
- Description: Umami through 3.5.0 contains an sql injection vulnerability that allows share token holders or authenticated users to inject SQL by supplying a crafted prefix field in Reports API object filters. Attackers can send crafted filters to /api/reports/ endpoints, which getFilterQuery concatenates unquoted into Postgres WHERE clauses, to read or modify data beyond the requested website.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-138445

### CVE-2026-124292 — HIGH (CVSS: 7.8)

- Published: 2026-11-30T00:17:57.770
- Description: Net::Server versions through 2.018 for Perl allow the run-as account to take ownership of any file via a symlink at the log or pid file path, which is opened and chowned as root at startup.

A server started as root with a user to drop to opens log_file, pid_file and, in Net::Server::HTTP, access_log_file before the drop, then chowns each path to the run-as user. Both the open and the chown follow a symlink. Root creates a missing target, or opens an existing one for the log files, and the chown hands it to the run-as account.

An account that can write to the directory holding these files, typically the run-as account itself, gains ownership of any file it links to at the next start as root.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124292

### CVE-2026-124294 — CRITICAL (CVSS: 9.8)

- Published: 2026-11-30T00:17:58.000
- Description: Net::Server versions through 2.018 for Perl admit unlisted clients when an allow rule contains top-level alternation, as allow_deny anchors only the first and last branch.

Each allow and deny rule is matched against the peer address, and against the peer hostname under reverse_lookups, as /^$_$/. In a rule with an ungrouped |, the ^ binds to the first branch and the $ to the last, so the rule 10\.0\.0\.1|10\.0\.0\.2 matches any address that starts with 10.0.0.1 or ends with 10.0.0.2.

A remote client at an address the operator never listed, such as 10.0.0.15 or 110.0.0.2, passes the allow check. Under double  reverse_lookups, a hostname rule of the same shape also admits a PTR name such as a.example.attacker.test.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124294

### CVE-2026-124295 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:58.110
- Description: Net::Server::PSGI versions through 2.018 for Perl allow one malformed request to kill a worker or stop a single-process server, as process_request re-throws the error after sending a 500 response.

When header parsing or the application dies, process_request sends the 500 response and then dies with the same error. Nothing above it catches the error without re-throwing it: a PreFork child exits, and the Single server type, whose accept loop has no eval, ends the server.

A remote attacker can kill one worker per request under PreFork, the default server type, for example with an unknown method such as FOO, and can stop a Single server outright.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124295

### CVE-2026-124296 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T00:17:58.223
- Description: Net::Server::HTTP versions through 2.018 for Perl allow a single request to abort a worker with out-of-memory via the client's Content-Length used as a read size in exec_cgi.

exec_cgi forwards the request body to the CGI script with read() calls sized by the Content-Length header. Perl grows the buffer to that size before reading, so a request declaring a huge length aborts the worker with an out-of-memory error that no eval can catch.

The same loop never treats a 0 return from read() as end of input. When the client closes its side before sending the declared body, the remaining length stays unchanged and the loop spins at full CPU until the request times out.

Any server that dispatches requests to a CGI script, including an app target given as an executable, is affected.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124296

### CVE-2026-124297 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:58.337
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl skip client certificate verification by silently ignoring the verify mode, CA and cipher list options.

SSL_verify_mode, SSL_ca_file, SSL_ca_path and SSL_cipher_list are accepted as configuration and stored on the socket, but bind_SSL applies only the key and certificate files to the TLS context. Nothing warns that the other options have no effect. Net::Server::Proto::SSL honours the same option names.

A server configured to require client certificates completes the handshake with any client and serves it without one. A restricted cipher list falls back to the OpenSSL default.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124297

### CVE-2026-124298 — HIGH (CVSS: 8.8)

- Published: 2026-11-30T00:17:58.447
- Description: Net::Server versions through 2.018 for Perl keep root's group privileges after the privilege drop when user is set without group.

When group is not set, post_bind defaults it to the current group list. In a server started as root that list is root's own, so the gid change is skipped and only the uid changes. The real, effective and saved gid stay 0, and the supplementary groups of the starting process are kept. The documentation says group defaults to nobody.

Code running in the server after the drop, such as a compromised request handler, keeps access to files open to group 0 and to root's supplementary groups.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124298

### CVE-2026-124299 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T00:17:58.563
- Description: Net::Server versions through 2.018 for Perl allow file access outside the chroot jail via relative paths when post_bind calls chroot without chdir.

The working directory stays wherever the server was started, outside the new root. Relative paths, and paths climbing from it with .., resolve against the real filesystem.

A request handler that opens a request-influenced relative path can read or write files outside the jail with the run-as user's permissions, which the chroot option exists to prevent.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124299

### CVE-2026-124301 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:58.793
- Description: Net::Server::HTTP versions through 2.018 for Perl allow process exhaustion via a forked child that returns to the accept loop when a trusted script dies in exec_trusted_perl.

exec_trusted_perl forks and the child loads the script with require. When the script dies before any header is sent, the child re-throws the error instead of exiting. The error unwinds into the request handler the child inherited from the worker, which sends a 500 response and returns to the accept loop. The child is now an extra worker that the server never forked, counts or signals, and it keeps running after the server is stopped.

Under the PreFork and Single server types, every request the script rejects with die adds one such process, past max_servers. Each extra worker inherits the failed require, so it fails later requests for that script and spawns another.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124301

### CVE-2026-124303 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:59.020
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl allow a remote client to kill the server process by ending a connection without a clean TLS session, via stale OpenSSL errors that close treats as fatal.

Read and write failures are classified with Net::SSLeay::get_error, which leaves the OpenSSL error queue as it is. When the connection is closed after the request, close dies if the queue holds any error, and the exception ends the process. A handshake that fails during post_accept dies the same way. Connections rejected by the allow and deny rules are closed through the same path.

A remote client that sends plaintext or a malformed handshake, or with OpenSSL 3 simply connects and closes, kills the PreFork worker handling it or stops a Single server.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124303

### CVE-2026-124304 — HIGH (CVSS: 7.5)

- Published: 2026-11-30T00:17:59.130
- Description: Net::Server::Proto::SSLEAY versions through 2.018 for Perl allow a remote client to hold a server process at full CPU by disconnecting, via a getline that returns an empty string instead of undef at end of stream.

getline ignores the failure status of the underlying read, so once the peer has closed the connection every call returns a defined empty string. STDIN is tied to the client, so a handler that reads with while (<STDIN>), as the default process_request does, never sees end of file and loops without blocking. The default handler re-arms its 30-second alarm on every pass, so the alarm never fires.

A client that completes a TLS handshake and disconnects keeps one server process busy indefinitely, and repeating this takes every process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124304

### CVE-2026-124306 — CRITICAL (CVSS: 9.4)

- Published: 2026-11-30T00:17:59.357
- Description: Net::Server::HTTP versions through 2.018 for Perl allow a remote client to reach an app handler that a reverse proxy blocks, via dot segments that app dispatch does not remove.

The app setting maps path prefixes to CGI scripts or code references. Dispatch matches each prefix against the request path as received, without removing "." and ".." segments, so GET /admin/../pub runs the handler configured for /admin.

Where a reverse proxy enforces access rules on the normalised path and forwards the original request path, a remote client can run a handler the proxy was meant to block.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-124306

### CVE-2026-132784 — HIGH (CVSS: 7.6)

- Published: 2026-11-30T00:17:59.480
- Description: Improper Certificate Validation (CWE-295) and Improper Authentication (CWE-287) in server TLS session resumption (ServerSessionContext and NativeSsl) in Google Conscrypt versions prior to 2.10.0 (Maven packages org.conscrypt:conscrypt-openjdk-uber, org.conscrypt:conscrypt-openjdk, and org.conscrypt:conscrypt-android) allow a remote client to bypass per-connection client certificate trust verification or mTLS client-authentication requirements via TLS 1.2 session resumption (session IDs or session tickets) or TLS 1.3 session tickets when a server shares a single SSLContext across SSLEngine or SSLSocket connections with distinct trust policies. Previously, all server connections created from the same SSLContext inherited a single static session ID context, permitting BoringSSL to resume sessions across connections with different SNI hostnames, client-authentication modes (NONE, WANT, NEED), or endpoint identification algorithms without re-invoking TrustManager verification. Conscrypt 2.10.0 resolves this by binding a SHA-256 digest of the connection's canonicalized SNI hostname, enforced client-authentication mode, and endpoint identification algorithm via SSL_set_session_id_context; servers whose client trust policy varies on other attributes (such as port, source IP, or ALPN) must use separate SSLContext instances.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132784

### CVE-2026-135843 — CRITICAL (CVSS: 9.1)

- Published: 2026-11-30T00:17:59.663
- Description: Net::Server::PSGI versions through 2.018 for Perl allow a client that stops reading a response to hold a server process indefinitely, as the timeout_idle alarm cannot end a blocked write.

process_request bounds each request with an alarm whose handler dies, and print_psgi_body writes the response to the blocking client socket. When the alarm interrupts a write that has already sent part of its buffer, perl's I/O layer returns the partial count without running the handler and blocks again on the rest, so the handler runs only once the write ends.

A remote attacker who requests a response larger than the socket buffers and then stops reading holds one server process per connection. Enough such connections to reach max_servers stop the server from answering new requests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135843
