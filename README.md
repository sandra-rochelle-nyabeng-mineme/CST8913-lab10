# CST8913-lab10 Report
 
Sandra Rochelle Nyabeng Mineme

## 1. Company Overview



**CloudMed Solutions Inc.** is a healthcare technology company that provides cloud-based telemedicine and patient management platforms to hospitals and clinics across Canada, the United States, and Europe.
The company’s main product, **MedConnect**, allows:

- Secure telehealth sessions between doctors and patients
- Electronic medical record (EMR) management
- AI-based health analytics
- Business and Compliance Requirements


CloudMed handles large volumes of sensitive patient data, including personal health information, clinical reports and biling details. This makes the company a high-value target for **cyber threats, data breaches and compliance violations**.
With the **Zero Trust architecture principles**,you can protect user accounts, devices, applications, and data wherever they are located.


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


![management group hierarchy](hierarchy-mg-group.png)

Our governance approach is directly tied to the management-group hierarchy. Controls are applied at the highest possible layer so they automatically flow down to all management groups, subscriptions, and resources.

### Role-Based Access Control (RBAC)

RBAC is assigned at the management group level, and propagated downward. Access is not defined at the resource level to keep governance centralized.

| **Role**                       | **Access Level**                                | **Purpose** |
|-------------------------------|--------------------------------------------------|-------------|
| **Platform Admins**           | Tenant Root Group + Platform MG                  | Manage global governance, policies, identity integration, and shared platform services. |
| **Shared Infrastructure Admins** | Platform MG                                   | Maintain networking, diagnostic settings, and foundational landing zone components. |
| **DevOps Team**               | Dev MG + Preprod MG                                 | Deploy, test, and manage non-production workloads. |
| **Application Owners**        | Corp MG + Prod MG                                | Manage their applications while remaining restricted from platform-level components. |
| **Security Team**             | Prod MG (Reader + Policy Insights)               | Audit production workloads and monitor compliance without modifying resources. |
| **Finance Team**              | Tenant Root Group (Reader + Cost Management)     | Track costs across all subscriptions without deployment or modification permissions. |


MG == Management Group

- Entra ID security groups (e.g., SG-Platform-Admins, SG-DevOps, SG-Finance) are created in Entra ID.
- These groups are assigned to roles at the management group level in Azure.
- Because management groups inherit downward, the assignments automatically apply to all underlying subscriptions and resource groups. 
- This avoids inconsistent permissions and ensures that no user receives direct access to individual resources.

### Azure Policies (Tagging, Regions, Resource Consistency)

Azure Policies are applied hierarchically, which means the rules set at a higher management group automatically flow down to all lower management groups, subscriptions, resource groups, and resources.
This ensures consistent governance without manual enforcement.

Below is a table showing how policies are distributed across the hierarchy :

| **Hierarchy Level**        | **Policy Focus**                                         | **Policy Statement**                                                                 |
|----------------------------|-----------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| **Root MG**                | Global governance baseline                                | • Enforce tagging on all resources (Environment, Owner) <br>• Restrict deployments to **Canada Central** and **West Europe** <br>• Block disallowed resource types <br> • Tags must be enforced on all cloud resources using Azure Policy. <br> • **Multifactor authentication (MFA)** must be enabled for all users |
| **CloudMed-Org MG**        | Organization-wide standards                              | • Apply naming conventions for subscriptions and resource groups <br>• Inherit tagging and region restrictions from Root MG |
| **Platform MG**            | Foundation for identity, monitoring, security & networking | • Diagnostic logs mandatory for all platform services <br>• Core resources cannot create public IPs or internet-facing workloads <br>• Encryption enforced on storage and SQL databases |
| **Identity MG**            | Identity & secrets governance                            | • Centralized authentication via **Azure Entra ID** <br>• Conditional Access: MFA for privileged roles, block legacy auth, allow access only from trusted devices <br>• Managed Identities enforced for service-to-service authentication <br>• Key Vault stores root secrets with rotation policies |
| **Management MG**          | Monitoring, automation & backup                           | • All resources forward activity logs to central **Log Analytics Workspace** <br>• Backup vault required for critical workloads <br>• Automation runbooks standardized |
| **Security-Compliance MG** | Compliance & security posture enforcement                | • **Defender for Cloud** enabled subscription-wide <br>• **Sentinel** workspace for centralized security monitoring <br>• Policy initiatives enforce HIPAA, GDPR, PIPEDA auditing <br>• Continuous compliance remediation for tagging, encryption, and diagnostics |
| **Networking MG**          | Network governance & segmentation                        | • Hub VNets act as central ingress/egress <br>• NSGs, Azure Firewall, and Private Endpoints enforced <br>• Private DNS Zones mandatory for all workloads <br>• Policy ensures no direct internet exposure for sensitive workloads |
| **LandingZones MG**        | Workload governance (Corp/Prod/PreProd/Dev)              | • Teams must use the specified GitHub organization for secure hosting of all software and infrastructure code. <br> • ensures **least privilege** with Subscription-level segregation  <br>• Enforce Environment-specific tagging (Prod/PreProd/Dev/Corp) <br> • Workload teams must set budgets alerts at the resource group level. <br> • Only approved SKUs for App Services, AKS, and SQL <br>• Policies enforce encryption, diagnostics, and network restrictions per environment <br> • Encryption in transit and at rest must be applied to all sensitive data.|
| **SharedServices MG**      | Shared compute & data services                            | • Central ACR for container images, Service Bus and Event Grid using private endpoints <br>• All resources must follow tagging, encryption, and network policies |

### Azure Entra ID and Conditional Access for identity security

 **Identity and Access Implementation**

All identities and authentication workflows are centralized within the **Identity Subscription**.

 **Azure Entra ID**
- Entra ID is configured as the **single directory** for all subscriptions in the tenant.
- All users, service principals, and managed identities are created and governed from this directory.

**Conditional Access (Tenant-Level)**
- **Multi-Factor Authentication (MFA)** enforced for all privileged roles.
- Access allowed **only from compliant or trusted devices**.
- **Legacy authentication is fully blocked**.
- Baseline policies enforce strong session controls and sign-in risk evaluation.

**Managed Identities**
Managed Identities are required and enforced for:
- Platform services (e.g., networking, monitoring, automation)
- Production applications
- Automation accounts and workload identities

This eliminates the need for service principals with stored secrets.

**Key Vault**
The Key Vault stores and governs:
- Root secrets and identity bootstrap credentials
- Key rotation policies (scheduled and event-driven)
- Access policies restricted to platform automation and security teams only


## 3. Network Architecture

 The hub contains all centralized network services, including firewalls, VPN/ExpressRoute gateways, and DNS. These components are deployed in the Networking Management Group, specifically within the Networking Subscription under the hub networks. They provide shared connectivity and security for all workloads in the spoke subscriptions.

 Each workload environment is deployed in its own subscription under LandingZones MG (Dev, PreProd, Prod, Corp). Each spoke contains dedicated subnets for App, API, and Data tiers.

Zero Trust Principles are enforced:

- **Assume Breach:** Spokes are isolated to prevent lateral movement.
- **Least Privilege:** Only explicitly allowed traffic flows between tiers, enforced by NSGs and firewall rules.
- **Verify Explicitly**: Workloads must authenticate via Entra ID, and data services use Private Endpoints.

**Hub Components**

- **Firewall Premium:** Controls inbound and outbound traffic to spokes.
- **Bastion Host:** Secure remote access to VMs in spokes without public IPs.
- **Private DNS Zones:** Centralized resolution for workloads and private endpoints (RG-DNS-Core).



**Isolation of Spoke Workloads**
- Each environment (Prod, PreProd, Dev, Corp) is deployed in its own subscription.
- App, API, and Data tiers are separated into distinct subnets.
- **Log Analytics Workspace:** Collects network, security, and diagnostic logs.
    - Communication between tiers is controlled and limited.
    - Spokes cannot communicate with each other directly.
    - Workloads in one environment cannot access workloads in another environment.

**East–West Traffic Control:**

- Subnet-level NSGs and firewall rules enforce least-privilege access between tiers.
- Traffic flows only along approved paths, e.g., App → API → DB.

**Private Endpoints:**

- All sensitive resources (SQL, Storage, Key Vault) are accessed through private endpoints.
- Eliminates public exposure and ensures secure internal communication.

**Subnet Separation:**

- Each tier resides in a separate subnet for isolation.
- Enables tier-specific NSG policies, monitoring, and logging.
- Limits the impact in case of a security compromise.


## 4. Zero Trust Controls

### 1. Verify Explicitly — Authentication & Identity Verification

- **Example 1 — MFA for all privileged roles**  
  Conditional Access policy requires MFA every time an admin accesses subscriptions under the Platform, Security, or Prod Management Groups.

- **Example 2 — Conditional Access blocking non-trusted devices**  
  Only compliant devices (registered and Intune-compliant) can sign into the Azure Portal for CloudMed workloads. Any unmanaged laptop is denied.

- **Example 3 — Managed Identities required for apps**  
  Policies in the Identity MG enforce that App Services and Automation Accounts must use Managed Identities instead of stored secrets.

### 2. Least Privilege Access — Minimum Necessary Permissions

- **Example 4 — DevOps cannot access Production**  
  DevOps has Contributor only in the Dev/PreProd/Dev MG. They have no role assignments in the Prod MG or Security MG.

- **Example 5 — Platform Admins restricted to governance layer**  
  Platform Admins have rights only on the Platform MG and Root MG. They cannot touch application resources in Corp/Prod/PreProd.

- **Example 6 — Just-In-Time access (PIM)**  
  Admins who need temporary elevated access (e.g., Network Admin needing Owner on Networking-Subscription) must activate it through PIM for a limited time.

### 3. Assume Breach — Limit Blast Radius & Monitoring

- **Example 7 — Hub firewall controls all traffic**  
  All east–west traffic must pass through the Firewall in the Hub VNet. App, API, and DB subnets in each spoke cannot communicate directly with each other.

- **Example 8 — Private Endpoints only**  
  Storage Accounts, SQL, ACR, and Key Vault all use Private Endpoints. None have public network access enabled.

- **Example 9 — Central logging for detection**  
  Every subscription (Identity, Management, Security, Networking, Prod, PreProd, Dev) sends Activity Logs and Diagnostic Logs to the central Log Analytics workspace in the Management MG.

- **Example 10 — Defender for Cloud enforced**  
  A policy at the Security-Compliance MG automatically enables Defender for Cloud for every new subscription.


# 5. Monitoring, Compliance, and Cost Management

### 1. Monitoring Resources

Monitoring for CloudMed is organized centrally within the **Management Management Group** in the **Management Subscription**.   
- **Log Analytics Workspace** collects activity and diagnostic logs from all subscriptions, including Identity, Platform, Networking, Prod, PreProd, and Dev.  
- **Azure Monitor & Alerts** provide proactive notifications for system performance, availability, and security incidents.  
- **Sentinel Workspace** under Security-Compliance MG consolidates logs for security monitoring and threat detection across all workloads.

This design ensures that all subscriptions and resource groups are continuously monitored, and alerts are generated in a centralized, actionable manner.

### 2. Enforcing Compliance

Compliance is managed primarily under **Security-Compliance MG/ Security-Compliance-Subscription**.  

- **Azure Policies and Initiatives** are applied hierarchically from the Root MG down to subscriptions:  
  - Global policies (Root MG) enforce allowed regions and mandatory tagging (Environment, Owner).  
  - Platform MG policies enforce security baselines, diagnostic logging, and encryption for storage and SQL.  
  - Workload-level policies (Prod, PreProd, Dev) enforce HIPAA/GDPR/PIPEDA compliance auditing, Defender for Cloud configuration, and Blueprints/Landing Zone consistency.  
- **Purview** provides centralized reporting and governance for data handling and regulatory compliance.
- **Compliance Dashboard** reports on policy compliance and risk posture

All compliance policies are enforced automatically via initiatives, and non-compliant resources can trigger remediation actions or alert administrators.

### 3. Cost Management

Cost control is implemented across subscriptions with these mechanisms:  

- **Mandatory tags** (Environment, Owner, CostCenter) applied via Azure Policy allow detailed cost allocation per subscription, resource group, and workload.  
- **Budgets and alerts** are configured per subscription to track spending and notify responsible teams when thresholds are exceeded.  
- **Reader role assignments for Finance Team** at the Root MG enable organization-wide cost visibility without granting deployment rights.  
- Shared services and central subscriptions, such as Networking and SharedServices MGs, enforce quotas and monitor consumption to prevent overspending.

By combining tagging, budgets, and monitoring, CloudMed ensures cost visibility and governance while maintaining compliance and operational control.




## 6. CloudMed Landing Zone – Conceptual Diagram

![management group hierarchy](lz2.drawio.png)


### Zero Trust Labels in the Landing Zone

#### Identity & Access (Entra ID / Azure AD)
- MFA enforced for all users and administrators  
- Conditional Access policies (device compliance, location, user risk)  
- Least privilege access using PIM  
- Identity Protection for risk-based sign-ins  
- Zero standing privileges enforced  

#### Management & Monitoring (Azure Monitor / Log Analytics)
- Centralized logging and continuous monitoring  
- Security alerts and anomaly detection  
- Audit trails for identity and resource actions  
- Azure Policy for compliance enforcement  
- SIEM integration with Microsoft Sentinel  

#### Security (Defender, Sentinel, Security Center)
- Threat detection across identities, networks, and workloads  
- Automated incident response (SOAR)  
- Vulnerability assessment and baseline hardening  
- Compliance and posture management  
- Protection against malware, ransomware, and lateral movement  

#### Networking (Hub & Spoke Architecture)
- Centralized traffic inspection via Azure Firewall Premium  
- Network segmentation between Hub and regional Spokes  
- Private Endpoints to remove public exposure  
- NSGs and Route Tables enforce least-privilege network paths  
- DDoS protection  
- Bastion for secure, agentless administrative access  

#### Shared Services
- Isolated access through Bastion, Firewall, or Private Endpoints  
- Centralized DNS, logging, and monitoring services  
- Strict RBAC separation of duties  
- No direct workload exposure  

#### Landing Zones (Dev / Preprod / Prod)
- Environment isolation (Dev, Preprod, Prod)  
- Managed Identities for workload identity access  
- Private VNets with no public IPs  
- App access controlled through Zero Trust network rules  
- Identical governance baselines across all regions  

#### Data & Compliance (Purview / Policy)
- Data discovery and classification  
- Enforced governance across storage and databases  
- Monitoring of sensitive data flows  
- Compliance scanning for regulatory requirements  

#### Identity Subscription
- Dedicated environment for identity governance  
- Separation between identity provider and workloads  
- Hardening of authentication components  

## 7. Summary and Recommendations

The landing zone architecture was designed using a modular and layered approach aligned with Microsoft’s Cloud Adoption Framework. The separation of management groups, platform services, shared services, and workload landing zones ensures clear governance boundaries and consistent policy enforcement across all environments. Identity is centralized through Entra ID, applying Zero Trust principles such as least privilege, MFA, Conditional Access, and identity segmentation. Networking follows a hub-and-spoke model that provides secure traffic routing, centralized inspection, and strong isolation between workloads, regions, and environments.

This design enhances security by enforcing Zero Trust across identity, network, data, and workloads, using tools such as Azure Firewall, Defender, Sentinel, Private Endpoints, and Managed Identities. It strengthens compliance through Azure Policy, monitoring, centralized logging, and data governance.

The CloudMed landing zone is designed to provide a secure, compliant, and scalable Azure environment. Key aspects include:

- **Hierarchical Governance**: Management groups and subscriptions enforce RBAC, Azure Policies, and Conditional Access across all workloads, ensuring consistent security and compliance.
- **Identity & Access Control**: Centralized identity management using Entra ID, MFA, and Managed Identities ensures only authorized users and applications can access resources.
- **Hub-and-Spoke Networking**: The Hub VNets centralize shared services such as Firewall, Bastion, DNS, and ExpressRoute gateways, while spokes isolate workloads to limit lateral movement.
- **Zero Trust Principles**: The design implements Verify Explicitly, Least Privilege, and Assume Breach across identity, network, workloads, and monitoring layers.
- **Monitoring & Compliance**: Centralized logging with Log Analytics and Sentinel enables continuous security monitoring, policy enforcement, and compliance reporting.
- **Shared Services**: Services such as ACR, Service Bus, and Data Lake are accessible only via private endpoints, reducing exposure and maintaining governance.

Overall, the landing zone balances operational flexibility with strong security and compliance controls while supporting future scalability across Canada, the United States, and Europe.

### Recommendations

1. **Automation of Governance and Deployments**  
   Implement Infrastructure as Code (IaC) pipelines with ARM templates to automatically enforce policies, RBAC, and resource configurations for all new subscriptions and landing zones.

2. **Cost Optimization and Reporting**  
   Introduce budget alerts, tagging enforcement, and reserved instance purchases for predictable workloads to control costs across multiple subscriptions and regions.  
