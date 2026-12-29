# Critical Vulnerability Watch

Generated: 2026-12-29 12:54 UTC
Records included: 36

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-125632 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T13:19:07.403
- Description: A **heap-based buffer over-read** vulnerability has been found in the _svcctl_QueryServiceStatusEx function in srv_svcctl_nt.c of the svcctl service in the **Samba** package. The server stores the service status in a short internal buffer, and the reply sends the full length the client requested from that buffer. A network attacker or user can connect to the server without an account and request the status of a built-in service. When that request asks for more than 36 bytes, up to 8192 bytes, the reply includes the service status and a limited amount of other memory from the process that handled the request. This discloses that memory to the attacker which may include sensitive data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125632

### CVE-2026-132203 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T13:19:07.707
- Description: A flaw was found in QEMU's xHCI controller. A transfer completion write made by the controller itself — an MSI-X message or a DMA bounce-buffer write-back — can reach the Bridge Control register of the PCIe root port above it, triggering a secondary bus reset that runs synchronously inside the controller's own processing. The reset frees the endpoint and transfer state the interrupted code still uses, resulting in a use-after-free.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-132203

### CVE-2026-137819 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T13:19:07.973
- Description: Missing authentication for critical function vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Kütüphane Otomasyonu allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Yordam Kütüphane Otomasyonu: from 22.1 before 22.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137819

### CVE-2026-144214 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T13:19:08.533
- Description: A flaw was found in QEMU's e1000 network device. In PHY loopback mode a transmitted frame is received synchronously, and the receive path writes the payload to a guest-chosen address. A privileged guest can point the receive descriptor at the PCIe root port's Slot Control register, which unplugs and frees the e1000 device while the receive path is still running, resulting in a use-after-free.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144214

### CVE-2026-147195 — HIGH (CVSS: 8.2)

- Published: 2026-12-22T13:19:09.493
- Description: Improper input validation in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows an unauthenticated attacker to cause a denial of service for authenticated users via memory exhaustion.
Users are recommended to upgrade to version 3.5.4, which fixes this issue.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-147195

### CVE-2026-148665 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T13:19:11.093
- Description: A flaw was found in QEMU's virtio-pci implementation. Virtio writes guest-chosen data to guest-chosen addresses as part of normal completion: writable descriptors are written back and the used ring is updated. A privileged guest can point either at the Slot Control register of the PCIe root port the device sits behind; with native hot-unplug, QEMU unrealizes the device synchronously from inside the code still servicing it, and the completion path then uses freed state, resulting in a use-after-free.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-148665

### CVE-2026-151211 — HIGH (CVSS: 7.7)

- Published: 2026-12-22T13:19:11.330
- Description: Sylius MCP Server Plugin is vulnerable to Server-Side Request Forgery (SSRF) in its MCP endpoint. The plugin builds the Sylius Shop API address from the Host header of incoming requests and follows returned image URLs without restricting the destination. An unauthenticated remote attacker can make the server send requests to a destination of their choice and read the responses, leading to disclosure of information from internal systems. With the default settings the attacker chooses the port on local host names (localhost, 127.0.0.1, [::1]). When the allowed hosts check is disabled or a forwarded host header is trusted, the attacker chooses any host, including other containers and metadata endpoints.


This issue was fixed in version 0.4.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151211

### CVE-2026-151213 — HIGH (CVSS: 7.4)

- Published: 2026-12-22T13:19:11.653
- Description: Sylius Admin MCP Server Plugin is vulnerable to Open Redirect in its OAuth authorization flow. The  public OAuth Dynamic Client Registration endpoint accepts any HTTPS redirect URI without validation. An unauthenticated attacker can register a client with a redirect URI under their control and get an administrator with the ROLE_API_ACCESS role into opening an authorization link and approving it. The attacker then receives the authorization code and can exchange it for access and refresh tokens that act as that administrator, gaining read and write access to the Admin API.


This issue was fixed in version 0.2.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151213

### CVE-2026-151215 — HIGH (CVSS: 7.7)

- Published: 2026-12-22T13:19:11.957
- Description: SyliusGridBundle is vulnerable to SQL injection in its Doctrine DBAL grid driver. The driver builds IN and NOT IN conditions by putting filter values from the request directly into the SQL text instead of binding them as parameters. An attacker who can open a grid using this driver (or anyone, if such a grid is on a page that needs no sign-in) can change the SQL query with a crafted request and read data from any table the database user can access; where the database allows multiple statements, they can also modify or delete data or run expensive queries. Only applications that define their own grids on the doctrine/dbal driver are affected; the grids shipped with Sylius use the Doctrine ORM driver, which is not affected.


This issue was fixed in versions 1.16.3 and 1.17.0-ALPHA.2. Lines below 1.16 did not receive the fix.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-151215

### CVE-2026-154958 — HIGH (CVSS: 7.0)

- Published: 2026-12-22T13:19:12.450
- Description: Missing signature verification of the crashpad_handler.exe helper executable in the TeamViewer Full Client and Host for Windows of TeamViewer Remote, Tensor and ONE prior to version 15.85.6 may allow a local, low-privileged attacker to escalate privileges. Exploitation requires placing a malicious executable in an attacker-writable custom installation directory before installation and having it subsequently launched by an elevated TeamViewer process.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154958

### CVE-2026-154959 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T13:19:12.647
- Description: Improper privilege management in the TeamViewer Remote, Tensor, and ONE Full Client and Host for Linux prior to version 15.85.6 allows a local unprivileged attacker to escalate privileges to root via an attacker-controlled D-Bus session address due to incomplete privilege dropping in the teamviewerd service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-154959

### CVE-2026-156339 — HIGH (CVSS: 8.5)

- Published: 2026-12-22T13:19:21.017
- Description: A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This impacts the function setIPv6LanCfg.set_DhcpSParam in the library /lib/cste_modules/ipv6.so. Performing a manipulation of the argument interfacenameds results in stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156339

### CVE-2026-156354 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-22T13:19:22.483
- Description: A flaw has been found in D-Link DCS-933L 1.14.11. This affects the function landap_change_idpassword of the component lanconfig. This manipulation causes os command injection. The attack can be initiated remotely. The exploit has been published and may be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-156354

### CVE-2026-157256 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T13:19:24.123
- Description: A flaw was found in QEMU's virtio-gpu device. While the device processes a command, a privileged guest can point the command's device-writable response buffer at the ECAM address of the root port's Bridge Control register. On completion, the bounce-buffer write-back writes the guest-chosen response byte into PCI configuration space, setting Secondary Bus Reset; the reset reaches virtio-gpu synchronously, nested inside the completion, and frees the in-flight command the outer call stack is still completing. The unwind then uses and frees the command again, resulting in a heap use-after-free (read and write) and double frees.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157256

### CVE-2026-3122 — HIGH (CVSS: 8.1)

- Published: 2026-12-22T13:19:24.340
- Description: A flaw was found in odh-model-controller. This vulnerability allows a remote attacker to inject unexpected data into Kubernetes ConfigMaps. The `getModelData()` function, which fetches model metadata from the NVIDIA NIM API, does not properly validate the response. This lack of validation could lead to InferenceService reconcilers consuming untrusted data.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-3122

### CVE-2026-3123 — HIGH (CVSS: 7.7)

- Published: 2026-12-22T13:19:24.570
- Description: A flaw was found in TrustyAI LMEvalJob. This vulnerability allows a user with standard edit permissions in any namespace to bypass security policies by creating an LMEvalJob that references a malicious git repository. When `permitOnline: allow` is set, the system fails to enforce the `permitCodeExecution: deny` policy, leading to the unconditional execution of arbitrary Python code from the repository. This can result in the unauthorized disclosure of sensitive information, such as mounted secrets and the pod's Kubernetes ServiceAccount token.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-3123

### CVE-2026-120664 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:24.790
- Description: Issue summary: Verifying a certificate chain whose leaf carries an invalid
RFC 3779 IPAddrBlocks extension, one that lists the same address family many
times, may cause X.509 path validation to perform a disproportionately large
amount of work if the application's verify callback accepts verification
errors.

Impact summary: An application whose verify callback accepts all
verification errors, a configuration that is not recommended for production
use, can be made to spend up to about a minute of CPU time verifying one
certificate chain of under 100 KiB, causing Denial of Service. The chain is
rejected in the end.

CWE: CWE-407: Inefficient Algorithmic Complexity

Description: RFC 3779 requires an IPAddrBlocks extension to be in canonical
form, and X509_verify_cert() reports a certificate whose extension is not as
X509_V_ERR_INVALID_EXTENSION. If the verify callback accepts that error, path
validation goes on to check the invalid extension against each issuer anyway.
A leaf that repeats an address family D times makes each of those checks D
times as expensive, and if the callback also accepts every
X509_V_ERR_UNNESTED_RESOURCE error, the cost grows with the number of issuers.

Reaching this requires a certificate carrying such an invalid extension that
is either signed by a trusted CA, or presented in an untrusted chain that the
callback also accepts. The latter in practice means a callback that returns 1
for all errors and leaves the decision until after verification, as shown in
SSL_CTX_set_verify(3). This configuration is not recommended for production
use: X509_verify_cert(3) describes a callback that waives every error as
almost always wrong outside of diagnostics. In TLS the cost is bounded by the
certificate list size limit and the verify depth; about a minute assumes the
default depth of 100. No memory is corrupted or disclosed, and the chain is
rejected.

FIPS impact: no
The affected code is outside the FIPS module boundary.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-120664

### CVE-2026-128868 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T14:19:26.553
- Description: A flaw was found in QEMU's rtl8139 network device. In C+ mode with the loopback path enabled, a transmitted frame is written back to guest-chosen addresses during receive processing. A privileged guest can point the transmit descriptors at the PCIe root port's Slot Control register, which unplugs and frees the rtl8139 device while the device is still executing, resulting in a use-after-free. This defect class has been used in a publicly demonstrated guest-to-host escape.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-128868

### CVE-2026-130409 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T14:19:26.973
- Description: Allocation of Resources Without Limits or Throttling vulnerability in Plug.Conn.Query in elixir-plug plug allows an unauthenticated remote attacker to exhaust memory via a single request with many short, deeply nested parameter keys. The decoder allocates memory in proportion to the number of key segments in the input, not its size in bytes, and it does not limit the total number of parameters. A 1 MB urlencoded body of 10,000 keys with 32 nesting levels each, which is within the default :length limit, peaks at 217 MB of process heap.

In lib/plug/conn/query.ex, Plug.Conn.Query.decode_each/2 stores every prefix of each key as its own entry in one intermediate map, and Plug.Conn.Query.decode_done/2 builds the result while that map is still live. Plug.Parsers.URLENCODED, Plug.Parsers.MULTIPART and Plug.Conn.fetch_query_params/2 pass request data to this decoder.

This issue affects plug: from 1.15.0 before 1.20.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130409

### CVE-2026-135639 — HIGH (CVSS: 8.7)

- Published: 2026-12-22T14:19:28.637
- Description: Allocation of Resources Without Limits or Throttling vulnerability in plug_multipart in elixir-plug plug allows an unauthenticated remote attacker to exhaust memory via a multipart request whose parts carry many short header lines. Plug.Conn.read_part_headers/2 limits the header block of a part in bytes and does not limit its number of lines. Each parsed header holds more memory than its line occupies in the request.

In src/plug_multipart.erl, :plug_multipart.parse_headers/2 builds each header name and value by appending to an empty binary, which allocates at least 256 bytes for each. Plug.Parsers.MULTIPART charges each header against its :length limit at less than the memory the header holds, and subtracts the charge only after the whole block is parsed. Any endpoint that uses Plug.Parsers with the :multipart parser is reachable.

This issue affects plug: from 1.4.0-rc.0 before 1.20.5.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135639

### CVE-2026-146249 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T14:19:30.497
- Description: In the Linux kernel, the following vulnerability has been resolved:

drm/amdgpu: switch vm->tlb_seq to dma_fence_chain handling v4

The vm->tlb_seq handling for per VMID based TLB invalidation was always
rather fragile and relied on grabbing the dma_fence spinlock to make sure
that callbacks executed in the right order. Otherwise it could happen that
different callbacks raced with each other (e.g. callback 1 starting
worker while callback 2 incremented the sequence which is read by
worker).

Alan now pointed out that even this doesn't work correctly because
different PTDE/PTE updates might use different locks and their signaling
is not necessarily in the same order and on the same GPU.

Ditch the whole approach and drop the callback, instead use a
dma_fence_chain to track all PDE/PTE updates and just iterate over them
to get the last completed one when asked. Also make sure that PDE updates
use the same path as PTE updates for consistency.

This not only fixes rare GPU page faults in the kernel queues but also
potentially issues with the user queues should a PDE update make a TLB
invalidation necessary.

v2: also handle the case where the chain head is already signaled as
    pointed out by Alan.
v3: keep stub fence and add NULL pointer check for CPU update
v4: fix memory leak in amdgpu_vm_update_pdes and improve GC.

(cherry picked from commit d4ff70871a0040681ae577f1a617d54a18cd152c)
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146249

### CVE-2026-146253 — HIGH (CVSS: 7.8)

- Published: 2026-12-22T14:19:31.040
- Description: In the Linux kernel, the following vulnerability has been resolved:

udp: only quit inuse scan early on identical SO_REUSEPORT sockets

Commit df560056d960 ("udp: inuse checks can quit early for reuseport")
optimized udp_lib_lport_inuse() and udp_lib_lport_inuse2() to return 0
immediately upon encountering the first same-UID SO_REUSEPORT socket
that matches under wildcard conflict rules.

However, a socket that matches under wildcard rules (or shares only a
relaxed subset of bind attributes) does not guarantee that the remaining
sockets in hslot->head or hslot2->head are conflict-free for the new
socket. Because IPv4 UDP sockets prepend to the head of the hash chain,
an unprivileged local user can bind a non-conflicting SO_REUSEPORT
socket (e.g., 127.0.0.2:PORT) ahead of another user's exclusive
127.0.0.1:PORT UDP listener, then bind 0.0.0.0:PORT (returning early on
127.0.0.2:PORT without reaching the exclusive listener), and finally
bind 127.0.0.1:PORT at the head of hslot2->head to intercept cross-UID
UDP datagrams.

Only take the O(1) early exit when sk and sk2 share the exact same
conflict domain (sk_family, ipv6_only_sock(), sk_bound_dev_if,
sk_reuse, and exact receive address via inet_rcv_saddr_equal() with
match_wildcard=false), and continue scanning the hash chain otherwise.
This preserves O(1) bind scaling for identical SO_REUSEPORT groups while
preventing cross-UID conflict checks from being skipped.

This issue was discovered with an AI-assisted code review tool (ARTIST)
and reproduced in QEMU/KVM on an unmodified v7.4-rc3 kernel without
kernel modifications or error injection; a standalone reproducer is
available on request. This revised exact-match fastpath patch was
compile-tested with -Werror and checked with checkpatch.pl --strict; it
has not yet been runtime-tested against the reproducer or kernel
selftests.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146253

### CVE-2026-146257 — HIGH (CVSS: 8.8)

- Published: 2026-12-22T14:19:31.477
- Description: In the Linux kernel, the following vulnerability has been resolved:

smb: smbdirect: don't let MR work requests miss the QP drain

smbdirect_connection_register_mr_io() and
smbdirect_connection_deregister_mr_io() check sc->status under
mr->mutex and then post IB_WR_REG_MR or IB_WR_LOCAL_INV.
smbdirect_socket_destroy() changes the status and drains the QP
without that mutex, it only waits for it later in
smbdirect_connection_destroy_mr_list():

CPU0                     CPU1
register_mr_io()
  mutex_lock(&mr->mutex)
  status == CONNECTED
                         smbdirect_socket_destroy()
                           status = DISCONNECTED
                           ib_drain_qp()
                           destroy_mr_list()
                             mutex_lock(&mr->mutex) [waits]
  ib_post_send(REG_MR)
  mutex_unlock(&mr->mutex)
                             disable_locked(mr)
                             mr->socket = NULL
                             kref_put(&mr->kref)
<send cq>
mr_io_register_done()
  schedule_cleanup(mr->socket == NULL)

The work request posted after the drain is flushed asynchronously, so
its completion handler passes the NULL mr->socket to
smbdirect_socket_schedule_cleanup(), and if the caller already dropped
the last reference of the mr, the cqe is part of freed memory. The
same happens with IB_WR_LOCAL_INV from
smbdirect_connection_deregister_mr_io().

Take and release each mr->mutex in smbdirect_socket_destroy() after
the status changed and before ib_drain_qp(), so a work request posted
after a status check that still saw CONNECTED is posted before the
drain, which then also runs its completion while the mr is still
attached. Later callers see the new status under the mutex and don't
post anything.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146257

### CVE-2026-146264 — HIGH (CVSS: 8.8)

- Published: 2026-12-22T14:19:32.240
- Description: In the Linux kernel, the following vulnerability has been resolved:

smb: smbdirect: don't deregister an MR before its registration completed

If the connection is no longer connected,
smbdirect_connection_deregister_mr_io() disables the mr right away,
which deregisters mr->mr and unmaps its pages. But the QP is only
drained later by smbdirect_socket_destroy(), so the IB_WR_REG_MR that
smbdirect_connection_register_mr_io() posted for it may still be
pending:

CPU0                                  CPU1
smbdirect_connection_register_mr_io()
  ib_post_send(IB_WR_REG_MR)
                                      smbdirect_socket_schedule_cleanup()
                                        sc->status = SMBDIRECT_SOCKET_ERROR
smbdirect_connection_deregister_mr_io()
  smbdirect_mr_io_disable_locked()
    ib_dereg_mr(mr->mr)
    ib_dma_unmap_sg()
                                      the device processes or flushes
                                      the IB_WR_REG_MR of the freed mr

E.g. the cifs client deregisters the mr of a read or write that failed
to send its request because the connection is being torn down, before
smbd_destroy() drained the QP. Providers like rxe keep the ib_mr
pointer of a pending IB_WR_REG_MR and use it when processing it.

The same happens if posting the IB_WR_LOCAL_INV fails.

As the IB_WR_REG_MR is signaled, count the posted ones that are not
yet completed in mr->reg_pending and wait until it's 0 without holding
mr->mutex before the mr is disabled. It's a counter and not a
completion, as the IB_WR_REG_MR of an earlier registration of the same
mr may not be polled yet, if the peer invalidated the mr remotely and
it was registered again. The completions come from the device or from
the drain in smbdirect_socket_destroy(), which can take mr->mutex while
we wait.

Also read mr->socket only under mr->mutex, after checking that the mr
is not disabled, as smbdirect_connection_destroy_mr_list() clears it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146264

### CVE-2026-146267 — HIGH (CVSS: 8.8)

- Published: 2026-12-22T14:19:32.543
- Description: In the Linux kernel, the following vulnerability has been resolved:

smb: smbdirect: introduce smbdirect_connection_invalidate_rkey() and its logic

We remember all smbdirect_mr_io structures with their base_tag
in a per connection xarray to find them again.

This keeps track of remote invalidations done by the peer
and skips the IB_WR_LOCAL_INV in such a case.

Note we now ignore the 'need_invalidate' argument
of smbdirect_connection_register_mr_io(), it will
be removed in a follow up commit.

The logic to let the caller decide and pass in
'need_invalidate' is wrong as there can be errors
in the server, so that it may skip the remote invalidation.

Now we explicitly track remote invalidations by
looking at the IB_WC_WITH_INVALIDATE flag in
smbdirect_connection_recv_io_done().

Remote invalidations we can't match are only logged at the info
level: they are races with our own deregistration or keys we don't
track, the MR is then invalidated locally as before, and as error
messages a peer could flood the log with them.

smbdirect_mr_io_disable_locked() clears need_invalidate under
sc->mr_io.all.lock before it deregisters mr->mr, so a concurrent
smbdirect_connection_invalidate_rkey() for a receive with
IB_WC_WITH_INVALIDATE never looks at a deregistered mr->mr.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146267

### CVE-2026-146269 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-22T14:19:32.770
- Description: In the Linux kernel, the following vulnerability has been resolved:

smb: client: don't use server->smbd_conn without a reference or lock

smbd_get_parameters(), smbd_register_mr() and smbd_debug_proc_show()
used server->smbd_conn without any locking, while
cifs_abort_connection() can destroy it via smbd_destroy() at any
time, which frees the smbd_connection and releases the smbdirect
socket.

smbd_register_mr() now uses the new smbd_get_socket() and
smbd_put_socket(), which take and drop a reference on the socket of
server->smbd_conn under server->srv_lock via smbdirect_socket_get()
and smbdirect_socket_put(). Once the connection is destroyed, the
socket is no longer connected, so
smbdirect_connection_register_mr_io() fails gracefully. A registered
mr has its own reference counting.

smbd_debug_proc_show() is called with cifs_tcp_ses_lock held, so it
holds server->srv_lock instead, which prevents server->smbd_conn from
being destroyed.

smbd_get_parameters() returned a pointer into the socket, which can't
be kept valid for the callers. Now it copies the parameters into a
caller-provided struct under server->srv_lock, so each caller gets its
own stable snapshot. If there's no connection (anymore), the snapshot
is filled with zeros. This also fixes a possible NULL pointer
dereference in smb2_negotiate_wsize() and smb2_negotiate_rsize(),
which called smbd_get_parameters(server->smbd_conn) without checking
server->smbd_conn, e.g. during a reconnect. The per-caller snapshot
also avoids a torn read, where a concurrent connection drop could zero
the parameters mid-use, e.g. underflowing a zero
max_fragmented_send_size in those functions or reading max_frmr_depth
as 0.

smbd_send() is called under cifs_server_lock(), so it uses
smbdirect_socket_get_current_parameters() directly.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146269

### CVE-2026-146273 — HIGH (CVSS: 7.1)

- Published: 2026-12-22T14:19:33.290
- Description: In the Linux kernel, the following vulnerability has been resolved:

ksmbd: ignore the allocation size create context on a read-only share

On a read-only share, ksmbd refuses writes over SMB, even from a user
whose account could write the files in the underlying filesystem. Such
a user can still open an existing file for write on the share, but the
WRITE requests that follow are refused.

If the open carries an SMB2_CREATE_ALLOCATION_SIZE create context,
smb2_open() still calls vfs_fallocate() on the file, and the filesystem
allows it because of the user's write permission. The user can thereby
reserve any amount of disk space through the read-only share, up to
filling the filesystem. The file's size and data do not change.

Ignore the context on read-only shares. It requests space for a file
being created or overwritten, and such a share permits neither.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146273

### CVE-2026-146275 — HIGH (CVSS: 8.8)

- Published: 2026-12-22T14:19:33.497
- Description: In the Linux kernel, the following vulnerability has been resolved:

smb: compress: fix LZ77 match length on big-endian

lz77_match_len() XORs two 64-bit words read with get_unaligned() and
takes count_trailing_zeros(diff) >> 3 as the number of equal leading
bytes. That is only right when the words are read little-endian. On a
big-endian machine the lowest bits hold the last byte of the word, so
the result counts equal bytes from the wrong end and can be longer or
shorter than the real match.

A longer result makes the compressor emit a match that is not in the
data. A shorter one is worse. smb_lz77_compress() only checks that the
first four bytes match, so when one of bytes 4-7 differs,
lz77_match_len() can return 0, 1 or 2, and lz77_encode_match() computes
len - 3, which wraps. A length of 0 leaves @srcp where it is, the next
lookup finds that same position, and the rest of the input is encoded
as one match at distance 0. A length of 1 or 2 is encoded in 9 or 10
bytes while the input advances by 1 or 2 bytes. The main loop does not
check @dstp against the end of the buffer, because
smb_lz77_compressed_alloc_size() is meant to cover the worst case, so
input that hits this often writes far past the buffer.

ksmbd compresses READ responses, SMB2 header included, for any client
that negotiates LZ77 and sets SMB2_READFLAG_REQUEST_COMPRESSED. On a
big-endian server the header alone usually produces such a match, and
the response does not decompress to the file data. Most of the header
fields involved are copied from the request, so a user who can write a
file can choose them so that the compressor reaches the file data and
overflows a kernel heap buffer. The SMB client compresses WRITE data
with the same code.

Read the words little-endian. Little-endian builds are unchanged.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146275

### CVE-2026-146282 — HIGH (CVSS: 7.2)

- Published: 2026-12-22T14:19:34.410
- Description: In the Linux kernel, the following vulnerability has been resolved:

selinux: prevent stale AVC insertions after policy changes

A cache miss can compute a decision under the old policy and pass the
latest_notif check in avc_insert(), then be delayed until after a policy
change has flushed the AVC and updated latest_notif.  Inserting the old
decision at that point allows subsequent cache hits to keep using the
old permissions, including permissions revoked by the new policy.

Keep security_compute_av() and avc_insert() in one RCU read-side
critical section.  Both selinux_policy_commit() and security_set_bools()
publish the new policy and wait for an RCU grace period before flushing
the AVC.  This ensures that insertions based on the old policy finish
before the flush.  The sequence-number check alone cannot provide that
guarantee, even when it takes the notification lock.

The insertion path uses nonblocking allocations and already runs under
RCU when called from avc_has_extended_perms(), where the new read-side
critical section simply nests within the existing one.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146282

### CVE-2026-146284 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:34.670
- Description: In the Linux kernel, the following vulnerability has been resolved:

mptcp: wake up blocked senders when no sf left

When an MPTCP socket moves to TCP_CLOSE because its last subflow is
closed, after the close timeout or not, sk_shutdown was not updated, and
no error was set in most cases. A thread blocked in send() was then
never woken up for good.

Set SEND_SHUTDOWN in these cases: no more data can be sent. The blocked
send() then returns EPIPE, as a send() called after the close timeout
already does. Reporting another error first, e.g. ETIMEDOUT as TCP does
after a timeout, would change the behaviour seen by the applications:
this is left for net-next.

This was reported on GitHub, with a reproducer: the only subflow dies by
RTO, and send() was never woken up, while it returned ETIMEDOUT after a
few seconds with TCP. With this patch, send() returns EPIPE after the
subflow timeout (like TCP) and the close timeout (by default at 60
seconds). This is also validated with new Packetdrill tests, with the
close timeout, and with a reset received in CLOSE_WAIT. Without this
patch, send() stayed blocked in both cases:

  close_timeout_blocked_send.pkt:24: runtime error: exiting while a blocking system call is in progress
  close_wait_reset_blocked_send.pkt:25: runtime error: exiting while a blocking system call is in progress
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146284

### CVE-2026-146285 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:34.820
- Description: In the Linux kernel, the following vulnerability has been resolved:

mptcp: reclaim forward memory after coalescing skbs

If MPTCP sockets receive many small segments whose data stays queued,
TCP can stall on the whole host, and an MPTCP server can be OOM killed
in its memory cgroup, although almost no memory is in use.

When the MPTCP socket (msk) takes over an skb from a subflow,
mptcp_borrow_fwdmem() adds skb->truesize to the sk_forward_alloc of the
msk, and the subflow reserves new memory for the next skb. Both
sk_forward_alloc and sk_rmem_alloc count against tcp_mem and the memory
cgroup, but only sk_rmem_alloc has a limit, sk_rcvbuf, so what queueing
the skb does not move to sk_rmem_alloc has to be released. But
mptcp_try_coalesce() moves only the increase in truesize of the skb that
receives the data, and skb_condense() in mptcp_data_queue_ofo() can
lower skb->truesize, so the rest piles up in sk_forward_alloc.

The fix used here is to return every whole page of sk_forward_alloc with
sk_mem_reclaim(), in mptcp_try_coalesce() once the merged skb is freed,
and in mptcp_data_queue_ofo() once the skb is queued.

This issue has been found with the help of an LLM, and reproduced in a
VM, with the reproducer shared with the original version of this patch:
a remote peer sends 33000 segments of one byte after a hole in the data
sequence, which are merged in the out-of-order queue. Without this
patch, the memory forward-allocated by the MPTCP socket -- msk_f -- grew
with each merged segment, above 29 MB, versus 3200 bytes with it:

  SNAP label=stage1-1-connections tcp_mem_pages=7168 [...] msk_f=29445248 [...]
  [...] OFOQueue=33000 OFOMerge=32862 [...]

With more connections, the original version of this patch reported that
the TCP memory went above tcp_mem[2], stalling the other TCP
connections, or that the memory cgroup went above its limit.

[ Shorter comment. Commit message: the rest of the borrowed amount has
  to be released + how the issue was found, and its symptoms. ]
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146285

### CVE-2026-146286 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:34.947
- Description: In the Linux kernel, the following vulnerability has been resolved:

mptcp: don't charge the backlog twice at accept()

accept() can permanently overcharge the memory cgroup of an MPTCP
server, so the server can be OOM killed, if the new connection received
data while its MPTCP socket was locked.

The sockets of an MPTCP connection have no memory cgroup before
accept(), which then charges the sk_forward_alloc and the sk_rmem_alloc
of the MPTCP socket (msk) and of each subflow. mptcp_graft_subflows()
also charges msk->backlog_unaccounted: the truesize of the skbs that
__mptcp_add_backlog() queued while the socket lock of the msk was held
and their subflow had no memory cgroup. But the first charge already
covers each of these skbs that has not been freed, in the sk_rmem_alloc
of its subflow or of the msk, so no later uncharge matches the extra
charge.

The fix used here is to remove msk->backlog_unaccounted, its charge in
mptcp_graft_subflows() and the warning that tests it in
mptcp_can_spool_backlog(). An RFC patch [1] removes the same lines, as
part of another approach.

This issue has been found with the help of an LLM, and reproduced in a
VM, with the reproducer shared with the original version of this patch,
on a kernel with the previous patch: 100,000 connections to an MPTCP
server in a memory cgroup. Without this patch, about 63 MB stayed
charged to this memory cgroup once all the connections were closed, and
to its parent after its removal:

  SNAP label=after-100000 rounds=100000 sockets_left_in_srv=0 tcp_mem_pages=0 [...] c_sock=63295488 [...]
  [...]
  SNAP label=c-removed rounds=100000 sockets_left_in_srv=0 tcp_mem_pages=0 c=removed [...] p_sock=63295488 [...]

And about 12 MB with only 50 connections, each getting 20,000 one-byte
segments before accept(), new for TCP but with the same data sequence
number, so the msk drops them as duplicates. Bare ACKs with RM_ADDR,
sent at the same time, make the MPTCP worker take the socket lock, so
that some of these segments go through the backlog:

  SNAP label=after-50 rounds=50 sockets_left_in_srv=0 tcp_mem_pages=256 [...] c_sock=12881920 [...]

[ No comment change: the commit message explains why the backlog is
  covered. Commit message: refer to the RFC [1] removing the same lines
  + how the issue was found, and its symptoms. ]
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146286

### CVE-2026-146287 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:35.057
- Description: In the Linux kernel, the following vulnerability has been resolved:

mptcp: don't charge a shared page twice at accept()

accept() of an MPTCP connection that has already received data can leak
one page of memory cgroup charge, and the leaked charges can get the
server OOM killed.

At accept(), __inet_accept() charges the MPTCP socket (msk) for the
memory that it holds, rounded up to whole pages, and
mptcp_graft_subflows() does the same for each subflow. A page is
uncharged only once, when the socket that holds it releases it, so
rounding up each socket on its own is only correct while each page
belongs to one socket. But for each skb that the msk takes over from a
subflow, it borrows skb->truesize bytes from the pages that the subflow
reserved, so the two can share a page:

    reserved by the subflow      4096 bytes  1 page
      now held by the msk         896 bytes  charged for 1 page
      still held by the subflow  3200 bytes  charged for 1 page

The fix used here is to keep a running sum of what the msk and its
subflows hold, and to let the new mptcp_charge_subflow() charge each
subflow only for the pages that it adds to the rounded-up sum.

This issue has been found with the help of an LLM, and reproduced in a
VM, with the reproducer shared with the original version of this patch:
an MPTCP server in a memory cgroup, the first byte of the client
arriving before accept(). Without this patch, 4096 bytes stayed charged
to the memory cgroup for each connection, after its end:

  SNAP label=after-1000 rounds=1000 sockets_left_in_srv=0 [...] c_sock=4096000 [...]
  SNAP label=after-5000 rounds=5000 sockets_left_in_srv=0 [...] c_sock=20480000 [...]

With a memory limit, the original version of this patch reported that
the server was killed by the OOM killer after about 14,400 connections.

[ Shorter comment. Commit message: how the issue was found, and its
  symptoms. ]
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146287

### CVE-2026-146288 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:35.177
- Description: In the Linux kernel, the following vulnerability has been resolved:

mptcp: count orphans as TCP does

The MPTCP sockets orphaned by close() were not counted in
tcp_orphan_count, contrary to TCP: tcp_max_orphans did not limit them,
and they were not visible in /proc/net/sockstat.

This is all the more needed since commit "mptcp: keep an orphan while it
can send its data": an orphan can then be kept longer than its close
timeout, e.g., as Sashiko noticed, by a peer acking the data at the TCP
level only, without moving the DATA_ACK.

Count them, and as TCP does, reset an orphan when there are too many
orphans, or when TCP uses too much memory: at close(), and when its
close timeout expires while it is kept to send its data. This is similar
to what tcp_out_of_resources() does from the TCP timers, without the
stricter limit for the stalled orphans. These resets are counted in
TCPAbortOnMemory, not in a new MPTCP counter: the MPTCP orphans now
share the TCP orphan count and limits.

This has been found by a review agent, and validated with a script
closing 8 connections whose peer doesn't read, with tcp_max_orphans set
to 4: the MPTCP orphans were all kept, without being counted, while
other orphans were reset. Now, only 5 or 6 are kept, vs 4 or 5 with TCP,
which also checks the limit from the timers of its orphans.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146288

### CVE-2026-146289 — HIGH (CVSS: 7.5)

- Published: 2026-12-22T14:19:35.290
- Description: In the Linux kernel, the following vulnerability has been resolved:

mptcp: limit an orphan probing a zero window

Since the previous commit, an orphan with data to send is kept while
the peer acks something, at least the window probes: a peer keeping its
window closed, e.g. not reading, could then keep the orphan forever.

TCP limits this for its orphans: tcp_probe_timer() aborts them instead
of probing again after the max interval. The subflows of an MPTCP orphan
are not orphaned: they probe again then, and back off once more, up to
tcp_retries2. So check if TCP would have aborted them, when the close
timeout expires. Same with data in flight, when the peer has shrunk its
window to zero: tcp_retransmit_timer() only aborts orphans then.

Two corner cases needing non-default settings are not covered, which is
fine: an idle subflow refreshed by keepalives still keeps the orphan
when the stale detection is disabled, and tcp_orphan_retries is ignored.

This was found by an AI code review agent, while reviewing the previous
commit. With its reproducer and a long pause, the orphan was kept until
the end of the pause. It is now reset as TCP does, respecting
tcp_retries2.

Note for the backports: this patch is needed with the previous one, and
before v6.15, tcp_rto_max() can be replaced by TCP_RTO_MAX.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146289

### CVE-2026-146293 — HIGH (CVSS: 7.4)

- Published: 2026-12-22T14:19:35.740
- Description: In the Linux kernel, the following vulnerability has been resolved:

pmdomain: core: Wait for device link removals before dropping genpd->dev

genpd->dev is embedded in struct generic_pm_domain and its release
function is empty, so providers free the containing genpd with a plain
kfree() once of_genpd_remove_last() returns, ignoring its refcount.

Since genpd->dev is registered on the genpd provider bus, fw_devlink
creates device links to it, and those are torn down asynchronously.
Nothing made genpd_remove() wait for those teardowns, so the provider
could free the memory backing genpd->dev while the queued workers still
used it.

This is reachable at boot on qrb2210, where the firmware rejects PC mode
and psci_cpuidle_domain_probe() removes all the CPU PM domains before
returning -EPROBE_DEFER. The bug is asymptomatic on defconfig, but shows
up when enabling KASAN or INIT_ON_FREE_DEFAULT_ON. In some builds, it
causes the kernel to crash a few hundred ms into the boot.

Call device_link_wait_removal() before dropping the final reference. All
link removal work is queued from device_del(), via
device_links_driver_cleanup() and device_links_purge(), which precedes
genpd_free_data(), and flush_workqueue() waits for it to complete.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-146293
