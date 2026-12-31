# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-31 20:58 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2021-4483 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:17:59.287
- Description: Net::Netmask versions before 2.0000 for Perl accept IPv4 octets that are not decimal numbers in match, findNetblock and range2cidrlist.

Net::Netmask parses, manipulates and looks up IP network blocks.

Each dot-separated field only has to end in a digit and is converted as a Perl number, so "1e1", " 10" and "+10" all become octet 10, and 10.0.0.0/8 matches "1e1.0.0.1". The constructors reject the same text. CVE-2021-29424 covers leading zeros in the same fields.

An application that range-checks a string with these functions and then uses that string accepts text that is not an IPv4 address.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2021-4483

### CVE-2026-157853 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:01.773
- Description: Net::Netmask versions from 1.9104 before 3.000 for Perl accept malformed IPv6 addresses and match them against network blocks.

Net::Netmask parses, manipulates and looks up IP network blocks.

The constructors accept any run of hexadecimal digits and colons that contains two colons. An address with fewer than eight groups and no "::" is padded with zero groups, so safe_new returns 2001:db8:1::/128 for "2001:db8:1". match and findNetblock do not validate the address and read each group up to its first character that is not a hexadecimal digit, so "2001:db8:1::1 any text" matches as 2001:db8:1::1.

An application that validates or range-checks an address from an untrusted source with the module accepts text that is not an IPv6 address.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157853

### CVE-2026-157854 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:01.883
- Description: Net::Netmask versions from 1.9104 before 3.000 for Perl report IPv4 addresses as contained in IPv6 blocks, and the reverse, because contains does not compare the address family.

Net::Netmask parses, manipulates and looks up IP network blocks.

The base address and prefix length of the two blocks are compared as integers. The IPv6 block ::/0 contains every IPv4 address, and 10.0.0.0/8 contains the IPv6 address ::a00:1. match returns false across address families.

An access list that tests peers with contains admits every IPv4 peer once it holds a rule for all of IPv6, such as any6 or ::/0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157854

### CVE-2026-157855 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:01.993
- Description: Net::Netmask versions from 1.9104 before 3.000 for Perl report uppercase IPv6 addresses as outside a block in contains, allowing a deny rule to be bypassed.

Net::Netmask parses, manipulates and looks up IP network blocks.

The constructor accepts only lowercase hexadecimal digits in an IPv6 address. contains builds a block from a string argument with the constructor and does not check the result for an error, so an address the constructor cannot parse is reported as not contained. For 2001:db8::/32, contains is true for 2001:db8::1 and false for 2001:DB8::1, the same address. match accepts both.

An attacker who controls the text of an address can pass a deny rule tested with contains by writing the address in uppercase.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157855

### CVE-2026-157856 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:02.100
- Description: Net::Netmask versions from 1.9104 before 3.000 for Perl convert IPv6 addresses with a dotted-quad tail to a different address, so match and findNetblock give wrong results.

Net::Netmask parses, manipulates and looks up IP network blocks.

The pattern that splits off the dotted quad leaves all but the last digit of its first octet attached to the preceding group. Those digits are read as hexadecimal and the group grows to five or six digits, which shifts the groups before it left by 4 or 8 bits. Only an address with a one-digit first octet is converted correctly. findOuterNetblock, findAllNetblock and range2cidrlist use the same conversion.

A rule for ::ffff:0:0/96 does not match ::ffff:203.0.113.7, the form in which a dual-stack socket reports an IPv4 peer. An address outside a block can also match it.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-157856

### CVE-2026-158683 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:02.207
- Description: Net::Netmask versions from 2.0001 before 3.000 for Perl remove the 0.0.0.0/0 entry from a block table when deleteNetblock is called on an invalid block.

Net::Netmask parses, manipulates and looks up IP network blocks.

new returns an object for input it cannot parse and records the error in it. That object has the base address and prefix length of 0.0.0.0/0, and deleteNetblock does not check for the error. safe_new and new2 return undef for the same input.

Untrusted text passed through new to deleteNetblock deletes a stored 0.0.0.0/0 block. Lookups that matched only that block then find nothing.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158683

### CVE-2026-158684 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:02.310
- Description: Net::Netmask versions before 3.000 for Perl allow memory exhaustion when enumerate is called on an invalid block.

Net::Netmask parses, manipulates and looks up IP network blocks.

new returns an object for input it cannot parse and records the error in it. That object has a prefix length of 0. enumerate does not check for the error and builds a list of 2**32 addresses. safe_new and new2 return undef for the same input.

An application that builds a block from untrusted text with new and enumerates it runs out of memory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158684

### CVE-2026-158685 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:02.420
- Description: Net::Netmask versions from 1.9104 before 3.000 for Perl accept malformed IPv6 addresses in range2cidrlist and return blocks that cover unintended addresses.

Net::Netmask parses, manipulates and looks up IP network blocks.

The endpoints are not validated. An IPv6 endpoint with fewer than eight groups and no "::" is padded with zero groups, so range2cidrlist('1:2:3', '1:2:4') returns 1:2:3::/48 and 1:2:4::/128.

An access list built from untrusted range endpoints matches addresses the endpoints did not name.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158685

### CVE-2026-158686 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:02.527
- Description: Net::Netmask versions from 1.9104 before 3.000 for Perl report stored IPv6 blocks as absent in checkNetblock, so a deny list check never matches them.

Net::Netmask parses, manipulates and looks up IP network blocks.

storeNetblock stores an IPv6 block under its base address with a "0" prefix. checkNetblock looks the block up without the prefix and returns false for every IPv6 block. findNetblock uses the prefix and finds the same block.

A deny list tested with checkNetblock lets every listed IPv6 block through.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158686

### CVE-2026-158687 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:02.637
- Description: Net::Netmask versions before 3.000 for Perl allow memory exhaustion because checkNetblock adds a table entry for each block it does not find.

Net::Netmask parses, manipulates and looks up IP network blocks.

Looking up a block with a base address that is not in the table creates an empty entry for that address. Nothing removes these entries.

An attacker who can cause lookups of many distinct blocks grows the table until memory runs out.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158687

### CVE-2026-158688 — CRITICAL (CVSS: 9.1)

- Published: 2026-12-24T21:18:02.737
- Description: Net::Netmask versions before 3.000 for Perl create 0.0.0.0/0 from a malformed hexadecimal netmask.

Net::Netmask parses, manipulates and looks up IP network blocks.

A netmask passed as a separate argument is treated as hexadecimal when "0x" and a hexadecimal digit appear anywhere in it. The whole string is then converted, and a string that does not start with a hexadecimal number converts to 0, the netmask of 0.0.0.0/0. safe_new('10.1.2.3', 'x0xffffff00') returns 0.0.0.0/0 without an error.

A rule built from such a netmask covers every IPv4 address.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158688

### CVE-2026-158689 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-24T21:18:02.847
- Description: Net::Netmask versions before 3.000 for Perl accept addresses and network blocks with a trailing newline.

Net::Netmask parses, manipulates and looks up IP network blocks.

The patterns that validate input end in "$", which also matches before a newline at the end of the string. safe_new("10.0.0.0/8\n") returns 10.0.0.0/8 and match("10.0.0.1\n") is true. Text on a further line is rejected.

An application that validates a string with the module and then uses that string keeps the newline.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158689

### CVE-2026-158691 — HIGH (CVSS: 7.5)

- Published: 2026-12-24T21:18:02.950
- Description: Net::Netmask versions before 3.000 for Perl accept IPv4 addresses with trailing dots in match, findNetblock and range2cidrlist.

Net::Netmask parses, manipulates and looks up IP network blocks.

The address is split on dots and trailing empty fields are dropped, so "10.0.0.1." and "10.0.0.1...." are read as 10.0.0.1. The constructors reject the same text.

An application that range-checks a string with these functions and then uses that string accepts text that is not an IPv4 address.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-158691

### CVE-2026-159284 — LOW (CVSS: 2.1)

- Published: 2026-12-24T21:18:03.063
- Description: A security flaw has been discovered in Canner WrenAI GenBI Classic up to 0.29.2. Affected by this issue is some unknown functionality of the file wren-ui/src/apollo/server/config.ts of the component wren-ui. The manipulation results in use of hard-coded cryptographic key . The attack can be executed remotely. The exploit has been released to the public and may be used for attacks. Vendor's public security policy explicitly states that the historical WrenAI GenBI app preserved on the legacy/v1 branch (tag v1-final) is not receiving security updates beyond the freeze, so no fix is planned for the affected legacy product line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159284

### CVE-2026-159285 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-24T21:18:03.320
- Description: A weakness has been identified in Canner WrenAI GenBI Classic 0.29.2. This affects the function get_ask_result of the file wren-ai-service/src/web/v1/routers/ask.py of the component wren-ai-service. This manipulation of the argument query_id causes missing authentication. The attack is possible to be carried out remotely. The exploit has been made available to the public and could be used for attacks. Vendor's public security policy explicitly states that the historical WrenAI GenBI app preserved on the legacy/v1 branch (tag v1-final) is not receiving security updates beyond the freeze, so no fix is planned for the affected legacy product line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159285

### CVE-2026-159286 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-24T21:18:03.583
- Description: A security vulnerability has been detected in Canner WrenAI GenBI Classic 0.29.2. This vulnerability affects the function handler of the file wren-ui/src/pages/api/v1/run_sql.ts of the component wren-ui run_sql API. Such manipulation of the argument sql leads to incorrect authorization. The attack may be performed from remote. The exploit has been disclosed publicly and may be used. Vendor's public security policy explicitly states that the historical WrenAI GenBI app preserved on the legacy/v1 branch (tag v1-final) is not receiving security updates beyond the freeze, so no fix is planned for the affected legacy product line.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159286

### CVE-2026-159290 — LOW (CVSS: 2.1)

- Published: 2026-12-24T21:18:03.840
- Description: A vulnerability was found in Tencent APIJSON up to 8.4.4. The impacted element is an unknown function of the file AbstractSQLConfig.java. The manipulation results in sql injection. The attack can be launched remotely. The exploit has been made public and could be used. Upgrading to version 8.4.5 is sufficient to resolve this issue. The patch is identified as 0603f4fab72d377b49b8d0853e7c0d21814f4cf8. The affected component should be upgraded.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159290

### CVE-2026-159553 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:04.097
- Description: Argo Workflows 4.0.0 before 4.0.18 and 4.1.0 before 4.1.9 contains an authorization flaw in the cron controller, which matches Workflows to a parent CronWorkflow by owner reference UID without checking the namespace and then acts on them by name. When the controller manages multiple namespaces, a user who can create Workflows can forge an owner reference to another namespace's CronWorkflow to delete or terminate Workflows there, purge its run history, or block scheduled runs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159553

### CVE-2026-159554 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:04.300
- Description: Argo Workflows 4.0.0 before 4.0.18 and 4.1.0 before 4.1.9, when templateReferencing is Strict or Secure, does not validate valueFrom.configMapKeyRef in a submitted Workflow's arguments.parameters, so the Controller reads Parameter-labelled ConfigMaps with its own permissions. A Workflow submitter can override WorkflowTemplate parameters to read other teams' ConfigMap data through pod arguments and logs.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159554

### CVE-2026-159555 — HIGH (CVSS: 7.1)

- Published: 2026-12-24T21:18:04.490
- Description: Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 contains a resource exhaustion vulnerability in ReceiveEvent, which creates a never-released Kubernetes event broadcaster for each requested namespace even when no WorkflowEventBindings exist. Remote attackers, unauthenticated when argo-server uses --auth-mode=server, can send POST requests to /api/v1/events/{namespace}/{discriminator} naming many distinct nonexistent namespaces, permanently consuming goroutines and memory until argo-server is OOM-killed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159555

### CVE-2026-159556 — HIGH (CVSS: 7.1)

- Published: 2026-12-24T21:18:04.703
- Description: Argo Workflows 3.x from 3.0.0, 4.0.0 before 4.0.17, and 4.1.0 before 4.1.8 contains a nil pointer dereference in WorkflowLogs, where the log goroutine dereferences the original nil logOptions outside the HTTP/gRPC recovery boundary. Authenticated remote attackers can repeatedly request the /api/v1/workflows/{namespace}/{name}/log endpoint without logOptions for a workflow whose non-pending single-container pod has logs, crashing and keeping the Argo Server unavailable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159556

### CVE-2026-159557 — MEDIUM (CVSS: 6.3)

- Published: 2026-12-24T21:18:04.890
- Description: Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 contains an information disclosure vulnerability in getArtifactByUID in server/artifacts/artifact_server.go, which queries the workflow archive before authentication runs. Unauthenticated attackers can request the artifacts-by-uid and input-artifacts-by-uid routes and distinguish 404 from 401 responses to confirm the existence of workflow UIDs and trigger archive database queries.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159557

### CVE-2026-159558 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-24T21:18:05.067
- Description: Argo Workflows 3.4.0 through 3.7.18, 4.0.0 before 4.0.17, and 4.1.0 before 4.1.8 contains a path traversal vulnerability in the argo cp CLI command, which substitutes workflow-controlled artifact names, template names, and node IDs into local paths without confining them to the output directory. Attackers who can create or patch Workflows, or a malicious argo-server, can embed '..' sequences to write arbitrary files as the user running argo cp, such as SSH authorized_keys.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159558

### CVE-2026-159559 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:05.253
- Description: Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 exposes sprig.getHostByName in workflow expressions, letting workflow-controller and argo-server resolve arbitrary host names. Users who can create Workflows, WorkflowTemplates, CronWorkflows, or WorkflowEventBindings can embed it in template tag, retryStrategy, hook, valueFrom, labelsFrom, or event binding expressions to exfiltrate data via DNS and resolve internal host names.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159559

### CVE-2026-159560 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-24T21:18:05.437
- Description: Argo Workflows 3.0.0 and later 3.x releases, 4.0.0 before 4.0.12, and 4.1.0 before 4.1.4 contain an information disclosure vulnerability in the Server because GetArchivedWorkflow returns a not-found error before performing its authorization check. Authenticated attackers lacking RBAC on Workflows can send GET, DELETE, resubmit, or retry requests with a chosen namespace and name, then compare not-found and permission-denied responses to enumerate archived workflow names.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159560

### CVE-2026-159561 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-24T21:18:05.620
- Description: Argo Workflows 3.0.0 and later 3.x, 4.0.0 before 4.0.12, and 4.1.0 before 4.1.4 do not verify client tokens in --auth-mode=client on Server endpoints that return before calling the Kubernetes API. An unauthenticated attacker can send a forged bearer token to the version, info, GetUserInfo, LintWorkflow, or dry-run CreateWorkflow endpoints, revealing the Server version, managed namespace, and configured links.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159561

### CVE-2026-159562 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-24T21:18:05.800
- Description: Argo CD 1.8.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 lets the repo-server, and the commit-server when the Source Hydrator is enabled, follow committed symbolic links into their clone's .git directory because the symlink check does not reject links into .git. An attacker who can push to a tracked repository can symlink kustomization.yaml, the Helm dependency marker, or hydrated output files into .git to overwrite HEAD, so a committed Git configuration runs arbitrary commands as the server user on the next fetch.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159562

### CVE-2026-159564 — CRITICAL (CVSS: 9.4)

- Published: 2026-12-24T21:18:05.987
- Description: Argo CD 2.1.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 contains an argument injection vulnerability that allows authenticated users with applications,get permission to execute commands in repo-server via a Kustomize helmCharts releaseName. Attackers can upload a Kustomization through GetManifestsWithFiles setting releaseName to --post-renderer=/bin/sh, piping attacker-controlled rendered YAML to the shell to expose repository contents and credentials.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159564

### CVE-2026-159565 — HIGH (CVSS: 7.1)

- Published: 2026-12-24T21:18:06.177
- Description: Argo CD from 1.5.0 before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 passes spec.source.helm.releaseName to Helm as a template, disclosing repo-server environment variables such as REDIS_PASSWORD. Attackers who can update a Helm Application, or write a .argocd-source.yaml to its tracked Git repository, can embed Helm template functions to leak values through manifests, error messages, or DNS lookups.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159565

### CVE-2026-159566 — HIGH (CVSS: 8.7)

- Published: 2026-12-24T21:18:06.407
- Description: Argo CD from 0.5.0 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 contains a nil pointer dereference in argocd-server's pre-authentication repository URL rewriting, allowing unauthenticated attackers to crash the process via repository API requests missing the repository field. Attackers can repeatedly send an empty gRPC-Web message to GetAppDetails or the repository Update methods, keeping the API, web UI and CLI unavailable.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159566

### CVE-2026-159567 — HIGH (CVSS: 7.0)

- Published: 2026-12-24T21:18:06.597
- Description: Argo CD 3.2.12 before 3.3.0, 3.3.10 before 3.3.14, 3.4.2 before 3.4.7, and 3.5.0 before 3.5.1 contains an information disclosure vulnerability that skips Secret masking when the last-applied-configuration annotation is invalid JSON. Users with permission to view an Application can read unmasked plaintext Secret data or stringData values through diffs, including server-side diff.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159567

### CVE-2026-159568 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-24T21:18:06.773
- Description: Argo CD from 1.2.0 before 3.4.19, 3.5.x before 3.5.13, and 3.6.x before 3.6.7 contains a stored cross-site scripting vulnerability in the unauthenticated /api/badge endpoint, which inserts Application health status, sync status, and revision fields into the badge SVG without escaping. A user permitted to create Applications can plant script markup in these fields that executes on the Argo CD origin with the session of any logged-in user who opens the badge URL.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159568

### CVE-2026-159569 — HIGH (CVSS: 7.1)

- Published: 2026-12-24T21:18:06.960
- Description: Argo CD 3.1.0 before 3.3.15, 3.4.0 before 3.4.10, 3.5.0 before 3.5.4, and 3.6.0-rc1 before 3.6.0-rc2 reads OCI image manifests into repo-server memory without a size limit. An attacker who can make Argo CD pull from a registry they control (e.g., via an Application with an oci:// source), or push to a registry an Application uses, can serve an oversized manifest to repeatedly crash the repo-server and halt manifest generation for all Applications.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159569

### CVE-2026-159570 — HIGH (CVSS: 8.3)

- Published: 2026-12-24T21:18:07.140
- Description: Argo CD 2.x from 2.14.0, 3.x before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contain an authorization flaw where a repository or write repository create request with the upsert option overwrites an existing repository while checking only the create permission, not update. Authenticated users holding repositories or write-repositories create permission can replace an existing repository's credentials, proxy, and insecure settings to serve malicious manifests that applications deploy, or break manifest generation and source hydrator pushes.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159570

### CVE-2026-159571 — HIGH (CVSS: 8.8)

- Published: 2026-12-24T21:18:07.323
- Description: Argo CD from 2.9.0 before 3.4.19, 3.5.13, and 3.6.7 forwards client-supplied identity and target cluster headers to proxy extension backends when it lacks its own values. Authenticated users, including local accounts without groups, can forge Argocd-User-Groups or Argocd-Target-Cluster-URL headers to gain unauthorized roles or redirect backends to attacker-controlled clusters.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-159571
