# Cybersecurity Daily Intelligence Digest

Generated: 2026-12-22 20:28 UTC
Records included: 35

## Data Sources

- National Vulnerability Database (NVD)
- CISA Known Exploited Vulnerabilities (KEV)

## AI Analyst Summary

Gemini AI analysis was unavailable. The collected vulnerability records are retained below for manual review.

## Vulnerability Findings

### CVE-2023-54427 — CRITICAL (CVSS: 9.3)

- Published: 2026-12-15T22:19:05.963
- Description: One-api through 0.6.11-preview.7 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to log in as root because CreateRootAccountIfNeed() sets the fixed password 123456. Attackers can authenticate via POST /api/user/login on unchanged instances to control users, tokens, quotas and channels, including stored upstream provider API keys.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2023-54427

### CVE-2024-10303 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T22:19:07.107
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in FARAZFRANK Marin marin allows Reflected XSS.

This issue affects Marin: from n/a through 0.1.1.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-10303

### CVE-2024-23509 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T22:19:07.310
- Description: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in FARAZFRANK Crypto AirDrop crypto-airdrop allows Reflected XSS.

This issue affects Crypto AirDrop: from n/a through 0.3.3.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2024-23509

### CVE-2026-114922 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:10.660
- Description: Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: WebSphere AS Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-114922

### CVE-2026-114936 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:10.843
- Description: Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: JBoss EAP Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-114936

### CVE-2026-115045 — HIGH (CVSS: 7.8)

- Published: 2026-12-15T22:19:11.020
- Description: Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: Apache Tomcat Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with logon to the infrastructure where Enterprise Manager for Miscellaneous Plug-ins executes to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 7.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115045

### CVE-2026-115121 — HIGH (CVSS: 7.5)

- Published: 2026-12-15T22:19:11.177
- Description: Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-webserver-static-content).  Supported versions that are affected are 3.0.0-3.2.23, 4.0.0-4.5.7 and 27.0.0-27.0.2. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Helidon.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Helidon accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-115121

### CVE-2026-119380 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T22:19:11.857
- Description: A flaw was found in pulpcore. GroupUserViewSet.create() expands the full request body into User.objects.get(), allowing arbitrary Django ORM lookups. An authenticated user with group-management privileges can recover other users' sensitive fields, including password hashes, via HTTP status-code and response-body oracles, and can add users selected by unintended attributes to a group they control.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-119380

### CVE-2026-127419 — MEDIUM (CVSS: 6.1)

- Published: 2026-12-15T22:19:13.067
- Description: Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-security-providers-oidc).  Supported versions that are affected are 3.0.0-3.2.23, 4.0.0-4.5.7 and 27.0.0-27.0.2. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Helidon.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Helidon, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in  unauthorized update, insert or delete access to some of Helidon accessible data as well as  unauthorized read access to a subset of Helidon accessible data. CVSS 3.1 Base Score 6.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127419

### CVE-2026-127424 — MEDIUM (CVSS: 5.3)

- Published: 2026-12-15T22:19:13.227
- Description: Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-microprofile-security).  Supported versions that are affected are 3.0.0-3.2.23 and 4.0.0-4.5.7. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Helidon.  Successful attacks of this vulnerability can result in  unauthorized update, insert or delete access to some of Helidon accessible data. CVSS 3.1 Base Score 5.3 (Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127424

### CVE-2026-127429 — MEDIUM (CVSS: 6.8)

- Published: 2026-12-15T22:19:13.377
- Description: Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-microprofile-security).  Supported versions that are affected are 3.0.0-3.2.23 and 4.0.0-4.5.7. Difficult to exploit vulnerability allows unauthenticated attacker with network access via HTTP to compromise Helidon.  While the vulnerability is in Helidon, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Helidon accessible data. CVSS 3.1 Base Score 6.8 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:N/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127429

### CVE-2026-127430 — CRITICAL (CVSS: 9.9)

- Published: 2026-12-15T22:19:13.520
- Description: Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via T3, IIOP to compromise Service Delivery Platform.  While the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Service Delivery Platform. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127430

### CVE-2026-127431 — MEDIUM (CVSS: 6.7)

- Published: 2026-12-15T22:19:13.680
- Description: Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows high privileged attacker with logon to the infrastructure where Service Delivery Platform executes to compromise Service Delivery Platform.  While the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Service Delivery Platform accessible data and unauthorized ability to cause a partial denial of service (partial DOS) of Service Delivery Platform. CVSS 3.1 Base Score 6.7 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:N/A:L).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127431

### CVE-2026-127432 — HIGH (CVSS: 8.6)

- Published: 2026-12-15T22:19:13.837
- Description: Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via SOAP to compromise Service Delivery Platform.  While the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Service Delivery Platform accessible data. CVSS 3.1 Base Score 8.6 (Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127432

### CVE-2026-127433 — HIGH (CVSS: 7.9)

- Published: 2026-12-15T22:19:13.990
- Description: Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Difficult to exploit vulnerability allows unauthenticated attacker with access to the physical communication segment attached to the hardware where the Service Delivery Platform executes to compromise Service Delivery Platform.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Service Delivery Platform. CVSS 3.1 Base Score 7.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:A/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127433

### CVE-2026-127434 — CRITICAL (CVSS: 9.6)

- Published: 2026-12-15T22:19:14.147
- Description: Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via SOAP to compromise Oracle Business Process Management Suite.  While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 9.6 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127434

### CVE-2026-127435 — HIGH (CVSS: 8.6)

- Published: 2026-12-15T22:19:14.310
- Description: Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via multiple protocols to compromise Oracle SOA Suite.  While the vulnerability is in Oracle SOA Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle SOA Suite accessible data. CVSS 3.1 Base Score 8.6 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127435

### CVE-2026-127436 — CRITICAL (CVSS: 9.0)

- Published: 2026-12-15T22:19:14.460
- Description: Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with logon to the infrastructure where Oracle Business Process Management Suite executes to compromise Oracle Business Process Management Suite.  While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 9.0 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127436

### CVE-2026-127437 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:14.613
- Description: Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Enterprise Scheduling System).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle SOA Suite.  Successful attacks of this vulnerability can result in takeover of Oracle SOA Suite. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127437

### CVE-2026-127438 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-15T22:19:14.800
- Description: Vulnerability in the Oracle Managed File Transfer product of Oracle Fusion Middleware (component: MFT Runtime Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via SOAP to compromise Oracle Managed File Transfer.  Successful attacks of this vulnerability can result in takeover of Oracle Managed File Transfer. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127438

### CVE-2026-127439 — MEDIUM (CVSS: 6.5)

- Published: 2026-12-15T22:19:14.987
- Description: Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Difficult to exploit vulnerability allows unauthenticated attacker with network access via SOAP to compromise Oracle SOA Suite.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle SOA Suite accessible data as well as  unauthorized update, insert or delete access to some of Oracle SOA Suite accessible data. CVSS 3.1 Base Score 6.5 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:L/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127439

### CVE-2026-127440 — HIGH (CVSS: 8.1)

- Published: 2026-12-15T22:19:15.143
- Description: Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  Successful attacks require human interaction from a person other than the attacker. Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127440

### CVE-2026-127441 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T22:19:15.293
- Description: Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with access to the physical communication segment attached to the hardware where the Oracle SOA Suite executes to compromise Oracle SOA Suite.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle SOA Suite accessible data as well as  unauthorized update, insert or delete access to some of Oracle SOA Suite accessible data. CVSS 3.1 Base Score 7.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127441

### CVE-2026-127442 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:15.440
- Description: Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via SOAP to compromise Oracle Business Process Management Suite.  Successful attacks of this vulnerability can result in takeover of Oracle Business Process Management Suite. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127442

### CVE-2026-127443 — HIGH (CVSS: 8.5)

- Published: 2026-12-15T22:19:15.600
- Description: Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow (11g+)).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data as well as  unauthorized update, insert or delete access to some of Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 8.5 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127443

### CVE-2026-127444 — HIGH (CVSS: 7.1)

- Published: 2026-12-15T22:19:15.763
- Description: Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data and unauthorized ability to cause a partial denial of service (partial DOS) of Oracle Business Process Management Suite. CVSS 3.1 Base Score 7.1 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:L).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127444

### CVE-2026-127445 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:15.910
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127445

### CVE-2026-127446 — HIGH (CVSS: 8.1)

- Published: 2026-12-15T22:19:16.070
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to exploit vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127446

### CVE-2026-127447 — MEDIUM (CVSS: 6.6)

- Published: 2026-12-15T22:19:16.230
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: Directory Integration Platform).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to exploit vulnerability allows high privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  While the vulnerability is in Oracle Internet Directory, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Internet Directory accessible data as well as  unauthorized update, insert or delete access to some of Oracle Internet Directory accessible data. CVSS 3.1 Base Score 6.6 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:L/A:N).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127447

### CVE-2026-127448 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-15T22:19:16.387
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127448

### CVE-2026-127449 — HIGH (CVSS: 8.2)

- Published: 2026-12-15T22:19:16.560
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in unauthorized ability to cause a hang or frequently repeatable crash (complete DOS) of Oracle Internet Directory and  unauthorized read access to a subset of Oracle Internet Directory accessible data. CVSS 3.1 Base Score 8.2 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127449

### CVE-2026-127450 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:16.710
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127450

### CVE-2026-127451 — CRITICAL (CVSS: 9.8)

- Published: 2026-12-15T22:19:16.930
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127451

### CVE-2026-127452 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:17.097
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127452

### CVE-2026-127453 — HIGH (CVSS: 8.8)

- Published: 2026-12-15T22:19:17.243
- Description: Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-127453
