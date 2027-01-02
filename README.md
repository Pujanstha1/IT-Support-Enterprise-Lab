# IT Support Enterprise Lab

A hands-on lab simulating the IT environment of **Vista Solutions Pty Ltd**, a fictional Australian small business. I am building it to develop Level 1 / Level 2 IT support and junior systems administration skills.

## Labs
> **Status:** In progress. Sections are marked complete only after the work has been performed and verified.

| Lab | Topic | Status |
|---|---|---|
| 0 | [Networking fundamentals](Lab-00-Networking-Fundamentals/1.IP-Addressing.md) | Complete |
| 1 | [VMware network, server and client setup](Lab-01-VMware-and-Server-Setup/README.md) | Complete |
| 2 | [Domain controller, DNS and DHCP](Lab-02-Domain-Controller-DNS-DHCP/README.md) | Complete |
| 3 | [OUs, users and groups](Lab-03-Users-and-Groups/README.md) | Complete |
| 4 | [File share and NTFS permissions](Lab-04-File-Share-Permissions/README.md) | Complete |
| 5 | [Group Policy](Lab-05-Group-Policy/README.md) | Complete |
| 6 | [Workplace Group Policies](Lab-06-Group-Policy-Settings/README.md) | Complete |
| 7 | [Account lockout investigation](Lab-07-Account-Lockout/README.md) | Complete |
| 8 | [User offboarding](Lab-08-User-Offboarding/README.md)| Complete |
| 9 | [Hybrid Identity with Entra Cloud Sync](Lab-09-Entra-Cloud-Sync/README.md)| Complete |
| 10 | [Hybrid Password Reset](Lab-10-Password-Reset/README.md)| Complete |

## Service desk tickets

- [Ticket-001: client not receiving an IP address](Service-Desk-Tickets/Ticket-001.md)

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




## How each lab is documented

Objective, business scenario, environment, prerequisites, diagram, implementation, commands, screenshots, testing, troubleshooting, lessons learned and real-world relevance.

## Environment

VMware Workstation Pro, Windows Server 2022 (DC01), Windows 11 (CLIENT01), domain `ad.vista.internal`, subnet `192.168.50.0/24`.

All company and user data is fictional.



| Section | Skills | 
|---|---|
| 01 Networking | IP addressing, DNS, DHCP, ports, troubleshooting | In 
| 02 Windows Server | Installation, domain controller, DNS, DHCP | In 
| 03 Active Directory | Users, groups, OUs, Group Policy, replication | 
| 04 File Services | Shares, NTFS permissions, access troubleshooting | 
| 05 Desktop Support | Windows, printers, Outlook, Teams, remote support | 
| 06 Security | Least privilege, firewall, MFA, incident response | 
| 07 Microsoft 365 | Onboarding, Exchange, Teams, OneDrive, Entra ID | 
| 08 Hybrid and Cloud | Hybrid identity, Entra Connect, migration concepts | 
| 09 PowerShell | Support commands and user administration scripts | 
| 10 Service Desk Scenarios | Simulated tickets with diagnosis and closure notes |


