# IT Support Enterprise Lab

A hands-on lab simulating the IT environment of **Vista Solutions Pty Ltd**, a fictional Australian small business. I am building it to develop Level 1 / Level 2 IT support and junior systems administration skills.

> **Status:** In progress. Sections are marked complete only after the work has been performed and verified.

## Planned environment

| Component | Role |
|---|---|
| VMware Workstation Pro on Windows 11 | Hypervisor |
| DC01 (Windows Server 2022) | AD DS, DNS, DHCP, file services |
| CLIENT01 (Windows 11 Pro) | Domain-joined workstation |
| Microsoft 365 E5 trial | Entra ID, Exchange Online, Teams, SharePoint, Intune |

```mermaid
flowchart TD
    Internet --- Router[Home router]
    Router --- Host[Windows 11 host]
    Host --- NAT["VMware NAT (VMnet8) 192.168.50.0/24, gateway .2"]
    NAT --- DC01["DC01 192.168.50.10"]
    NAT --- CLIENT01["CLIENT01 (DHCP)"]
```

## Progress

| Section | Skills | Status |
|---|---|---|
| 01 Networking | IP addressing, DNS, DHCP, ports, troubleshooting | In progress |
| 02 Windows Server | Installation, domain controller, DNS, DHCP | In progress |
| 03 Active Directory | Users, groups, OUs, Group Policy, replication | Planned |
| 04 File Services | Shares, NTFS permissions, access troubleshooting | Planned |
| 05 Desktop Support | Windows, printers, Outlook, Teams, remote support | Planned |
| 06 Security | Least privilege, firewall, MFA, incident response | Planned |
| 07 Microsoft 365 | Onboarding, Exchange, Teams, OneDrive, Entra ID | Planned |
| 08 Hybrid and Cloud | Hybrid identity, Entra Connect, migration concepts | Planned |
| 09 PowerShell | Support commands and user administration scripts | Planned |
| 10 Service Desk Scenarios | Simulated tickets with diagnosis and closure notes | Planned |

## How each lab is documented

Objective, business scenario, environment, prerequisites, diagram, implementation, commands, screenshots, testing, troubleshooting, lessons learned and real-world relevance.

## Note

This is a personal training lab. All company, user and ticket data is fictional. Screenshots are checked to remove passwords, tenant details and other sensitive information.
