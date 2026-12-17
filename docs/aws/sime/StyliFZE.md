
<div style="display:flex; justify-content:space-between; align-items:center; width:100%; margin-bottom:40px;">
  <img src="/images/airowire-logo.png" width="260">
  <img src="/images/datadog.png" width="150">
</div>

# Trilegal – Datadog Onboarding & Monitoring Status Report

**(Azure Infrastructure, Cloud Security Posture Management & Cloud Cost Management)**

---

# Purpose of the Document

This document provides an overview of the Datadog onboarding and monitoring implementation for Trilegal.

It covers Azure integration, infrastructure monitoring, Cloud Security Posture Management (CSPM), Cloud Cost Management (CCM), monitors, alerting, and user access.

The implementation provides:

- Centralized Azure infrastructure monitoring
- Cloud Security Posture Management
- Security compliance visibility
- Azure cost monitoring and optimization
- Infrastructure availability and performance monitoring
- Centralized alert notifications

---

# 1. Licensing & Subscription

| Licence | Coverage | Current Usage |
|---|---|---|
| Infra DevSecOps Enterprise | Infrastructure monitoring and Cloud Security (CSPM, including SOC 2) | 18 / 27 hosts |
| Cloud Cost Management Pro | Azure cost visibility and optimization | Active |

**Datadog Organization:** Trilegal

**Datadog Site:**
```text
ap1.datadoghq.com
```

---

# 2. Azure Integration

## Integration Overview

| Component | Status |
|---|---|
| Azure Tenant | 1 Connected |
| Subscription | trilegal.com |
| Azure Metrics Collection | Enabled |
| Azure Resource Collection | Enabled |
| CSPM Integration | Enabled |
| Integration Errors | None Reported |
| Azure Services Sending Data | 72 |

## Azure Services Monitored

| Category | Services |
|---|---|
| Compute | Virtual Machines, Disks, Snapshots, Azure Virtual Desktop |
| Databases | Azure SQL, SQL Managed Instance, PostgreSQL, Redis |
| Storage | Blob, File, Queue, Table |
| Networking | VNets, Load Balancers, VPN Gateways, Private DNS, Public IPs |
| Messaging | Service Bus, Event Hubs, Event Grid, Logic Apps |
| AI & Analytics | Azure OpenAI, AI Foundry, AI Search, Synapse, Fabric |
| Security & Backup | Key Vault, Recovery Services (Backup) |

---

# 3. Infrastructure & Host Monitoring

## Host Overview

| Metric | Count |
|---|---:|
| Total Hosts | 18 |
| Hosts with Datadog Agent | 18 |
| Hosts in Licensing Usage | 18 / 27 |
| Named Windows Servers | 10 |
| ID-Named Hosts | 8 |

All 18 hosts are reporting through the Datadog Agent and Azure integration.

## Windows Server Inventory

| No. | Hostname |
|---:|---|
| 1 | EnterpriseCA01 |
| 2 | LegalTech-VM-01 |
| 3 | TRLDEV04-1 |
| 4 | TriWinIntappDev |
| 5 | TriWinIntappFnO |
| 6 | TriWinIntappPro |
| 7 | TrilegalBYOD |
| 8 | TrilegalNDES01 |
| 9 | TrilegalRootCA1 |
| 10 | TrilegalWBSRVR |

## Additional Hosts

8 hosts are reporting with ID-style names.

Example:

```text
0c3617da-...
```

These hosts currently show no OS or Agent version details and require further investigation.

## Datadog Agent Versions

| Host | Agent Version |
|---|---|
| TRLDEV04-1 | 7.84.3 |
| Other reported hosts | 7.86.1 |

**Observation:**

TRLDEV04-1 is running an older Datadog Agent version. An upgrade should be considered.

The 8 ID-named hosts should also be verified to identify their corresponding Azure resources.

---

# 4. Cloud Security Posture Management (CSPM)

## CSPM Overview

**Status: Enabled**

| Metric | Current Status |
|---|---:|
| Compliance Frameworks Evaluated | 63 |
| Azure Resource Types Scanned | 24 |
| Posture Score | 98.1% |
| SOC 2 Compliance Score | 73.5% |
| Rules with Failing Findings | 135 |
| High-Risk CSPM Issues | 7 |

## Compliance Framework Coverage

The following compliance frameworks are evaluated:

- SOC 2
- ISO 27001
- CIS Azure
- PCI DSS
- NIST
- GDPR
- DORA

## Azure Resource Coverage

24 Azure resource types are scanned, including:

- Microsoft Entra ID users and groups
- Storage Accounts
- SQL resources
- Key Vault
- Virtual Machines
- Azure networking resources

## Configured CSPM Use Cases

| Use Case ID | Monitor Description | Current State |
|---|---|---|
| CMP-01 | High-risk misconfiguration | Alert |
| CMP-05a | Encryption at rest | OK |
| CMP-05b | New resources without CMK | OK |
| BKP-06 | Soft delete / versioning | Alert |
| CSPM-HEALTH | CSPM scanning stopped | OK |

**Observation:**

CSPM is enabled and evaluating the configured compliance frameworks. The failing findings require review and remediation by the respective Azure and security teams.

---

# 5. Cloud Cost Management (CCM)

## CCM Overview

**Subscription:** Cloud Cost Management Pro

| Component | Status |
|---|---|
| Azure Actual Cost Export | Active |
| Azure Amortized Cost Export | Active |
| Cost Tracking by Service | Available |
| Cost Tracking by Resource Group | Available |

## December 2026 Cost Overview

| Metric | Value |
|---|---:|
| December Spend to Date | ₹32.1 Lakh |
| Approximate USD Equivalent | $34.6K |
| GenAI Share of Total Spend | Approximately 81% |

## Configured CCM Use Cases

| Use Case ID | Monitor Description | Current State |
|---|---|---|
| CCM-01 | Daily Spend Spike | Alert |
| CCM-02 | Budget Forecast | Warn |

**Observations:**

- Azure actual and amortized cost exports are active.
- Cloud expenditure is tracked by service and resource group.
- GenAI represents approximately 81% of the reported December spend.
- The current monthly budget of ₹70 lakh is a placeholder and requires confirmation from Sujan.

---

# 6. Monitoring & Alerting

## Monitor Overview

**Total Monitors: 73**

| Monitor Status | Count |
|---|---:|
| OK | 56 |
| Alert | 12 |
| Warn | 1 |
| No Data | 4 |
| **Total** | **73** |

## Use-Case Monitor Inventory

| Use Case | Monitor | State |
|---|---|---|
| CSPM | CMP-01 High-risk misconfiguration | Alert |
| CSPM | CMP-05a Encryption at rest | OK |
| CSPM | CMP-05b New resources without CMK | OK |
| CSPM | BKP-06 Soft delete / versioning | Alert |
| Backup | BKP-05 Azure Backup health | Alert |
| Health | CSPM-HEALTH Scanning stopped | OK |
| CCM | CCM-01 Daily spend spike | Alert |
| CCM | CCM-02 Budget forecast | Warn |

## Other Monitors Currently Alerting

- P1 VPN tunnel down
- PostgreSQL CPU high
- VM memory low
- Azure OpenAI rate limiting (429)
- Event Hubs consumer lag
- Subnet IP exhaustion
- Idle / oversized VM
- Memory space low (default monitor)

## Alert Notification Channels

Datadog notifications are configured for Microsoft Teams.

| Notification Recipient | Channel |
|---|---|
| Datadog_team_alert | Alerts |
| Infosec_Alerts | Data Dog |

---

# 7. User Access & Management

## Datadog User Overview

| User Status | Count |
|---|---:|
| Active Users | 14 |
| Pending Invitations | 3 |
| Disabled Users | 1 |
| **Total Users** | **18** |

**Observation:**

Three user invitations are pending acceptance. One user account is currently disabled.

---

# 8. Conclusion

The Trilegal Datadog environment has established centralized observability across Azure infrastructure, cloud security posture, compliance monitoring, and cloud cost management.

The implementation currently includes:

- 18 onboarded hosts
- 72 Azure services sending data
- 63 compliance frameworks evaluated
- 24 Azure resource types scanned
- Azure actual and amortized cost exports
- 73 configured monitors
- Microsoft Teams alert notifications

The environment provides a consolidated foundation for infrastructure monitoring, security governance, compliance visibility, and cloud cost optimization.

