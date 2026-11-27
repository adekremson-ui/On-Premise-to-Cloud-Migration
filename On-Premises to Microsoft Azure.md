# On-Premises to Microsoft Azure

Migration strategy, total cost of ownership and optimization roadmap.

## Executive Summary

A hypothetical UK organization supporting 200 employees is approaching the end of its five-year hardware lifecycle. Management is evaluating whether replacing its existing data centre infrastructure or migrating to Microsoft Azure provides better financial and strategic value. The proposed solution combines IaaS, PaaS and SaaS rather than applying a uniform lift-and-shift strategy.

The assessment considers discovery, readiness, application dependencies, security, migration execution, rollback, decommissioning and continuous improvement. Azure Migrate is selected as the proposed assessment and server migration platform; it is not deployed or used in this theoretical exercise.

## Business Case at a Glance

| Five-Year Scenario | TCO (illustrative) |
| --- | --- |
| On-premises, 10% growth | £290,576.50 |
| Azure, 10% growth | £302,109.72 |
| Azure, optimized, 10% growth | £291,120.54 |
| Additional optimized Azure cost | £544.04 |

Recommendation: proceed conditionally with phased migration, subject to validation of compatibility, realistic service pricing, recovery targets and licensing. The cloud case is primarily strategic under the growth scenario, not a guaranteed cost saving.

## Report Contents

| Section | Coverage |
| --- | --- |
| 1–2 | Business assumptions, discovery and workload assessment |
| 3–4 | All migration Rs, target architecture and Azure Migrate selection |
| 5–6 | Migration lifecycle, test migration, cutover and cleanup |
| 7–8 | TCO calculations, cash flow and sensitivity |
| 9–10 | Optimization roadmap, security, sustainability and recommendation |
| 11 | Official Microsoft documentation |

Scope: all figures and performance metrics are invented for teaching purposes. No live assessment, deployment or pricing calculator export has been performed.

# 1 | Business Assumptions and Inventory

| Parameter | Assumption |
| --- | --- |
| Organization | UK company, 200 employees |
| Infrastructure | 3 physical virtualization hosts, 9 VMs |
| Hardware age / refresh | 5 years / every 5 years |
| Assessment period | 5 years; GBP; nominal undiscounted cash flows |
| Growth | 10% annually; applied to selected costs |
| Availability | 24/7 services; workload-specific recovery targets |
| Azure regions | UK South; UK West if justified |
| Compliance | UK GDPR and internal security policies |
| Licensing | Potential Azure Hybrid Benefit eligibility, unverified |

## Existing Workload Inventory

| Workload | VMs | vCPU/VM | RAM/VM | GB/VM |
| --- | --- | --- | --- | --- |
| Finance | 2 | 4 | 16 GB | 256 |
| Web | 2 | 2 | 8 GB | 128 |
| SQL Server | 2 | 8 | 32 GB | 512 |
| Reporting | 1 | 4 | 16 GB | 256 |
| Exchange | 2 | 4 | 16 GB | 512 |
| Total | 9 | 40 total | 160 GB | 3,072 |

The three hosts share storage and network infrastructure. Identity, DNS and other shared corporate services are assumed to remain separately provided; their integration is in scope, but their common costs are excluded from both scenarios. Any incremental hybrid costs must be included before approval.

## Current Architecture (Logical View)

| Access layer | Compute layer | Data / shared services |
| --- | --- | --- |
| Employees and customers → firewall / network | Three virtualization hosts → finance, web, reporting, SQL and Exchange VMs | Shared storage, backup, AD DS and DNS |

Finance, web and reporting depend on the shared SQL Server platform. Migration sequencing must preserve connectivity and database compatibility until all dependent applications have moved.

# 2 | Task 1 – Discovery and Assessment

## Stakeholders and Responsibilities

| Stakeholder | Responsibility |
| --- | --- |
| Sponsor / project manager | Business approval, delivery, risk and change coordination |
| Application owners / developers | Requirements, compatibility, code changes and acceptance |
| Cloud and networking teams | Landing zone, connectivity, DNS, migration and infrastructure |
| Security / compliance | Security controls, privacy and risk acceptance |
| Database administrators | Compatibility, data transfer and reconciliation |
| Finance / FinOps | Cost model, licensing and budget |
| Service operations | Monitoring, incident response, recovery and handover |

## Assumed Performance Profile

| Workload | Avg CPU | Peak CPU | Avg RAM |
| --- | --- | --- | --- |
| Finance | 25% | 65% | 50% |
| Web | 35% | 85% | 60% |
| SQL | 45% | 80% | 75% |
| Reporting | 15% | 90% | 40% |
| Exchange | 30% | 60% | 55% |

Discovery would capture OS and software versions, CPU and memory trends, disk IOPS and throughput, network latency, licences, certificates, identities, scheduled jobs and dependencies over representative normal and peak periods. Reporting is a candidate for event-driven compute because utilisation is low except during scheduled runs.

## Business Continuity Targets

| Workload | Criticality | RTO | RPO |
| --- | --- | --- | --- |
| Finance | High | 2 hours | 15 minutes |
| Web | High | 1 hour | 15 minutes |
| SQL | Critical | 1 hour | 15 minutes |
| Reporting | Medium | 8 hours | 24 hours |
| Email | High | 4 hours | 1 hour |

RTO is acceptable recovery time; RPO is acceptable data loss measured in time. These are proposed targets, not guaranteed service capabilities. Test restores, replication and failover must validate them. For SaaS, confirm provider recovery capabilities and retention arrangements.

# 3 | Task 2 – Migration Strategies

The assignment requires five core Rs. The wider rationalization framework adds Re-platform, Retain and Retire; terminology varies across frameworks.

| Strategy | Meaning and example |
| --- | --- |
| Rehost | Lift and shift with minimal change; Windows application to Azure VMs. |
| Re-platform | Move to a managed platform with limited changes; SQL Server to SQL Managed Instance. |
| Refactor | Modify code for cloud compatibility; stateless web app with managed identities. |
| Rearchitect | Redesign major components; split shared database into application databases. |
| Rebuild | Develop a new cloud-native implementation; reporting with Azure Functions. |
| Replace / Repurchase | Adopt a commercial or SaaS alternative; Exchange Online. |
| Retain | Keep a workload where migration is not justified; hardware-dependent systems. |
| Retire | Decommission unused or duplicated services after data retention checks. |

## Workload Mapping

| Workload | Selected R / target | Effort / risk | Benefit |
| --- | --- | --- | --- |
| Finance | Rehost / Azure VMs | Low / medium | Minimal code change |
| Web | Refactor / App Service | Medium / medium | Managed scaling |
| Database | Rearchitect / Azure SQL Database | High / high | Managed data platform |
| Reporting | Rebuild / Functions + Storage | High / medium | Usage-based compute |
| Email | Replace / Microsoft 365 | Medium / medium | Reduced server administration |

## Decision Rationale

Finance: preserve Windows-specific and third-party components to limit business risk. Use two VMs, managed disks, backup and monitoring; validate vendor support for the target database before migration.

Web: refactor for stateless instances, managed identities, external configuration and automated scaling. App Service is proportionate to a small web application; AKS would add unnecessary orchestration complexity.

Database: split shared databases and redesign incompatible dependencies. Check SQL Agent jobs, cross-database queries, authentication and stored procedures. If unsupported, consider SQL Managed Instance or SQL Server on VMs instead.

Reporting: rebuild scheduled processing using Functions and Storage; validate report accuracy, execution limits and scheduling. Email: replace Exchange with Exchange Online; validate mailbox migration, identity, retention and routing.

# 4 | Target Architecture and Tooling

## Azure Landing Zone Design

| Component | Proposed design |
| --- | --- |
| Governance | Management groups, Policy, tags and budgets |
| Subscriptions | Connectivity, management, production and non-production separation |
| Connectivity | Hub-and-spoke VNets, site-to-site VPN during migration; retain only required links |
| Ingress / network security | HTTPS, WAF, NSGs and proportionate firewall controls |
| Private access | Private endpoints and central private DNS for sensitive supported PaaS services |
| Identity / secrets | Entra ID, RBAC, managed identities and Key Vault |
| Observability | Azure Monitor, Application Insights and Log Analytics |
| Resilience | Availability zones where supported; backup and recovery plans |
| Deployment | Terraform modules and CI/CD pipelines |

## Logical Target Architecture

| Source | Connection | Destination |
| --- | --- | --- |
| Corporate users | VPN / hub / private DNS | Finance VMs → Azure SQL Database |
| Internet customers | HTTPS / WAF | App Service → Azure SQL Database |
| Scheduled reporting | Functions / private access | Azure SQL Database and Storage |
| Employees | Entra ID / internet | Microsoft 365 Exchange Online |
| All Azure workloads | Central governance | Monitor, Defender, Policy, Backup, Key Vault |

Non-production is isolated from production. The target design is deliberately proportionate; dedicated firewall, WAF, regional DR and other shared services must be individually costed and justified before implementation.

## Why Azure Migrate?

Azure Migrate is selected as the proposed central platform because it combines discovery, dependency analysis, readiness assessment, performance-based sizing, business case modelling and migration orchestration for supported workloads. It reduces fragmented inventory and planning, and enables eligible servers to be replicated, tested in isolation and cut over in a controlled manner. [1–4]

Azure Site Recovery is principally a disaster recovery service. Although it supports replication and test failover, it is not a substitute for Azure Migrate discovery, assessment and business case capabilities. It may be considered separately for ongoing recovery requirements. [5]

# 5 | Migration Tooling and Lifecycle

## Workload-Specific Tool Selection

| Workload / stage | Proposed tool and reason |
| --- | --- |
| Discovery and assessment | Azure Migrate appliance and assessment; inventory, dependencies, readiness, sizing, business case. |
| Finance rehost | Azure Migrate: Migration and modernisation; supported server replication, test migration and cutover. |
| Web refactor | App Service assessment and CI/CD; compatibility checks and code deployment. |
| Database re-architecture | Azure Database Migration Service where supported, schema conversion and custom transformation/reconciliation. |
| Reporting re-build | Functions, Storage, Terraform and CI/CD; new code rather than server replication. |
| Email replacement | Exchange Online migration tools; mailbox transfer and routing. |
| Azure foundation | Terraform and CI/CD; repeatable infrastructure. |
| Operations | Azure Advisor, Cost Management, Monitor and Defender for Cloud. |

Azure Migrate is a proposed tool, not a completed activity. Its supported source platforms and migration methods would be confirmed during implementation. It cannot perform application redesign or every database transformation automatically.

## End-to-end Migration Lifecycle

| Phase | Activities and Exit Criteria |
| --- | --- |
| 1. Discovery | Inventory, dependencies, stakeholders, business impact and licensing. Exit: inventory approved. |
| 2. Assessment | Readiness, compatibility, sizing, cost and risks. Exit: target architecture and business case approved. |
| 3. Planning / readiness | Landing zone, VPN, DNS, identity, policies, backup, wave plan. Exit: platform and connectivity validated. |
| 4. Replication / test migration | Initial data transfer or replication, isolated test copies and test scripts. Exit: tests and rollback approved. |
| 5. Production migration | Change approval, synchronization, cutover, smoke tests. Exit: business owner sign-off. |
| 6. Hypercare | Monitor, resolve defects, document and hand over. Exit: stable service and operational acceptance. |
| 7. Cleanup | Stop replication, remove temporary resources and approved source systems. Exit: assets and costs reconciled. |
| 8. Optimization | Right-size, review commitments, governance and continuous improvement. |

# 6 | Migration Execution and Cleanup

## Illustrative 16-week delivery plan

| Weeks | Activity / wave |
| --- | --- |
| 1–2 | Discovery |
| 2–4 | Assessment |
| 3–5 | Wave 0: landing zone |
| 5–7 | Test migrations |
| 7–8 | Wave 1: email |
| 8–10 | Wave 2: database and web |
| 10–11 | Wave 3: finance |
| 5–12 | Wave 4: reporting rebuild and release |
| 12–14 | Hypercare |
| 15–16 | Cleanup and optimization |

The sequence assumes finance and reporting compatibility with the new database is demonstrated before its cutover. If not, retain the original database temporarily or migrate dependent workloads as a coordinated group. The schedule is illustrative, not a delivery commitment.

## Test Migration Acceptance Criteria

| Test | Required result |
| --- | --- |
| Connectivity / DNS / identity | Required ports, names and authentication work |
| Functionality / UAT | Critical business transactions pass; owners approve |
| Performance | Agreed latency and peak-load requirements met |
| Data integrity | Counts, checksums and business totals reconcile |
| Security | No unresolved critical findings |
| Recovery / rollback | Restore and rollback rehearsed against RTO/RPO |

Isolate test workloads, disable scheduled jobs and outbound production email, prevent writes to production databases, and use masked data where appropriate.

## Production Cutover and Rollback

Obtain change approval; notify users; verify backups; complete initial transfer; quiesce writes; synchronize final changes; reconcile data; update application connection strings and DNS; execute smoke tests; reopen access; monitor and obtain sign-off. For a database redesign, validate transformed schemas and transactions before final cutover.

Rollback triggers: failed critical functionality, unconfirmed data integrity, security failure or exceeded downtime window. Restore source connectivity and configuration only after reconciling any new target writes; reverse synchronization or transaction recovery must be rehearsed to avoid data loss.

## Hypercare and Post-Migration Cleanup

Monitor availability, errors, performance, security and spending for two weeks. Hand over diagrams, runbooks, Terraform, dashboards, recovery procedures and ownership. After rollback expiry and approval, archive retained data, stop replication, remove test VMs, disks, snapshots, temporary accounts, DNS and firewall rules; decommission source VMs and unnecessary hardware, terminate avoidable contracts and update CMDB and cost baselines. Preserve required hybrid connectivity and securely dispose of equipment.

# 7 | Task 3 – TCO Calculation Sheet

CapEx requires upfront infrastructure investment; OpEx covers recurring operations. Azure generally shifts spending toward consumption, although prepaid commitments and migration investments may also be required. Existing hardware purchase costs are sunk; the comparison uses the upcoming refresh rather than historical acquisition costs.

## On-Premises Capital and Recurring Costs

| Component | One-off | Annual |
| --- | --- | --- |
| 3 physical servers × £8,000 | £24,000 | — |
| Shared storage | £10,000 | — |
| Network equipment | £5,000 | — |
| Software licensing | — | £10,000 |
| Electricity and cooling | — | £4,000 |
| Facilities | — | £5,000 |
| Maintenance | — | £3,000 |
| Allocated administration | — | £20,000 |
| Backup and security | — | £5,000 |
| Total | £39,000 | £47,000 |

## Azure Recurring Cost Assumptions

| Service | Monthly | Annual |
| --- | --- | --- |
| 2 finance VMs | £400 | £4,800 |
| Managed disks | £100 | £1,200 |
| App Service | £200 | £2,400 |
| Azure SQL Database | £600 | £7,200 |
| Functions | £50 | £600 |
| Storage | £50 | £600 |
| Microsoft 365 (200 × £6) | £1,200 | £14,400 |
| Backup | £100 | £1,200 |
| Defender for Cloud | £100 | £1,200 |
| Monitor | £100 | £1,200 |
| Networking | £200 | £2,400 |
| Allocated administration | £1,000 | £12,000 |
| Total | £4,100 | £49,200 |

Budget allocations are hypothetical, not SKU prices. WAF, private endpoints, non-production, Key Vault, cross-region resilience and retained infrastructure must be explicitly costed if incremental. The £6 email licence assumption does not imply that all Entra or Microsoft 365 security features are included.

# 8 | Five-Year Financial Analysis

## One-off Migration Costs

| Activity | Cost |
| --- | --- |
| Discovery / assessment | £1,500 |
| Landing zone | £2,500 |
| Refactor and rebuild | £4,000 |
| Database and server migration | £2,500 |
| Test and validation | £1,500 |
| Training / documentation | £1,000 |
| Parallel infrastructure | £1,000 |
| Decommission / contingency | £1,000 |
| Total | £15,000 |

Assumes existing internal engineers and limited incremental costs. Major redevelopment, external consultancy or extended parallel running could materially increase this figure.

## Constant-Cost Comparison

| Scenario | Calculation | Five-year total |
| --- | --- | --- |
| On-premises | £39,000 + 5 × £47,000 | £274,000 |
| Azure | £15,000 + 5 × £49,200 | £261,000 |
| Savings | £274,000 − £261,000 | £13,000 (4.74%) |

Azure avoids £24,000 of initial expenditure but costs £2,200 more annually before growth. The constant-cost case does not guarantee a saving beyond the five-year period.

## Growth-Adjusted Cash Flow

Year t: on-premises = £32,000 + £15,000 × 1.10^(t−1), plus £39,000 in year 1. Azure = £12,000 + £37,200 × 1.10^(t−1), plus £15,000 in year 1. The on-premises variable portion is licensing, backup and security; the Azure variable portion is all service expenditure. Hardware is assumed to have sufficient headroom. No inflation, VAT, financing, discounting or residual value is modelled.

| Year | On-Premises | Azure | Cumulative Savings |
| --- | --- | --- | --- |
| 1 | £86,000.00 | £64,200.00 | £21,800.00 |
| 2 | £48,500.00 | £52,920.00 | £17,380.00 |
| 3 | £50,150.00 | £57,012.00 | £10,518.00 |
| 4 | £51,965.00 | £61,513.20 | £969.80 |
| 5 | £53,961.50 | £66,464.52 | £-11,533.22 |
| Total | £290,576.50 | £302,109.72 | £-11,533.22 |

With growth, Azure costs £11,533.22 more over five years. The comparison is conditional on on-premises spare capacity and the ability to eliminate allocated data centre costs.

# 9 | Task 4 – Optimization Roadmap

## Optimization Measures

| Measure | Action and justification |
| --- | --- |
| Azure Hybrid Benefit | Verify qualifying Windows / SQL licences, renewal costs and rights; apply only to eligible services. |
| Reservations | Evaluate one- or three-year commitments after stabilization for predictable VM and eligible database capacity. |
| Right-sizing | Assess peak CPU, memory, IOPS and recovery; trial 2 vCPU / 8 GB finance VMs only if tests pass. |
| Autoscaling | Scale App Service to demand; set safe minimum and maximum capacity. |
| Serverless | Use Functions for intermittent reporting; validate execution requirements. |
| Non-production scheduling | Deallocate suitable VMs outside working hours; storage costs remain. |
| Storage / logs | Lifecycle tiers and justified log retention; avoid unnecessary ingestion. |
| Governance | Tags, budgets, Policy, Advisor and regular cost reviews; budgets alert rather than cap spending. |
| Azure Arc | Manage eligible retained servers where justified; account for associated charges. |
| Cleanup | Remove orphaned disks, IPs and temporary resources. |

## Optimized Financial Scenario

Assume a combined net 15% saving on £12,000 annual VM and SQL expenditure, not a published discount. Do not stack overlapping savings. Year-one saving is £1,800; optimized annual variable costs are £35,400.

| Year | Optimized Azure Cost |
| --- | --- |
| 1 | £62,400.00 |
| 2 | £50,940.00 |
| 3 | £54,834.00 |
| 4 | £59,117.40 |
| 5 | £63,829.14 |
| Total | £291,120.54 |

Five-year optimization saves £10,989.18 against unoptimized Azure. Optimized Azure costs £544.04 more than on-premises. Financial parity requires approximately 15.74% net reduction on eligible expenditure, all else equal.

Sensitivity: an extra month of parallel operation at the full on-premises operating-cost proxy adds about £3,917; a £10,000 migration overrun adds £10,000 directly. Remaining on-premises may be preferable for predictable high utilization, existing hardware headroom, specialist hardware or costly modernization.

# 10 | Task 5 – Strategic Business Case

## Security and Compliance

Defender for Cloud provides cloud security posture management and threat protection for appropriately licensed workloads. Entra ID, MFA, Conditional Access (where licensed), RBAC, managed identities, Key Vault, private endpoints, network segmentation, WAF and Azure Policy improve security governance. Azure does not automatically confer UK GDPR compliance; the customer remains responsible for data, access and secure configuration.

| Responsibility | On-premises | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| Physical infrastructure | Customer | Microsoft | Microsoft | Microsoft |
| Guest OS | Customer | Customer | Microsoft | Microsoft |
| Application code | Customer | Customer | Customer | Provider* |
| Data and access | Customer | Customer | Customer | Customer |

*SaaS customers remain responsible for configuration, identities, data governance and applicable integrations.

## Sustainability

Assume IT equipment draws an average 2 kW and runs 8,760 hours annually, with power usage effectiveness (PUE) of 1.8. IT energy = 17,520 kWh; total facility energy = 31,536 kWh. Under an illustrative 40% reduction in attributable energy, cloud equivalent energy is 18,921.6 kWh and potential reduction is 12,614.4 kWh/year. This is a scenario, not a measured Azure saving or carbon estimate. Actual emissions depend on regional electricity, allocation, hardware lifecycle and cloud usage. The £4,000 energy budget implies about £0.127/kWh for this simplified baseline.

## Operational and Strategic Benefits

Faster provisioning through infrastructure as code, demand-based scaling, managed platforms, improved security visibility, workload-specific resilience and reduced hardware procurement can support innovation. These benefits are not monetized as payroll savings unless the organization can actually realize them.

## Key Risks and Mitigations

| Risk | Impact / mitigation |
| --- | --- |
| Application or database incompatibility | High; assess compatibility, use fallback targets, test migration. |
| Data loss / downtime | High; backups, reconciliation, wave sequencing and rehearsed rollback. |
| Cost escalation / overlap | High; budgets, detailed pricing, right-sizing and decommissioning gates. |
| DNS / network / security failures | High; connectivity tests, Policy and security review. |
| Skills / lock-in / unused commitments | Medium; training, portable designs where justified, delay reservations. |

# 11 | Governance, Recommendation and References

## Post-Migration Operating Roadmap

| When | Owner / action |
| --- | --- |
| Before migration | Cloud engineering / FinOps: license review, tags, budgets, Policy. |
| Days 1–30 | Operations: stabilize, observe usage, clean temporary resources. |
| Days 31–60 | Engineering: right-size VMs, SQL and App Service; optimize logs. |
| Days 61–90 | Finance / FinOps: validate benefits and purchase justified commitments. |
| Monthly | FinOps / owners: anomalies, budgets, tagging and reservation utilization. |
| Quarterly | Architecture / security: resilience, restore tests and modernization. |

Targets: 100% mandatory tagging; monthly budget variance within 10%; reservation utilization above 90% where purchased; no critical findings beyond agreed SLA; quarterly restore testing; workload-specific availability objectives; 15% eligible cost optimization subject to validation.

## Final Recommendation

Proceed with phased migration subject to assessment and test gates. The growth-adjusted optimized Azure scenario is only £544.04 (0.19%) more expensive than on-premises over five years, while reducing initial investment by £24,000 (61.54%). Strategic benefits may justify the difference, but the estimated costs are not verified and the architecture must be fully costed. The assignment’s calculator-export requirement is replaced by a manual theoretical TCO calculation; assessor acceptance should be confirmed.

## Official Microsoft Documentation

1. Azure Migrate overview

2. Discovery appliance

3. Assessment methodology

4. Business case methodology

5. Azure Site Recovery

6. Cloud Adoption Framework

7. Azure landing zones

8. Database Migration Service

9. Cost optimization

10. Azure Hybrid Benefit

11. Azure reservations

12. Defender for Cloud

13. Azure Arc

14. Sustainability

15. Shared responsibility
