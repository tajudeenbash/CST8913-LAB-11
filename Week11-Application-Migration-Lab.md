# Week 11 — Tailwind Traders Application Migration Lab
## NAME: BASHIRU TAJUDEEN 
## STUDENT NUMBER : 041289261

**Organization:** Tailwind Traders  
**Assignment:** Week 11 — Application Migration Lab  
**Migration target:** Microsoft Azure  
**Production downtime limit:** 1 hour  
**Document status:** Proposed plan; assessment and owner approval required

## Contents

1. [Task 1 — Set Up Tooling for Discovery](#task-1--set-up-tooling-for-discovery)
2. [Task 2 — Perform Assessment Planning](#task-2--perform-assessment-planning)
3. [Task 3 — Dependency Analysis](#task-3--dependency-analysis)
4. [Task 4 — Validate Assessment Results with Application Owner](#task-4--validate-assessment-results-with-application-owner)
5. [Task 5 — Migration Runbook](#task-5--migration-runbook)
6. [Task 6 — Plan the Migration Waves](#task-6--plan-the-migration-waves)

## Scope and planning assumptions

This is the six task lab framework: discovery, assessment, dependency analysis, owner validation, migration execution and waves. The class slides and assessment results weren't provided. The settings, ports, sizing and business requirements below are all explicit planning proposals, not statements of measured results or of completed owner validation.

Known scope: WEB01 and WEB02 (VMware frontend), APP01 (VMware application/API), SQL01 (physical SQL Server 2017), internal LB01, nightly backups, firewall rules and a max of 60 minutes production outage.

Assume Windows servers, private client access and LB01 distributing to WEB01/WEB02. Confirm this during discovery. If in fact LB01 is the one in front of APP01 then its backend pool and dependency map will need to be updated. Canada Central is a sample target (customer location and residency to be confirmed). The initial plan is to rehost WEB/APP and migrate the SQL databases to SQL Server on an Azure VM. Modernisation will be assessed separately.

## Task 1 — Set Up Tooling for Discovery

### Discovery method and appliances

Choose agentless discovery for all four servers, using two Azure Migrate discovery appliances registered to the same project:

| Appliance | Scope | Reason |
| --- | --- | --- |
| VMware appliance | WEB01, WEB02, APP01 through vCenter | Collects VMware configuration/performance and guest inventory/dependencies; can also support the selected VMware agentless migration path. |
| Physical-server appliance | SQL01 through its address and OS credentials | Uses the physical-server discovery workflow because SQL01 is outside vCenter. It may itself run as a VM; its discovery configuration determines its role. |

Two appliances are a conscious choice for the VMware and physical workflows rather than a requirement for four servers. LB01's config is pulled from its management interface and the network team, so don't assume the server discovery map reflects its forwarding. Appliance based discovery will work in these environments without the need to install a discovery agent on each of the sources. See discovery methods and appliance overview.

Discovery and migration are separate decisions. A physical server lift and shift migration would in fact require a replication infrastructure and a Mobility agent. This plan is a SQL migration via database backup/log restore so it doesn't count a physical replication appliance as one of the two discovery appliances.

### Credentials to prepare

| Purpose | Credentials and permissions |
| --- | --- |
| VMware infrastructure inventory | Dedicated vCenter read-only account scoped to the three VMs and their containing objects; add required guest-operation permissions for inventory and dependency collection. Validate VMware Tools and connectivity to vCenter/ESXi. |
| Software inventory | Dedicated domain account with local administrator rights on the Windows servers for the combined collection workflow; a local administrator account for any non-domain server. Domain Admin is unnecessary. If lower-privilege inventory accounts are used, validate the documented permissions separately from dependency collection. |
| SQL discovery | Windows-authenticated account mapped to a SQL login, or a dedicated SQL-authenticated login. Have the DBA provision Microsoft’s documented low-privilege discovery permission set, including VIEW SERVER STATE, VIEW ANY DEFINITION, database metadata/state access, and required msdb/registry procedure access. A SQL sysadmin account is an available alternative but is broader than necessary; OS admin rights alone do not grant SQL access. |
| Agentless dependency mapping | Local/domain account with administrator rights on Windows targets. VMware additionally needs the vCenter guest-operation permissions and working VMware Tools; physical discovery needs PowerShell remoting/WinRM connectivity. If Linux is discovered, prepare SSH credentials and only the required sudo permissions. |

Store the credentials securely in the appliance config, audit their use and remove the temporary privileges once you've discovered them. Don't put the passwords in this lab file or in GitHub. Check the exact prerequisites against the VMware support matrix, the physical support matrix and the credential guidance.

### Three discovery best practices

1. Capture a representative business cycle. Get 30 days worth of activity in there (including the busy periods), nightly backups, weekly processing and month end work. If a significant seasonal process is missing then extend the observation period, don't size from an idle weekend.
2. Verify collection quality and ensure access is secure. Check appliance health, time sync, DNS, outbound Azure connectivity, credentials, missing metrics and collection errors on a daily basis. Restrict discovery firewall access to the appliances and the approved targets only and treat the dependency exports as sensitive infrastructure information.
3. Reconcile the evidence with people and configuration. Compare the discovery against the CMDB, firewall/LB configs, scheduled tasks, database jobs and owner interviews. Exercise the infrequent workflows. Record the owners and the findings that remain unresolved rather than just treating an empty dependency map as proof that there are no dependencies.

## Task 2 — Perform Assessment Planning

Choose production workload assumptions as this is a live business service. Create an Azure VM assessment for WEB/APP and an Azure SQL assessment which will compare the SQL VM, Managed Instance and SQL Database for SQL01. Production/non-production is the workload type; the actual assessment targets are Azure VM and Azure SQL.

| Setting | Selection and justification |
| --- | --- |
| Target region | Canada Central, provisionally. Obtain owner/security approval for data residency and user latency; verify required VM SKUs, zones, quota, and service availability before committing. Reassess if the business operates elsewhere. |
| Performance history | 30 days of complete representative metrics; review peak trading and backup windows separately. |
| Sizing basis | Performance-based, initially using the 95th percentile. It avoids copying oversized on-premises allocations. Check CPU, memory, disk capacity, IOPS, throughput, and network demand; inspect maxima so important short peaks are not hidden by percentile sizing. |
| Comfort factor | 1.3, providing 30% headroom on assessed utilization. Confirm that forecast growth and peak tests fit; a buffer cannot compensate for missing data or an unsupported configuration. |
| Pricing | Pay-as-you-go, 24 hours/day and 31 days/month for a conservative monthly estimate. Avoid Spot for this production workload. After stabilization, compare one-year reservations or savings plans against actual steady usage before purchasing. |
| Licensing | Baseline license-included PAYG for Windows and SQL because eligible licenses are not established. Produce an alternative Azure Hybrid Benefit estimate only after verifying eligible subscriptions/Software Assurance, core entitlements, edition, and migration overlap rights. |

Use as-is/on-premises sizing purely as a comparison or a temporary fallback in the absence of performance data; you must resolve any collection gaps before you go ahead and approve any production sizing. Check the assessment confidence and the readiness warnings. Include all disks, backups, monitoring, security, connectivity, egress, load balancing and any HA replicas in the total cost (not just the VM compute). Azure Migrate's assessment overview will contain the performance history, the percentile used, the comfort factors and the savings/licensing settings.

## Task 3 — Dependency Analysis

### Application component inventory

| Tier / component | Server | Current environment | Function | Planned Azure target |
| --- | --- | --- | --- | --- |
| Frontend / web | WEB01 | VMware virtual machine | Serves the user interface and calls the application API. | Azure VM in the WEB subnet; backend of the internal load balancer. |
| Frontend / web | WEB02 | VMware virtual machine | Second frontend node; shares incoming requests with WEB01. | Azure VM in the WEB subnet; separate availability zone where supported. |
| Application / API | APP01 | VMware virtual machine | Processes business logic and accesses the database. | Azure VM in the APP subnet. |
| Database | SQL01 | Physical server; SQL Server 2017 | Stores application data and executes database queries. | SQL Server on an Azure VM in the DB subnet, subject to assessment. |
| Internal load balancer | LB01 | On-premises; platform to be confirmed | Distributes private client requests to WEB01 and WEB02, as assumed in this plan. | Azure Standard internal Load Balancer; evaluate Application Gateway if layer-7 functions are required. |
| Backup and network controls | Shared services | Nightly backups and existing firewall rules | Protects data and controls permitted connections. | Validated Azure backup arrangements, NSGs, guest firewalls, and approved network controls. |

### Frontend migration requirements — WEB01 and WEB02

The frontend consists of **both WEB01 and WEB02**. They receive requests through the internal load balancer and call APP01; APP01 then accesses SQL01.

- Inventory website bindings, certificates and private keys, application runtime versions, service accounts, API URLs, local uploads, and session storage.
- Replicate both VMware servers and test isolated Azure copies before production cutover. Keep frontend application versions and configuration consistent.
- Configure the Azure load balancer's private frontend IP, backend pool, rules, and health probes. Verify access to each web server and operation when one node is unavailable.
- Update frontend API settings to the Azure APP endpoint during the coordinated cutover. Confirm DNS, TLS validation, authentication, and page/API response behavior.
- Synchronize any persistent frontend files and preserve required session behavior. Do not assume the servers are stateless until discovery confirms it.
- Keep the original frontend servers available but fenced after cutover, so the pre-write back-out procedure can restore the original service without duplicate production activity.

### Components and expected traffic

Primary flow is private clients → LB01 → WEB01/WEB02 → APP01 → SQL01. The supporting pieces are DNS/AD, time services, certs, backup storage and scheduler, monitoring/security agents, patch sources, any external integrations. You need to confirm the shared file storage, session state, email, identity providers and licensing servers (i.e. you don't assume the frontend is stateless).

The following is a candidate dependency register. The ports listed are proposed defaults against which to verify observed traffic and configuration, not discovered facts. Create narrowly scoped source/destination rules from the validated register.

| ID | Source → destination | Port/protocol or service | Validation and migration action |
| --- | --- | --- | --- |
| D01 | Private clients → LB01 | TCP 443 / HTTPS | Confirm application hostname, TLS ownership, client networks, and internal VIP. |
| D02 | LB01 → WEB01/WEB02 | TCP 443; TCP 80 only if configured | Export backend rules, persistence, timeout, and TLS behavior; reproduce intended behavior in Azure. |
| D03 | LB health probes → WEB nodes | Configured TCP/HTTP/HTTPS probe port/path | Use a readiness endpoint and verify probe access through NSGs and guest firewalls. |
| D04 | WEB01/WEB02 → APP01 | TCP 443 / HTTPS API, assumed | Inspect API base URLs, authentication, certificates, retries, and actual listening port. |
| D05 | APP01 → SQL01 | TCP 1433 / TDS, assumed | Confirm instance name/static port, encryption, database names, and driver support. SQL Browser UDP 1434 is needed only if instance discovery is used. |
| D06 | All servers → DNS | UDP/TCP 53 | Validate private zones, forwarding, aliases, and resolution from both sites. |
| D07 | Domain members → AD controllers | Kerberos TCP/UDP 88; LDAP/LDAPS TCP 389/636; SMB TCP 445; RPC TCP 135 plus approved dynamic range as required | Validate domain authentication, service accounts, SPNs, GPO, and the actual AD flow requirements; do not open every listed port indiscriminately. |
| D08 | Servers → time service | UDP 123 / NTP | Preserve time synchronization for authentication and logging. |
| D09 | SQL01/backup components → backup repository | Existing SMB TCP 445 or HTTPS TCP 443, product dependent | Confirm nightly schedule, log backups, retention, encryption, credentials, and a successful restore. |
| D10 | Servers → monitoring/security endpoints | Usually outbound TCP 443 | Inventory actual vendor endpoints, proxies, agents, alerts, and private connectivity options. |
| D11 | Servers → patch sources | TCP 443 or WSUS TCP 8530/8531, if used | Confirm repository and maintenance schedule; preserve required egress. |
| D12 | APP01 → external APIs/identity provider | HTTPS TCP 443, if present | Capture FQDNs, certificates, credentials, egress-IP allowlists, rate limits, and test/sandbox endpoints. |
| D13 | APP01 → SMTP relay | TCP 25 or 587, if present | Confirm whether email is required and test the approved relay from Azure. |
| D14 | WEB/APP → file share or license service | SMB TCP 445 or vendor-specific port, if present | Locate uploads/session files and machine/IP-bound licenses; migrate or retain a tested reachable service. |

Agentless mapping samples TCP connections so you'll need to augment it to cover UDP, short lived connections, scheduled jobs, offline integrations and load balancer flows. See dependency analysis behavior.

### Noise filtering

Exclude scanner probes, one-off admin RDP/SSH sessions, discovery appliance collection traffic, unrelated server chatter, loopback traffic and any duplicate/retransmitted observations from the application wave map. Do keep an audit trail of why they were filtered. Unexplained traffic is an investigation item.

DNS, AD, backup, monitoring, security and patching are shared operational dependencies rather than disposable noise. Show them individually so the application map remains readable, but do keep and test their access. Don't just filter out a fairly infrequent business job because it only occurs once.

### Business requirements to collect and confirm

No owner interview was provided. This is the proposed requirements record for owner sign-off, with the one hour time limit already set by the scenario.

| Requirement | Proposed record / confirmation needed |
| --- | --- |
| Business criticality | High: failure blocks the application’s business transactions. Confirm business owner, affected users, peak periods, financial impact, and escalation contacts. |
| Uptime | Propose 24×7 operation and a 99.9% monthly application availability objective, subject to approval and an explicit planned-maintenance policy. This is an application objective, not a guaranteed Azure SLA. |
| Migration downtime | Maximum 60 minutes from stopping production requests/writes until useful service is restored, including rollback when required. Approve the exact off-peak window and communications. |
| Data loss and recovery | Propose zero committed-transaction loss during planned cutover; propose operational RPO ≤15 minutes and RTO ≤60 minutes, subject to restore testing and owner approval. Nightly backups alone do not meet a 15-minute RPO. |
| Data classification | Assume confidential business/customer information until classified. Confirm personal/payment data, residency, retention, access, encryption, and audit requirements. |
| Licensing | Verify Windows/SQL editions, license quantities and mobility rights, third-party runtime licenses, license-server access, and hardware/IP-bound activation. |
| Patching | Agree monthly OS/SQL maintenance, emergency patch deadlines, vendor-supported versions, test approval, and restart ordering. Avoid an untested major SQL upgrade during cutover. |
| Firewall and IP | Use private tier subnets, nonoverlapping address ranges, restricted management access, and least-privilege east-west rules. Inventory hard-coded IPs and partner allowlists; approve new VIPs and deterministic outbound IP where required. |
| Acceptance | Owner approves representative login, read/write, reporting, and batch workflows; proposed performance criterion is no more than 10% regression in p95 response time versus the agreed baseline under the same load. |

If a 99.9% monthly objective includes planned downtime, a full 60-minute outage would exceed its approximately 43-minute allowance in a 30-day month. Resolve that policy conflict before approval rather than assuming that meeting the migration window automatically meets the uptime objective.

## Task 4 — Validate Assessment Results with Application Owner

### Three candidate VM sizes

The lab assumes an assessment is complete, but no report or metrics were provided. These are illustrative recommendations to validate, not asserted Azure Migrate findings.

| Tier | Candidate size | Reason and approval evidence |
| --- | --- | --- |
| WEB01 and WEB02, each | Standard_D2s_v5 — 2 vCPU, 8 GiB RAM | Starting point for modest frontend demand; prove that one node can handle expected traffic while the other is unavailable. |
| APP01 | Standard_D4s_v5 — 4 vCPU, 16 GiB RAM | More CPU/memory for API processing; verify concurrent requests, runtime memory, worker limits, and DB connection pools. |
| SQL01 target | Standard_E8s_v5 — 8 vCPU, 64 GiB RAM | Memory-oriented starting point for SQL caching; validate active memory, query latency, CPU/core licensing, storage latency, IOPS, and throughput. |

The Dsv5 and Esv5 specs define these capabilities. Confirm regional capacity/quota and supported disks. These series have no local temp disk (i.e. you must explicitly provision SQL tempdb storage). Separate out and size your SQL data, log and tempdb storage based on measurement (VM size alone does not determine database performance).

### Replacement and optimization decisions

* LB01: Replace its layer 4 role with an Azure Standard internal Load Balancer (using a private frontend IP, two WEB backends and the appropriate tested probes). If the source provides for TLS termination, cookie routing or WAF then consider an internal Application Gateway rather than a layer 4 load balancer as the latter will not replicate those features. Probe rules should be validated separately from client traffic. See Load Balancer security guidance.
* WEB: Place the two nodes across availability zones where supported and test node failure. Confirm shared session/upload state prior to calling them stateless.
* APP: APP01 is still a single point of failure. If the approved availability target requires it then add a second application instance with internal balancing and prove that the jobs, sessions and application licensing can support multiple nodes.
* SQL: A single SQL VM is also a single point of failure. An edition compatible Always On availability group (or an appropriate managed service tier) may need to be evaluated if this is required by the agreed uptime/recovery objectives. You'll need to consider the additional replicas, quorum, endpoints, failover and the cost implications. Don't go and invent a cluster that may or may not exist. One VM won't give you database HA.
* Operations: Replace or adapt the backups, monitoring, patching and network controls. Keep the nightly backups and introduce SQL log backups to meet the approved RPO. You need to prove you can restore, not just that the backup job has succeeded.

### SQL migration options

| Option | Benefits | Compatibility and migration implications |
| --- | --- | --- |
| Rehost to SQL Server on an Azure VM — selected initial path | Full OS/instance control; closest fit for existing SQL Server dependencies. | Tailwind manages patching, backup, HA, and SQL licensing. Pre-seed through full backup and continuous log restores, then transfer final logs during the outage. Inventory logins/SIDs, SQL Agent jobs, linked servers, certificates, and instance settings separately. |
| Azure SQL Managed Instance | Managed platform with broad instance compatibility and SQL Agent support. | Assess unsupported features, networking, authentication, linked servers, and performance. Use a supported online migration approach after compatibility and rehearsal gates pass. Do not assume complete feature parity. |
| Azure SQL Database | Managed database service with less infrastructure administration and scaling options. | Requires database-level compatibility and application changes for unsupported instance-level features, SQL Agent workflows, or cross-database behavior. Treat it as modernization unless testing proves a simple migration is feasible. |

See Microsoft's Azure SQL comparison and SQL VM migration guide.

### Owner validation and release decision

Assess the review for readiness, confidence, sizing, cost, unsupported OS/software and database compatibility with the owner, DBA, networking and operations teams. For each of the D01-D14 entries, record the actual endpoints/ports, owner, Azure disposition, firewall rule, test case and result. Where appropriate, explicitly state that any of the optional integrations are not applicable. Reconcile the scheduled tasks, SQL jobs, LB rules and application config against the observed map.

Dependency completeness: pending evidence. SLA: not yet demonstrated. Downtime: conditionally feasible. Only approve once all the required flows have passed, all the critical outstanding findings have been closed, the availability design has been accepted and a full rehearsal has demonstrated the timeline below (including rollback). The infrastructure SLAs on their own will not prove end to end application availability.

## Task 5 — Migration Runbook

### Roles and pre-migration gates

The migration lead has the clock and the go/no-go; the DBA has data consistency; the infra lead has VM replication/startup; the network lead has DNS, routing and LB rules; the app owner has acceptance; operations have monitoring and backup handover.

1. Complete tasks 1-4 and record the sign-offs, incident contacts, change window, baseline performance and the exact rollback commands/procedures in the ops change record. The lab itself doesn't require any code.
2. Build the Azure landing zone: subscription/resource groups, RBAC, private WEB/APP/DB subnets, NSGs, route tables, VPN/ExpressRoute, DNS forwarding, approved egress, logging, alerting and restricted administrative access. Test bandwidth and latency.
3. Reserve your target private IP addresses via your Azure network config. Log your old and new endpoints and export your current DNS, firewall, LB and app settings. Reduce the relevant DNS TTLs to 300 seconds (at least one previous TTL period) prior to cutover and take into account client side DNS caching.
4. Deploy the target LB, probes, certs and backend rules. Allow the AzureLoadBalancer probe source in the NSGs and the documented probe source in the guest firewalls (check normal client traffic separately). See health probes.
5. Enable VMware agentless replication on WEB01/WEB02/APP01. Complete the initial sync and fix the health errors. Do test migrations in an isolated network with a test SQL copy (i.e. don't do it on the production SQL). During the test migrations block production email, jobs and external writes. Don't attach the duplicate domain identities to the production network.
6. Provide the SQL target with a supported, compatible version/edition and a tested patch level. Where possible, use the same SQL major version for this initial move (unless of course the upgrade has its own separate approval). Validate collation, compatibility level, drivers, authentication, storage layout and encryption certificates/keys.
7. Put the databases in an appropriate full recovery/log backup configuration. Do a full backup restore to Azure with no recovery and then continuously copy/restore the subsequent transaction logs in order. Verify the log chain and measured lag. Co-ordinate with the existing backup jobs to ensure that no required log file is missed. Pre-migrate the instance objects securely and leave the target jobs disabled.
8. Validate your app and API endpoint settings using private DNS aliases where available. Inventory all connection strings in your app files, services, scheduled tasks, reports and secret stores. Check the TLS certificate names and SQL SPNs for the aliases. Don't publish connection string passwords.
9. Test restore and rollback. Confirm that the source databases and source VMs can be restarted within the reserved rollback time. Test the final replication delta, boot time, DNS refresh and transaction validation under a realistic load. Large restores and the initial copies must complete prior to the outage.
10. Freeze the application/configuration changes and alert the stakeholders. Schedule any conflicting backup/batch jobs around the cutover so that they don't break the SQL log chain. A no-go if replication lag, remaining logs, network health, backup recovery or staffing would in any way compromise the window.

### Coordinated production cutover: maximum 60 minutes

Times are rehearsal targets not guarantees. At minute 40 you're either committed to Azure or you do a rollback immediately. The fallback has to be rehearsed to get the service back by minute 60.

| Elapsed time | Owner | Action and exit evidence |
| --- | --- | --- |
| 00–05 min | Application lead / DBA | Enter maintenance mode; drain LB connections; stop all writers, schedulers, integrations, and API services. Confirm no business writes remain and record the final transaction watermark. Keep clients blocked throughout validation. |
| 05–15 min | DBA; infrastructure lead in parallel | DBA takes and transfers final/tail-log backups and restores through the final source log position. Fence the source SQL database against writes. Infrastructure lead stops source WEB/APP VMs, performs final replication, and completes their planned migrations. Both streams must finish within their tested budgets. |
| 15–22 min | DBA / infrastructure | Recover target databases only after all required logs are applied; verify databases online and logins usable. Boot Azure APP/WEB nodes with public/client ingress and background jobs still blocked. Verify domain connectivity and service health. |
| 22–28 min | Application / network leads | Point APP database connections to the Azure SQL endpoint and WEB API connections to Azure APP. Update private DNS application alias to the Azure LB VIP and database/API aliases as designed; refresh connection pools and caches. Keep maintenance access enforced at the network/application layer. |
| 28–40 min | Owner / QA / DBA | Test through the production hostname from representative client networks: authentication, reads, controlled test writes, API calls, reporting, probe/backend health, and record counts/business totals. Test writes use isolated test records and cause no external side effects. Verify source write fences remain active. |
| At 40 min | Migration lead + owner + DBA | Go only if acceptance passes, final data reconciliation is clean, and there are no critical errors. Otherwise invoke the back-out plan. Do not spend the rollback reserve troubleshooting. |
| 40–50 min, success path | Application / operations | Open Azure to business traffic, resume required jobs on Azure only, verify live transactions and monitoring, and keep old endpoints fenced. This is the business-write commitment point. |
| 50–60 min, success path | Operations / owner | Confirm useful service from all required client paths, check errors/latency, and report restoration time. Keep the response team engaged for hypercare. |

The one hour objective can only be achieved if the rehearsal proves these budgets. If final log restore, migration finalisation or boot time exceeds its allowance then reduce the outstanding work and re-run the rehearsal prior to booking production cutover.

### DNS, connection strings, load balancing, and SQL controls

- **DNS:** Update the application hostname to the Azure load balancer's private frontend IP and update API/database aliases as planned. Validate resolution from on-premises and Azure clients. Refresh cached connections where required. DNS changes alone do not fence the old environment; block source writers and old backend traffic.
- **Connection strings:** Update APP01's SQL server/instance endpoint and WEB01/WEB02's API base URL. Check scheduled tasks, reporting tools, service configuration, and secret stores for old endpoints. Preserve the validated database names and authentication settings, reload connection pools, and verify TLS certificate names and SQL SPNs where applicable. Never include passwords in this document.
- **Load balancer:** Confirm the private frontend IP, backend membership, rules, session affinity requirements, idle timeout, and health probe behavior. Test each web node individually and with one node removed.
- **SQL:** Check all user databases, logins and SIDs, permissions, SQL Agent jobs, linked servers, credentials, TDE/backup keys, service accounts, and application drivers. A database backup/restore does not automatically migrate server-level objects. Enable production jobs only on the active environment.

### Post-migration validation checklist

- [ ] Owner confirms login, authorisation, primary read/write workflow, reports and scheduled processing.
- [ ] DBA confirms final source log position has been applied, database integrity checks have passed in the rehearsal/prechecks and key counts/business totals and the latest committed records all reconcile post cutover.
- [ ] Both web nodes are healthy, node removal test passes and APP/SQL connectivity works through the appropriate rules.
- [ ] DNS resolves correctly from both on-prem and Azure clients. Certs, aliases and SQL auth all work.
- [ ] D01-D14 flows are required to pass; the prohibited direct client to DB and public administration paths remain blocked.
- [ ] Response time/error rate and CPU/memory/disk metrics all meet the approved baseline.
- [ ] Nightly backups and regular SQL log backups run on the new target. Restore testing has confirmed the agreed RPO/RTO.
- [ ] Monitoring, alerts, security agents, patch schedules and operational ownership are all active.
- [ ] Only the Azure environment has the production schedulers/integrations running on it. The old servers are still all in the "fenced" state.
- [ ] Owner to approve on completion of at least one successful nightly processing cycle. Source systems to be retained for a proposed 7 day rollback retention period and only then decommissioned following acceptance and retention checks.

### Back-out plan

Triggers: failed data reconciliation, inaccessible auth/db, critical business test failure, unacceptable performance, unresolved network issues or failure to achieve go by minute 40.

Before Azure accepts business writes:

1. At 40 minutes keep maintenance mode on and block the Azure clients, jobs, integrations and database writers. Confirm that Azure has no new business transactions to preserve (isolated test writes can be thrown away).
2. By minute 45 restore the old DNS aliases, application connection settings and LB rules from the recorded config. Stop/fence the Azure app nodes to prevent a duplicate execution.
3. By minute 50, recover SQL01 if the tail-log operation has left it in a restoring state, check that the original database is writable and then restart source APP and then WEB services. Only start the source schedulers once you've done the above checks.
4. By minute 55, verify the authentication and a representative source transaction from the client networks (including those with cached DNS). Re-open the original LB path and confirm useful service.
5. By minute 60, confirm restoration with the owner, log the incident and data state and plan the remediation/rehearsal prior to any further attempt.

After Azure accepts business writes: reverting the DNS to the old SQL database would result in the loss or forking of committed data. Writers must be frozen immediately and either the forward path fixed in Azure or a separately rehearsed reverse sync/restore and reconciliation procedure executed. A simple pre-write rollback is no longer an option. Recovery within the original hour is not guaranteed at that point; if the owner requires that guarantee upon reopening then a tested bidirectional recovery design becomes an additional release requirement. You must never allow both databases to accept production writes at the same time.

## Task 6 — Plan the Migration Waves

Treat the waves as preparation and test waves followed by one coordinated production release. WEB calls APP and APP calls SQL; APP doesn't rely on WEB for its database service. Don't move any production tier into a cross-site configuration just to match a server by server example.

| Wave | Servers / components | Work and production state | Reason and exit gate |
| --- | --- | --- | --- |
| Wave 1 | WEB01, WEB02; Azure replacement for LB01 | Build shared network/DNS/security prerequisites, replicate WEB nodes, and test isolated copies with the Azure LB. Production stays on-premises. | Lower data risk makes frontend/LB behavior a useful early pilot. Prove certificates, sessions, backend health, single-node capacity, and rollback. If local state exists, include its synchronization plan before proceeding. |
| Wave 2 | APP01 plus staged WEB copies and a restored test SQL database | Replicate/test APP; validate WEB → APP → test SQL end to end, integrations, identities, latency, and jobs. Production stays on-premises. | Resolves tightly coupled API/database behavior without risking production writes. Exit requires owner-approved functional/load testing and complete dependency rules. |
| Wave 3 | SQL01 database migration; final cutover of WEB01, WEB02, APP01, LB/DNS | Complete SQL pre-seeding and log synchronization before the outage, then execute Task 5 for all production tiers within one window. | SQL has the highest data-consistency risk. All dependent tiers switch together, backed by a timed rehearsal and a minute-40 rollback gate. Exit requires owner acceptance, reconciled data, service restoration ≤60 minutes, and operational handover. |

The grouping strikes a balance between early testing of the lower risk components and the application's high business criticality. The earlier waves can be discarded and re-run without any production downtime. In the final wave you start services in dependency order (SQL, APP, then WEB/LB) and stop the writers in the reverse order. Only the final release will consume the production downtime window.

Final release gate: approved requirements and assessment, complete dependency tests, compatible SQL target, synchronized data, working backups, validated source recovery, and a successful timed rehearsal. This document is a proposed migration plan; it does not represent a migration already executed or an owner approval already received.
