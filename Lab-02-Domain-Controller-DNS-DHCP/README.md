[Back to home](../README.md)

# Windows Server: Domain Controller, DNS, DHCP and Domain Join

This walkthrough builds a small Active Directory network for **Vista Solutions Pty Ltd**, a fictional Australian business.

## Contents
1. [Environment](#1-environment)
2. [Virtual network](#2-virtual-network)
3. [Build DC01](#3-build-dc01)
4. [Configure DC01](#4-configure-dc01)
5. [Install AD DS and promote](#5-install-ad-ds-and-promote)
6. [Configure DNS](#6-configure-dns)
7. [Configure DHCP](#7-configure-dhcp)
8. [Build CLIENT01](#8-build-client01)
9. [Join the domain](#9-join-the-domain)
10. [Verification](#10-verification)
11. [Troubleshooting case: client gets no IP address](#11-troubleshooting-case-client-gets-no-ip-address)
12. [Lessons learned](#12-lessons-learned)

## 1. Environment

| Item | Value |
|---|---|
| Hypervisor | VMware Workstation Pro on Windows 11 |
| Host | Intel i7-8550U, 16 GB RAM |
| Server | DC01, Windows Server 2022, 192.168.50.10 |
| Client | CLIENT01, Windows 11, DHCP |
| Network | 192.168.50.0/24, NAT gateway 192.168.50.2 |
| Domain | ad.vista.internal (NetBIOS: VISTA) |

**Prerequisites:** VMware Workstation Pro, Windows Server 2022 ISO and Windows 11 ISO.

```mermaid
flowchart LR
    CLIENT01["CLIENT01 (DHCP)"] --> DC01["DC01 192.168.50.10<br/>AD DS, DNS, DHCP"]
    CLIENT01 --> GW["NAT gateway 192.168.50.2"]
    DC01 --> GW
    GW --> Internet
```

## 2. Virtual network
**Why:** the lab needs internet access while staying separate from the home network, with DC01 as the only DHCP server.

1. Open **Edit > Virtual Network Editor > Change Settings**.
2. Select **VMnet8 (NAT)**.
3. Untick **Use local DHCP service to distribute IP address to VMs**.
4. Set subnet `192.168.50.0`, mask `255.255.255.0`, and apply.
5. In **NAT Settings**, confirm gateway `192.168.50.2`.

## 3. Build DC01
1. Create a VM and choose **I will install the operating system later**.
2. Set 4 GB RAM, 2 processors, 60 GB disk and a **NAT** adapter.
3. Set firmware to **UEFI** with **Secure Boot**.
4. Attach the ISO and install **Standard (Desktop Experience)**.
5. Install VMware Tools and restart.

## 4. Configure DC01
**Why:** clients must always find the server at the same address.

1. In **Server Manager > Local Server**, set the time zone to **Canberra, Melbourne, Sydney**.
2. Run `ncpa.cpl`, open **Ethernet0 > IPv4 Properties** and enter:

| Field | Value |
|---|---|
| IP address | 192.168.50.10 |
| Subnet mask | 255.255.255.0 |
| Gateway | 192.168.50.2 |
| DNS (before promotion) | 192.168.50.2 |

3. Rename the computer to `DC01` and restart.
4. Test with `ping 192.168.50.2` and `nslookup google.com`.

## 5. Install AD DS and promote
**Why:** Active Directory stores accounts and handles sign-in centrally.

1. **Server Manager > Manage > Add Roles and Features**.
2. Choose role-based installation, select DC01, and tick **Active Directory Domain Services**.

   <img src="screenshots/01-add-ad-ds-role.png" alt="Adding the AD DS role" width="900">

3. Install, then take a snapshot with the VM shut down.
4. Click the flag and select **Promote this server to a domain controller**.
5. Choose **Add a new forest**: `ad.vista.internal`.

   <img src="screenshots/02-new-forest.png" alt="Promoting DC01 and adding a new forest" width="900">

6. Keep **DNS Server** and **Global Catalog** ticked, and set a DSRM password.

   <img src="screenshots/03-dc-options.png" alt="Domain Controller Options" width="600">

7. Accept the expected DNS delegation warning.
8. Set NetBIOS name `VISTA`, keep default paths, and install.

   <img src="screenshots/04-netbios-name.png" alt="NetBIOS domain name" width="600">

   <img src="screenshots/05-ad-ds-paths.png" alt="AD DS database, log and SYSVOL paths" width="600">

   <img src="screenshots/06-prerequisites-check.png" alt="Prerequisites check" width="600">

9. After the restart, sign in as `VISTA\Administrator`.

   <img src="screenshots/07-domain-sign-in.png" alt="Signing in as VISTA\Administrator" width="900">

   Login > Server Manager > Tools > Active Directory Users and Computers <br>
   We can see that our Domain **DC01** and the Domain Name `ad.vista.internal` in the Active Directory.

   <img src="screenshots/08-aduc.png" alt="Active Directory Users and Computers" width="700">

## 6. Configure DNS
**Why:** domain members use DNS to locate domain controllers.

A first `nslookup ad.vista.internal` on DC01 returned 192.168.50.10, but showed the DNS server as `UnKnown` at `::1` (the IPv6 loopback address).

<img src="screenshots/09-nslookup-dc01.png" alt="nslookup on DC01" width="700">
<br>
1. Set the IPv6 DNS setting to automatic.

   <img src="screenshots/10-ipv6-automatic.png" alt="IPv6 DNS set to automatic" width="450">
<br>
2. In **DNS Manager**, create an IPv4 primary reverse lookup zone for `192.168.50`.

   <img src="screenshots/11-reverse-zone-id.png" alt="Reverse lookup zone network ID" width="600">

   <img src="screenshots/12-reverse-zone-complete.png" alt="Reverse lookup zone summary" width="450">
<br>
3. Open the `dc01` A record and tick **Update associated pointer (PTR) record**.
4. Under **DC01 > Properties > Forwarders**, add `192.168.50.2`.

   The `<Unable to resolve>` text means no name was found for the forwarder's IP address.

   <img src="screenshots/13-dns-forwarder.png" alt="DNS forwarder" width="400">

## 7. Configure DHCP
**Why:** clients receive their IP settings automatically.

<br>
1. Add the **DHCP Server** role.

   <img src="screenshots/14-add-dhcp-role.png" alt="Adding the DHCP Server role" width="900">
<br>
2. Select **Complete DHCP configuration** to authorise the server in AD.
3. In **DHCP > IPv4**, create a new scope:

   <img src="screenshots/15-new-scope.png" alt="Starting the New Scope wizard" width="900">

| Setting | Value |
|---|---|
| Name | VISTA-LAN |
| Range | 192.168.50.100 to 192.168.50.199 |
| Mask | 255.255.255.0 |
| Exclusions | None |
| Lease | 8 days |
| Router | 192.168.50.2 |
| DNS server | 192.168.50.10 |
| DNS domain | ad.vista.internal |

<img src="screenshots/16-scope-range.png" alt="DHCP scope address range" width="450">
<br>
4. Activate the scope.

**Important:** the exclusion page is for addresses DHCP must *not* hand out. Do not enter the scope range there.

## 8. Build CLIENT01
1. Create a Windows 11 VM with 4 GB RAM, a NAT adapter, UEFI, Secure Boot and a virtual TPM.
2. Install Windows 11 **Pro** or Enterprise. Home cannot join a domain.
3. Install VMware Tools.
4. If setup stops at the network screen, press **Shift + F10** and run `ipconfig /all` to diagnose. To create a local account, run `start ms-cxh:localonly` (not available on every build).

## 9. Join the domain
1. Run `nslookup ad.vista.internal`. It should return 192.168.50.10.
2. Run `sysdm.cpl`, select **Change**, rename to `CLIENT01` and restart.
3. Reopen it, select **Domain** and enter `ad.vista.internal`.

   <img src="screenshots/17-join-domain.png" alt="Joining CLIENT01 to the domain" width="700">

4. Supply domain administrator credentials and restart.

   <img src="screenshots/18-domain-welcome.png" alt="Welcome to the domain" width="350">

## 10. Verification

| Test | Result |
|---|---|
| `nslookup ad.vista.internal` | 192.168.50.10 |
| `Get-Service DHCPServer` | Running |
| `Get-DhcpServerInDC` | dc01.ad.vista.internal authorised |
| `Get-DhcpServerv4Scope` | VISTA-LAN active |
| `Get-DhcpServerv4Binding` | Ethernet0 bound |
| `whoami` on CLIENT01 | vista\administrator |
| `nltest /dsgetdc:ad.vista.internal` | Found DC01 |

## 11. Troubleshooting case: client gets no IP address

**Symptom:** CLIENT01 showed `169.254.54.236`, and `ipconfig /renew` timed out.

1. Installed VMware Tools. The fault remained.
2. Set a temporary static address, `192.168.50.50`.
3. Pinged `.10` and `.2`. Both replied, so the network path worked.
4. Checked the DHCP service, authorisation, scope and binding.
5. Checked the **Address Pool** and found an exclusion from .100 to .199.

**Root cause:** the exclusion covered the whole range, so there was no address to offer.

**Fix:** deleted the exclusion and returned CLIENT01 to automatic IP and DNS. Network settings then appeared normally.

## 12. Lessons learned
- DHCP follows **DORA**: Discover, Offer, Request, Acknowledge.
- A 169.254 address means a DHCP client received no lease.
- A running, active scope can still have no usable addresses.
- A temporary static IP helps separate network faults from DHCP faults.
