# CST8913-lab10

## 1. Company Overview



**CloudMed Solutions Inc.** is a healthcare technology company that provides cloud-based telemedicine and patient management platforms to hospitals and clinics across Canada, the United States, and Europe.
The company’s main product, **MedConnect**, allows:

- Secure telehealth sessions between doctors and patients
- Electronic medical record (EMR) management
- AI-based health analytics
- Business and Compliance Requirements


CloudMed handles large volumes of sensitive patient data, including personal health information, clinical reports and biling details. This makes the company a high-value target for **cyber threats, data breaches and compliance violations**.
With the **Zero Trust architecture principles**, protects user accounts, devices, applications, and data wherever they're located.


CloudMed’s operations are subject to multiple international data protection and healthcare regulations, including:

- **HIPAA (Health Insurance Portability and Accountability Act – United States)**: mandates protection of patient health information.
- **GDPR (General Data Protection Regulation – European Union)**: governs personal data privacy and sovereignty.
- **PIPEDA (Personal Information Protection and Electronic Documents Act – Canada)**: requires organizations to safeguard personal data and obtain consent for its use.

In addition to regulatory compliance, CloudMed’s cloud adoption strategy must address key operational drivers, such as:

- **Scalability** to support growing telemedicine demand across multiple regions.
- **Centralized governance** for resource consistency, policy enforcement, and cost management.
- **High availability and disaster recovery** to ensure uninterrupted access to healthcare services.
- **Enhanced security posture** through continuous monitoring, identity protection, and automated threat detection.

By designing a Zero Trust Azure Landing Zone, CloudMed Solutions ensures that its infrastructure remains secure, compliant, and resilient, while enabling innovation in digital healthcare delivery.

## 2. Governance and Identity

```

```

What each node represents & recommended policies / RBAC
Root

Scope: Tenant-wide guardrails.

Apply: Baseline Azure Policies (deny legacy auth, enforce MFA), global security center baseline, conditional access baseline.

RBAC: Enterprise global admins (very limited), Security & Compliance SA visibility.

CloudMed (tenant-level container)

Scope: Enterprise-wide controls and inheritance point.

Apply: Allowed regions (Canada Central, West Europe), global tagging standards, naming convention policy, Sentinel workspace link policy.

RBAC: Central Cloud Governance Team (Reader / Policy Contributor).

Platform

Subscriptions: Platform-Shared-Services, Platform-Security-Services

Purpose: Host shared infra (Azure Firewall, Bastion, Log Analytics, Key Vaults, Private DNS).

Policies: Enforce resource SKU restrictions, require private endpoints for PaaS resources, encryption and Key Vault usage.

RBAC: Platform Engineers (Owner on Platform subscriptions), Security Engineers (Contributor on security subscription).

Workloads → Production

Subscriptions: Prod-MedConnect-App, Prod-MedConnect-API, Prod-MedConnect-Data

Purpose: Run customer-facing workloads and data stores.

Policies: Backup and retention, encryption-at-rest, no public IPs, allowed VM sizes for production, SQL/Storage private endpoint enforcement.

RBAC: Prod Owners (Limited), DevOps CI/CD Service Principals (Contributor scoped to CI/CD pipelines), Finance (Cost Reader).

Workloads → NonProd (Dev/Test)

Subscriptions: Dev-MedConnect-App, Dev-MedConnect-API, Test-MedConnect-Data

Purpose: Development, testing, staging.

Policies: Relaxed but still safe: require tags, enforce allowed regions, limit costly SKUs, require logging.

RBAC: Dev Teams (Contributor in Dev subs), Testers (Reader/Contributor as needed).

Security & Compliance

Subscriptions: Sec-Logging-Monitoring, Sec-Identity-PIM

Purpose: Centralized log ingestion (Log Analytics, Sentinel), Defender for Cloud, PIM staging.

Policies: Retention, log forwarding enforcement, retention for audit, Defender onboarding policy.

RBAC: Security Team (Owner), Compliance Officers (Reader + Reporting).

Networking

Subscriptions: Net-Hub, Net-Transit

Purpose: Host hub VNETs, Azure Firewall, VPN/ExpressRoute, Transit architecture.

Policies: NSG baseline enforcement, route table management policy.

RBAC: Network Engineers (Owner on Net subs), Platform Engineers (Contributor).

Shared-Services (optional)

Subscriptions: Shared-Tools, Shared-Directory-Services

Purpose: CI/CD runner pools, Artifacts (ACR), DNS, AD Connect or hybrid identity components.

Policies: Enforce approvals for connector setup, IAM lifecycle rules.

RBAC: DevOps (Owner on Shared-Tools), Identity Admins (Contributor/Owner on directory services).


Governance Principles and How They’re Applied
🔐 a) Identity and Access (RBAC)

Azure Entra ID (formerly Azure AD) provides centralized identity for users, apps, and services.

Role-Based Access Control (RBAC) is applied at the management group level to enforce the principle of least privilege:

Global Admins – Owner role at the Root or CloudMed level.

Platform Team – Contributor role on Platform and Networking groups.

Developers – Contributor role only on NonProd workloads.

Finance/Operations – Reader role for cost and usage reporting.

Security Team – Reader/Contributor on Security & Compliance subscriptions.

Policies are applied hierarchically, so they inherit down to subscriptions:

Level	Policy Type	Example
Root	Global region restrictions	Only Canada Central and West Europe
CloudMed	Mandatory tags	CostCenter, Environment, DataClassification
Platform	Security baseline	No public IPs, encryption required
Workloads/Production	Compliance rules	HIPAA and GDPR auditing enabled
Security & Compliance	Monitoring	Log collection enforced

Azure Policy and Initiatives (sets of related policies) are used to automate compliance enforcement and remediation.
The governance model embeds Zero Trust principles:

Verify Explicitly → MFA, Conditional Access, Defender for Cloud posture assessment

Least Privilege Access → RBAC, PIM, JIT admin access

Assume Breach → Segmentation (via separate management groups & subscriptions), continuous monitoring, and logging

The Security & Compliance group ensures centralized:

Log collection (via Sec-Logging-Monitoring)

Threat protection (Defender for Cloud)

Identity governance (via Sec-Identity-PIM)

Network Governance

Managed under the Networking group with a hub-and-spoke topology.

Centralized Network Hub (Net-Hub) handles shared connectivity, VPN, and ExpressRoute gateways.

Optional Net-Transit subscription provides inter-region or hybrid connectivity if CloudMed expands to other continents.

Network security policies (Azure Firewall, NSGs, Private Links) are applied centrally.

⚙️ f) Operational and Cost Governance

Azure Cost Management + Budgets configured per subscription.

Tags (e.g., Environment, Department, Owner) required for all resources.

Azure Monitor and Log Analytics aggregate logs and metrics in the Security & Compliance group.

(ROOT) Azure Root Management Group [MG]
│
├── CloudMed-Org [MG]
│   │
│   ├── Platform [MG]
│   │   │
│   │   ├── Identity [MG]
│   │   │   └── Identity-Subscription [SUB]
│   │   │       ├── RG-Identity-Services [RG]
│   │   │       │   ├── Azure AD DS / Entra Connect [RES]
│   │   │       │   ├── Key Vault (root secrets) [RES]
│   │   │       │   └── Managed Identities [RES]
│   │   │
│   │   ├── Management [MG]
│   │   │   └── Management-Subscription [SUB]
│   │   │       ├── RG-Monitoring [RG]
│   │   │       │   ├── Log Analytics Workspace [RES]
│   │   │       │   ├── Azure Monitor / Alerts [RES]
│   │   │       │   └── Sentinel Workspace [RES]
│   │   │       ├── RG-Automation [RG]
│   │   │       │   └── Azure Automation Account [RES]
│   │   │       └── RG-Backup-Vaults [RG]
│   │   │           └── Recovery Services Vault [RES]
│   │   │
│   │   ├── Security-Compliance [MG]
│   │   │   └── Security-Compliance-Subscription [SUB]
│   │   │       ├── RG-Policy [RG]
│   │   │       │   ├── Azure Policy Assignments (HIPAA/GDPR/PIPEDA) [RES]
│   │   │       │   └── Blueprints / Landing Zone policies [RES]
│   │   │       ├── RG-SecurityMonitoring [RG]
│   │   │       │   └── Defender for Cloud (all plans) [RES]
│   │   │       └── RG-ComplianceReporting [RG]
│   │   │           └── Purview (data governance) [RES]
│   │   │
│   │   └── Networking [MG]
│   │       └── Networking-Subscription [SUB]
│   │           ├── RG-Hub-Network-Canada [RG]
│   │           │   ├── Hub VNet (Canada Central) [RES]
│   │           │   ├── Firewall Premium [RES]
│   │           │   └── VPN Gateway / ExpressRoute [RES]
│   │           ├── RG-Hub-Network-Europe [RG]
│   │           │   ├── Hub VNet (West Europe) [RES]
│   │           │   └── Firewall Premium [RES]
│   │           └── RG-DNS-Core [RG]
│   │               └── Private DNS Zones [RES]
│   │
│   ├── LandingZones [MG]
│   │   │
│   │   ├── Corp (Internal IT) [MG]
│   │   │   └── Corp-Subscription [SUB]
│   │   │       └── RG-Corp-Apps [RG]
│   │   │           ├── Internal Web Apps [RES]
│   │   │           └── Internal SQL DBs [RES]
│   │   │
│   │   ├── Prod [MG]
│   │   │   └── Prod-Subscription [SUB]
│   │   │       ├── RG-Prod-App-Canada [RG]
│   │   │       │   ├── App Service (App Tier) [RES]
│   │   │       │   ├── API Management (API Tier) [RES]
│   │   │       │   ├── Function Apps [RES]
│   │   │       │   └── Container Apps / AKS [RES]
│   │   │       ├── RG-Prod-Data-Canada [RG]
│   │   │       │   ├── Azure SQL with TDE [RES]
│   │   │       │   ├── Storage Accounts (encrypted) [RES]
│   │   │       │   └── Key Vault (per workload) [RES]
│   │   │       ├── RG-Prod-App-Europe [RG]
│   │   │       │   └── App Service / API / AKS (Europe) [RES]
│   │   │       └── RG-Prod-Data-Europe [RG]
│   │   │           └── SQL + Storage (Europe) [RES]
│   │   │
│   │   ├── PreProd [MG]
│   │   │   └── PreProd-Subscription [SUB]
│   │   │       ├── RG-PreProd-App [RG]
│   │   │       │   ├── App Service [RES]
│   │   │       │   └── API Management [RES]
│   │   │       └── RG-PreProd-Data [RG]
│   │   │           └── SQL + Storage [RES]
│   │   │
│   │   ├── Dev [MG]
│   │   │   └── Dev-Subscription [SUB]
│   │   │       ├── RG-Dev-App [RG]
│   │   │       │   ├── App Service [RES]
│   │   │       │   └── Dev Key Vault [RES]
│   │   │       └── RG-Dev-Data [RG]
│   │   │           └── SQL Dev / Storage Dev [RES]
│   │   │
│   │   └── Sandbox [MG]
│   │       └── Sandbox-Subscription [SUB]
│   │           └── RG-Sandbox-Users [RG]
│   │               └── Individual user environments [RES]
│   │
│   └── SharedServices [MG]
│       └── Shared-Services-Subscription [SUB]
│           ├── RG-Integration [RG]
│           │   ├── Service Bus [RES]
│           │   ├── Event Grid [RES]
│           │   └── API Shared Components [RES]
│           ├── RG-Analytics [RG]
│           │   ├── Data Lake [RES]
│           │   └── Synapse / Fabric [RES]
│           └── RG-ContainerRegistry [RG]
│               └── ACR (shared images) [RES]
Automation Accounts and CI/CD pipelines hosted in Shared-Tools to ensure consistent deployment and governance.