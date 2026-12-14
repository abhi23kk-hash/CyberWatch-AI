# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-14 05:11 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2026-118892 — HIGH (CVSS: 7.1)

- Published: 2026-12-07T05:18:56.107
- Description: Allocation of Resources Without Limits or Throttling vulnerability in the HTTP transport of ScriptKittyOS beam_mcp allows a client that the host's authorize/1 hook admits to make the server hold memory far above the 1 MiB request body cap via an HTTP/2 request body sent as many 1-byte DATA frames.

Over HTTP/2, read_by_deadline/5 in lib/beam_mcp/transport/http.ex asks the adapter for one DATA frame per read and keeps each piece in a nested list until the body is complete. The body cap counts bytes, not frames, so each 1-byte frame costs list cells and a binary term. The stream process holds this memory until the body completes or the read deadline (15 seconds by default) ends the request.

This issue affects beam_mcp: from 0.6.0 before 1.0.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-118892

### CVE-2026-125657 — HIGH (CVSS: 8.7)

- Published: 2026-12-07T05:19:00.347
- Description: Allocation of Resources Without Limits or Throttling vulnerability in ash-project ash_graphql allows a client that can read one record of a depth-limited resource to bypass the resource's depth_limit and force an arbitrarily deep relationship traversal.

depth_limit caps how many relationships a query on a resource may nest. It is enforced by middleware attached to each root field the resource generates, but the schema-level relay node(id:) field, defined when relay_ids?: true is set, does not carry that middleware. AshGraphql.Graphql.Resolver.resolve_node/2 decodes the relay id and runs the resource's primary-key get query directly, so a selection such as node(id: ...) { ... on Product { variants { edges { node { product { variants { ... } } } } } } } executes even though the resource's own list and get fields refuse it. Each relationship level multiplies the records loaded. The fix applies the resolved resource's depth_limit in resolve_node/2.

This issue affects ash_graphql: from 1.13.0 before 1.13.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-125657

### CVE-2026-129345 — MEDIUM (CVSS: 6.0)

- Published: 2026-12-07T05:19:01.360
- Description: Allocation of Resources Without Limits or Throttling vulnerability in BeamMCP.Schema in ScriptKittyOS beam_mcp allows an MCP client to exhaust server memory via a tools/call request whose arguments fail validation below a long key that the client chose.

When arguments contain unknown properties or lack required properties, BeamMCP.Schema.validate/2 returns a refusal that names each of them. names/2 in lib/beam_mcp/schema.ex writes the path to the enclosing object again for every name. Below a schema-valued additionalProperties, a path segment is a key from the request, so the size of the refusal is the product of the key length and the number of names. Version 1.0.1 limits each segment to 32 graphemes and each list to 64 names. A letter followed by many combining marks is one grapheme, so such a key still appears in full for every listed name.

This issue affects beam_mcp: from 0.10.1 before 1.0.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129345

### CVE-2026-130415 — HIGH (CVSS: 8.2)

- Published: 2026-12-07T05:19:01.667
- Description: Inefficient Algorithmic Complexity vulnerability in Absinthe.Relay.Connection in absinthe-graphql absinthe_relay allows an attacker to exhaust server CPU via a crafted after pagination cursor.

cursor_to_offset/1 in lib/absinthe/relay/connection.ex parses the offset in a client-supplied cursor with Integer.parse/1, which accepts an integer of any size and sign. offset/1 does not clamp the after offset, unlike the before offset. from_list/3 then calls offset_to_cursor/1 for every returned edge, which converts the large negative offset back to decimal text in time quadratic in the number of digits. The max: option does not limit this. Connection fields resolved with from_list/3 are affected.

This issue affects absinthe_relay: from 0.9.0 before 2.0.0.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-130415

### CVE-2026-137446 — LOW (CVSS: 2.1)

- Published: 2026-12-07T05:19:02.047
- Description: Incorrect Authorization vulnerability in ash-project ash allows an actor whom the policies deny a generic action to make the application run that action's transaction hooks.

Ash.Actions.Action.run/3 (lib/ash/actions/action.ex) ran the around_transaction and before_transaction hooks of a generic action before it authorized the actor, and on a transactional action it also ran the after_transaction hooks with the resulting error. The caller receives Ash.Error.Forbidden, but the hook code has already run with the caller's arguments. Applications use these hooks for work outside the data layer transaction, such as calling external services or sending messages. Create, update, destroy and bulk actions authorize before these hooks; the bulk actions were fixed for the same ordering in CVE-2025-48042.

This issue affects ash: from 3.5.32 before 3.39.2.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-137446

### CVE-2026-145860 — HIGH (CVSS: 8.5)

- Published: 2026-12-07T05:19:02.830
- Description: A vulnerability was found in Edimax BR-6288ACL 1.12. This vulnerability affects the function formWlSiteSurvey of the file /goform/formWlSiteSurvey. The manipulation of the argument ifname results in buffer overflow. The attack can be launched remotely. The exploit has been made public and could be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145860

### CVE-2026-145861 — HIGH (CVSS: 8.6)

- Published: 2026-12-07T05:19:03.430
- Description: A vulnerability was determined in Edimax BR-6288ACL 1.12. This issue affects some unknown processing of the file /goform/formWlSiteSurvey5G. This manipulation of the argument ifname causes buffer overflow. The attack may be initiated remotely. The exploit has been publicly disclosed and may be utilized.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145861

### CVE-2026-145862 — LOW (CVSS: 2.0)

- Published: 2026-12-07T05:19:03.713
- Description: A vulnerability was identified in Edimax BR-6288ACL 1.12. Impacted is an unknown function of the file /goform/formFilter. Such manipulation of the argument Comment leads to cross site scripting. The attack may be launched remotely. The exploit is publicly available and might be used.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145862

### CVE-2026-145863 — MEDIUM (CVSS: 5.5)

- Published: 2026-12-07T05:19:04.000
- Description: A security flaw has been discovered in itsourcecode Restaurant Management System 1.0. The affected element is an unknown function of the file admin/event_save.php of the component Admin Panel. Performing a manipulation of the argument what results in sql injection. Remote exploitation of the attack is possible. The exploit has been released to the public and may be used for attacks.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-145863

### CVE-2026-108987 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-07T09:18:39.970
- Description: A heap buffer overflow vulnerability in the IMS SDP parser due to insufficient bounds checking when processing session attributes, where only limited values can be overwritten.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-108987

### CVE-2026-108991 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-07T09:18:41.023
- Description: A buffer overflow vulnerability in IMS due to insufficient bounds checking
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-108991

### CVE-2026-109041 — HIGH (CVSS: 7.5)

- Published: 2026-12-07T09:18:41.130
- Description: Improper buffer size calculation in the Samsung RIL library during WLAN SIM authentication can lead to memory corruption, causing a denial of service.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-109041

### CVE-2026-129340 — MEDIUM (CVSS: 6.9)

- Published: 2026-12-07T09:18:41.247
- Description: A NULL pointer dereference vulnerability exists in Multiple SEIKO EPSON inkjet printers, which may allow an unauthenticated attacker to cause a denial-of-service (DoS) condition by sending specific PJL commands to the affected product. For information regarding affected products and versions, please refer to the vendor advisory.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-129340

### CVE-2026-131907 — MEDIUM (CVSS: 4.6)

- Published: 2026-12-07T09:18:41.760
- Description: A cross-site scripting vulnerability exists in Kaikeichobo-shusihoukokusyotousakusei Software. If a user loads an image file containing a script in its filename and/or a xml file containing a script, an arbitrary script may be executed.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-131907

### CVE-2026-135110 — Unknown (CVSS: N/A)

- Published: 2026-12-07T09:18:42.143
- Description: Rejected reason: This CVE has been rejected at Upstream. Ref: https://bugzilla.samba.org/show_bug.cgi?id=16327#c24
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-135110

### CVE-2026-141035 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-07T09:18:44.197
- Description: Missing Authorization vulnerability in Magepeople inc. WpTravelly tour-booking-manager allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WpTravelly: from n/a before 2.3.18.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141035

### CVE-2026-141200 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-07T09:18:44.570
- Description: Joomla Extension - mrvinoth.com - IDOR in frontend video edit in All Video Share < 4.5.1 - The frontend video form only checked component-level edit permissions and did not verify record ownership, allowing users with edit-own permission to modify, unpublish, feature or change the access level of videos owned by other users.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141200

### CVE-2026-141201 — MEDIUM (CVSS: 5.1)

- Published: 2026-12-07T09:18:44.717
- Description: Joomla Extension - mrvinoth.com - CSRF in frontend video publish and remove in All Video Share < 4.5.1 - The frontend publish and remove tasks lacked a CSRF token check and accepted GET requests, allowing an attacker to publish, unpublish or delete videos on behalf of a logged-in user.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-141201

### CVE-2026-142118 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-07T09:18:44.847
- Description: ONLYOFFICE Workspace versions 12.8.0 and earlier use a shared default key to sign authentication tokens. An unauthenticated remote attacker who knows this key can forge authentication tokens and obtain administrator-level access to the Workspace portal.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142118

### CVE-2026-142119 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-07T09:18:45.063
- Description: ONLYOFFICE Workspace versions 12.8 and earlier running on Mono do not validate the integrity of ViewState data on the affected authentication page. An unauthenticated remote attacker can exploit this weakness to execute arbitrary commands with the privileges of the ONLYOFFICE service account.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142119

### CVE-2026-142121 — HIGH (CVSS: 8.8)

- Published: 2026-12-07T09:18:45.230
- Description: ONLYOFFICE Workspace Docker deployments version 12.8 and earlier allow the onlyoffice service account to execute service-management commands with excessive passwordless sudo privileges. A local attacker with access to this account can escalate privileges to root inside the container.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-142121

### CVE-2026-144063 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:45.550
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. WpTravelly tour-booking-manager allows Stored XSS.This issue affects WpTravelly: from n/a before 2.3.18.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144063

### CVE-2026-144071 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-07T09:18:45.740
- Description: Missing Authorization vulnerability in RomanCode MapSVG mapsvg-lite-interactive-vector-maps allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects MapSVG: from n/a before 9.0.18.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144071

### CVE-2026-144072 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:45.933
- Description: Missing Authorization vulnerability in RomanCode MapSVG mapsvg-lite-interactive-vector-maps allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects MapSVG: from n/a before 9.0.18.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144072

### CVE-2026-144075 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:46.117
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HashThemes Easy Elementor Addons easy-elementor-addons allows Stored XSS.This issue affects Easy Elementor Addons: from n/a before 2.7.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144075

### CVE-2026-144082 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-07T09:18:46.300
- Description: Missing Authorization vulnerability in Rymera Web Co WC Vendors Marketplace wc-vendors allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WC Vendors Marketplace: from n/a before 2.7.4.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144082

### CVE-2026-144083 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-07T09:18:46.490
- Description: Missing Authorization vulnerability in HashThemes Easy Elementor Addons easy-elementor-addons allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Easy Elementor Addons: from n/a before 2.7.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144083

### CVE-2026-144084 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:46.673
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Rymera Web Co WC Vendors Marketplace wc-vendors allows Stored XSS.This issue affects WC Vendors Marketplace: from n/a before 2.7.4.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144084

### CVE-2026-144085 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:46.853
- Description: Allocation of Resources Without Limits or Throttling vulnerability in RomanCode MapSVG mapsvg-lite-interactive-vector-maps allows HTTP DoS.This issue affects MapSVG: from n/a before 9.0.17.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144085

### CVE-2026-144089 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-07T09:18:47.027
- Description: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Ahmad WP Job Portal wp-job-portal allows Code Injection.This issue affects WP Job Portal: from n/a before 2.9.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144089

### CVE-2026-144090 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-07T09:18:47.227
- Description: Missing Authorization vulnerability in Webful Creations RepairBuddy computer-repair-shop allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects RepairBuddy: from n/a before 4.1243.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144090

### CVE-2026-144106 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:47.413
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Gutenify Blocks Gutenify gutenify allows Stored XSS.This issue affects Gutenify: from n/a before 1.9.6.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144106

### CVE-2026-144108 — MEDIUM (CVSS: 4.3)

- Published: 2026-12-07T09:18:47.700
- Description: Missing Authorization vulnerability in WC Lovers WCFM Marketplace wc-multivendor-marketplace allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WCFM Marketplace: from n/a before 3.8.4.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144108

### CVE-2026-144738 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-07T09:18:47.933
- Description: Multiple malformed-packet handling vulnerabilities exist in a number of Nokia 7210 SAS OS control-plane protocols (BGP, DNS, FTP, OAM LSP Ping/Trace, OSPF, RADIUS, LLDP-MED, DHCP autoboot). Successful exploitation can result in a denial of service when receiving specifically crafted malformed packets by causing the CPM card to reset
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144738

### CVE-2026-144739 — HIGH (CVSS: 7.5)

- Published: 2026-12-07T09:18:48.053
- Description: Multiple malformed-packet handling vulnerabilities exist in a number of Nokia SAR OS control-plane protocols (BGP, FTP, Microwave, Multi-Chassis Firewall, LLDP, LSP Ping/Trace, OSPFv3, PCEP, PIM and SNMP). Successful exploitation can result in a denial of service when receiving specifically crafted malformed packets by causing the CPM card to reset
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-144739
