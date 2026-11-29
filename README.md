# Enterprise IT Service Management (ITSM) Lab | ServiceNow

![ServiceNow](https://img.shields.io/badge/ServiceNow-ITSM-008060)
![ITIL](https://img.shields.io/badge/Framework-ITIL-blue)
![CMDB](https://img.shields.io/badge/CMDB-Configuration_Management-orange)
![Environment](https://img.shields.io/badge/Environment-Enterprise_Lab-purple)

## Project Overview

This project demonstrates hands-on configuration and administration of an enterprise IT Service Management environment using ServiceNow.

The lab represents a simulated corporate organization with multiple departments, IT support teams, infrastructure services, database services and cybersecurity operations.

The project follows ITIL-aligned service management practices, covering incident management, problem investigation, change governance, service level management, knowledge documentation and configuration management.

## Project Objectives

- Configure an enterprise ServiceNow environment.
- Establish departmental IT support teams.
- Configure users, assignment groups and permissions.
- Manage incidents throughout their lifecycle.
- Implement incident prioritization and escalation.
- Monitor service level agreements.
- Perform root cause analysis.
- Manage change requests and approval workflows.
- Develop technical knowledge articles.
- Create and manage configuration items.
- Improve IT service delivery and operational reliability.

## Technologies and Frameworks

| Technology | Purpose |
|---|---|
| ServiceNow | Enterprise ITSM platform |
| ITIL | Service management practices |
| CMDB | Configuration management |
| Microsoft Entra ID | Simulated identity management scenarios |
| Microsoft 365 | Simulated application support |
| Windows Server 2022 | Infrastructure lab reference |
| Windows 11 | Endpoint lab reference |
| SQL Server | Database incident scenarios |
| TCP/IP | Network connectivity |
| DNS and DHCP | Network service scenarios |
| VLAN | Network configuration scenarios |
| VPN | Remote access scenarios |

## Enterprise Environment

The simulated organization includes multiple business departments supported by dedicated technical teams.

### IT Support Teams

| Assignment Group | Responsibility |
|---|---|
| Adamson Service Desk | User support and incident management |
| Adamson Infrastructure | Servers, networks and infrastructure services |
| Adamson Cybersecurity | Security incidents and threat investigation |
| Database Support | Database availability and troubleshooting |
| Change Management | Change governance and approval workflows |

### User and Access Management

- User account configuration
- Departmental organization
- Assignment group creation
- Group membership management
- Role-based access control
- ITIL role assignment
- Problem coordinator permissions

## Incident Management

Configured and processed simulated enterprise incidents using ServiceNow.

### Incident Scenarios

| Scenario | Technical Area |
|---|---|
| Enterprise-wide network outage | Network Infrastructure |
| SQL Server incident | Database Administration |
| Microsoft 365 authentication failure | Identity and Access Management |
| Suspicious phishing email | Cybersecurity |
| VPN connectivity failure | Remote Access |

### Incident Management Activities

- Incident creation and categorization
- Impact and urgency assessment
- Priority classification
- Assignment group selection
- Technician assignment
- Incident investigation
- Work notes and technical documentation
- Escalation and service restoration
- Resolution documentation
- Incident closure
- SLA monitoring

## Service Level Management

Used ServiceNow Task SLAs to monitor incident resolution targets and completion status.

### Activities

- Priority-based SLA tracking
- Resolution target monitoring
- Business elapsed time monitoring
- SLA performance review
- SLA completion verification

This demonstrates how service management teams monitor support performance and resolution commitments.

## Problem Management

**Problem record:** PRB0040003

**Problem statement:** Core network VLAN misconfiguration causing enterprise-wide outage.

**Related incident reference:** INC00100001

### Root Cause Analysis

The simulated investigation identified incorrect VLAN configuration as the cause of a network outage affecting multiple departments.

### Problem Management Activities

- Problem creation
- Impact and urgency classification
- Infrastructure team assignment
- Problem assessment
- Root cause analysis
- Workaround documentation
- Corrective action planning
- Preventive control recommendations
- Problem resolution

### Preventive Controls

- Regular network configuration backups
- Peer review of configuration changes
- Configuration validation
- Formal change approval
- Network availability monitoring
- Post-implementation testing
- Updated technical documentation

## Change Management

**Change request:** CHG0030001

**Change title:** Implement network VLAN configuration validation and preventive controls.

**Change type:** Normal

**Recorded closure status:** Successful

### Change Lifecycle

1. New
2. Assess
3. Authorize
4. Scheduled
5. Implement
6. Review
7. Closed

### Change Management Activities

- Change request creation
- Business justification
- Risk and impact assessment
- Implementation planning
- Backout planning
- Testing procedures
- Maintenance window scheduling
- CAB approval workflow
- Implementation documentation
- Post-implementation review
- Successful change closure

### Change Advisory Board (CAB)

Configured and processed the approval workflow involving infrastructure and CAB approvers.

The approval records demonstrate change governance and authorization within the ServiceNow lab environment.

## Knowledge Management

**Knowledge article:** KB0010001

**Article title:** How to troubleshoot and prevent VLAN configuration issues.

The article was created to support technical troubleshooting, knowledge sharing and service improvement.

### Article Content

- Common network connectivity symptoms
- Network troubleshooting procedures
- IP address and gateway validation
- VLAN configuration verification
- DNS and DHCP troubleshooting
- Preventive maintenance measures
- Related incident, problem and change references

## Configuration Management Database (CMDB)

Created configuration items representing enterprise infrastructure and endpoints.

### Configuration Management Activities

- CI classification
- CI identification
- Windows Server configuration item creation
- Workstation configuration item creation
- Operational status management
- Management group assignment
- Infrastructure and endpoint documentation

Additional CI relationships and formal associations between configuration items and ITSM records are planned for future development.

## Enterprise ITSM Workflow

```mermaid
flowchart TD
    A[Incident Reported] --> B[Incident Classification]
    B --> C[Assignment and Investigation]
    C --> D[Service Restoration]
    D --> E[Problem Management]
    E --> F[Root Cause Analysis]
    F --> G[Change Request]
    G --> H[Risk Assessment]
    H --> I[CAB Approval]
    I --> J[Scheduled Implementation]
    J --> K[Review and Closure]
    K --> L[Knowledge Documentation]
    B -.-> M[SLA Monitoring]
    C -.-> M
    D -.-> M
```

## Record Traceability

| Record Type | Reference |
|---|---|
| Incident | INC00100001 |
| Problem | PRB0040003 |
| Change Request | CHG0030001 |
| Knowledge Article | KB0010001 |

These records demonstrate a simulated enterprise service management scenario from incident investigation through problem resolution, preventive change management and knowledge documentation.

Record references were documented for traceability. Formal system relationships remain an area for future improvement.

## Project Evidence

The following screenshots document hands-on ServiceNow configuration and simulated enterprise ITSM workflows.

### 01. Enterprise Environment Configuration

- [Enterprise Departments](screenshots/02-enterprise-departments.png)
- [IT Assignment Groups](screenshots/03-it-assignment-groups.png)
- [Service Desk Members](screenshots/04a-service-desk-members.png)
- [Infrastructure Members](screenshots/04b-infrastructure-members.png)
- [Cybersecurity Members](screenshots/04c-cybersecurity-members.png)
- [Database Support Members](screenshots/04d-database-support-members.png)
- [Change Management Members](screenshots/04e-change-management-members.png)

### 02. Roles and Permissions

- [Service Desk Role](screenshots/05a-service-desk-role.png)
- [Infrastructure Role](screenshots/05b-infrastructure-role.png)
- [Cybersecurity Role](screenshots/05c-cybersecurity-role.png)
- [Database Support Role](screenshots/05d-database-support-role.png)
- [Change Management Role](screenshots/05e-change-management-role.png)

### 03. Incident Management

- [Critical Network Outage](screenshots/07a-p1-network-outage-creation.png)
- [Incident Investigation](screenshots/07b-p1-incident-investigation.png)
- [Incident Resolution](screenshots/07d-p1-incident-resolution.png)
- [SQL Server Incident Creation](screenshots/08a-p2-sql-server-incident-creation.png)

### 04. Service Level Management

- [SLA Performance](screenshots/07e-p1-sla-performance.png)
- [SLA Completion](screenshots/07g-p1-sla-completed.png)

### 05. Complete Screenshot Evidence

Additional screenshots cover:

- Microsoft 365 incident management
- Cybersecurity incident management
- VPN incident management
- Problem management
- Root cause analysis
- Change management
- CAB approvals
- Knowledge management
- CMDB configuration

[View All ServiceNow Lab Screenshots](https://github.com/AdamsonITLabs/enterprise-itsm-servicenow-lab/tree/main/screenshots)

## Skills Demonstrated

### IT Service Management

- ServiceNow Administration
- Incident Management
- Problem Management
- Change Management
- Knowledge Management
- Configuration Management
- Service Level Management
- ITIL Practices

### Infrastructure and Technical Support

- Network Troubleshooting
- Infrastructure Operations
- Identity and Access Management
- Endpoint Management
- Microsoft 365 Support Scenarios
- Cybersecurity Incident Handling Scenarios

### Governance and Service Improvement

- Root Cause Analysis
- Risk and Impact Assessment
- Change Advisory Board Workflows
- Role-Based Access Control
- Technical Documentation
- Process Improvement
- Preventive Control Planning

## Project Outcomes

- Configured an enterprise ServiceNow lab environment.
- Established departmental IT support teams.
- Managed simulated incidents across multiple technical areas.
- Monitored SLA resolution targets.
- Documented problem investigations and root causes.
- Completed a normal change management workflow.
- Processed infrastructure and CAB approvals.
- Created technical knowledge documentation.
- Created infrastructure and endpoint configuration items.
- Documented practical evidence for professional development.

## Future Enhancements

- Complete CMDB relationships.
- Establish formal relationships between ITSM records.
- Expand service catalog management.
- Configure additional SLA definitions.
- Develop ITSM reporting and dashboards.
- Explore workflow automation and integrations.

## Lab Disclaimer

This project was developed in a ServiceNow lab environment for professional development and practical learning.

ServiceNow configuration, user administration, record management, approval workflows and documentation were performed hands-on.

Technical outages, security incidents, infrastructure changes and their resolutions were simulated. This project does not represent changes performed in a live production environment.

## Author

**Ahmed Adamson**

IT Infrastructure | IT Service Management | System Administration | Cybersecurity

- [GitHub Profile](https://github.com/AdamsonITLabs)
- [Professional Portfolio](https://adamsonitlabs.github.io/)
- [LinkedIn Profile](https://www.linkedin.com/in/ahmed-adamson-13b497314/)
- [Enterprise Identity and Infrastructure Lab](https://github.com/AdamsonITLabs/enterprise-identity-lab)
