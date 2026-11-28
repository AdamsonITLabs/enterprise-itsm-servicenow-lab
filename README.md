# Enterprise IT Service Management (ITSM) Lab | ServiceNow

## Project Overview

This project demonstrates the configuration and administration of an enterprise IT Service Management environment using ServiceNow.

The lab simulates a corporate organization with multiple departments, IT support teams, infrastructure services and cybersecurity operations.

The project follows ITIL-aligned service management practices, covering incident resolution, root cause analysis, change governance, knowledge documentation and configuration management.

## Project Objectives

- Configure an enterprise ServiceNow environment.
- Manage incidents throughout their lifecycle.
- Implement incident prioritization and SLA tracking.
- Perform problem investigation and root cause analysis.
- Manage change requests and approval workflows.
- Create technical knowledge articles.
- Manage configuration items within the CMDB.
- Improve IT service delivery and operational reliability.

## Technologies and Frameworks

| Technology | Purpose |
|---|---|
| ServiceNow | IT Service Management platform |
| ITIL | Service management practices |
| CMDB | Configuration management |
| Microsoft Entra ID | Simulated identity management scenarios |
| Microsoft 365 | Simulated application support scenarios |
| Windows Server 2022 | Infrastructure lab reference |
| Windows 11 | Endpoint lab reference |
| TCP/IP, DNS, DHCP and VLAN | Network troubleshooting scenarios |

## Enterprise Support Structure

The environment includes dedicated IT support teams:

- Adamson Service Desk
- Adamson Infrastructure
- Adamson Cybersecurity

User accounts, assignment groups and roles were configured to support ticket ownership, escalation and approval workflows.

## Incident Management

Configured and processed simulated enterprise incidents involving:

- Enterprise network outages
- Microsoft 365 authentication failures
- Phishing and cybersecurity incidents
- VPN connectivity failures

Incident management activities included categorization, prioritization, assignment, investigation, resolution documentation and closure.

## Problem Management

**Problem record:** PRB0040003

**Problem statement:** Core network VLAN misconfiguration causing enterprise-wide outage.

Activities included:

- Problem assessment
- Root cause analysis
- Workaround documentation
- Corrective action planning
- Preventive control recommendations
- Problem resolution

## Change Management

**Change request:** CHG0030001

**Change title:** Implement network VLAN configuration validation and preventive controls.

The normal change request progressed through:

1. New
2. Assess
3. Authorize
4. Scheduled
5. Implement
6. Review
7. Closed

The change included risk assessment, implementation planning, backout planning, testing procedures and CAB approval.

**Recorded closure status:** Successful.

## Knowledge Management

**Knowledge article:** KB0010001

**Title:** How to troubleshoot and prevent VLAN configuration issues.

The article documents:

- Common network connectivity symptoms
- Troubleshooting procedures
- Preventive maintenance measures
- Configuration validation
- Related incident, problem and change references

## Configuration Management (CMDB)

Created configuration items representing enterprise infrastructure and endpoints.

Configuration management activities included:

- CI classification
- CI identification
- Operational status
- Management group assignment
- Infrastructure and endpoint documentation

Additional CI relationships and formal record associations are planned for future development.

## Service Level Management

Used ServiceNow Task SLAs to monitor incident resolution targets and completion status.

Activities included:

- Priority-based resolution targets
- SLA tracking
- Business elapsed time monitoring
- Resolution completion review

## Enterprise ITSM Workflow

```mermaid
flowchart TD
    A[Incident Reported] --> B[Incident Investigation]
    B --> C[Service Restoration]
    C --> D[Problem Management]
    D --> E[Root Cause Analysis]
    E --> F[Change Request]
    F --> G[Risk Assessment and CAB Approval]
    G --> H[Implementation]
    H --> I[Review and Closure]
    I --> J[Knowledge Documentation]
```

## Skills Demonstrated

- ServiceNow Administration
- IT Service Management
- Incident Management
- Problem Management
- Change Management
- Knowledge Management
- Configuration Management
- SLA Management
- Root Cause Analysis
- Role-Based Access Control
- Technical Documentation
- Risk Assessment
- IT Governance
- Service Improvement

## Project Evidence

Screenshots and detailed workflow documentation will be organized within this repository.

## Lab Disclaimer

This project was developed in a ServiceNow lab environment for professional development and practical learning.

ServiceNow configuration, record management and workflow activities were performed hands-on. Technical outages, security incidents, infrastructure changes and their resolutions were simulated.

## Author

**Ahmed Adamson**

IT Infrastructure | IT Service Management | System Administration | Cybersecurity

- [GitHub](https://github.com/AdamsonITLabs)
- [Professional Portfolio](https://adamsonitlabs.github.io/)
- [LinkedIn](https://www.linkedin.com/in/ahmed-adamson-13b497314/)
