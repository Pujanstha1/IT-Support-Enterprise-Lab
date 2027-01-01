[Back to home](../README.md)

# Windows Server 2022 Installation (DC01)

## Objective
Build a Windows Server 2022 VM ready to become a domain controller.

## Business scenario
Vista Solutions Pty Ltd (fictional) needs a server for central sign-in, DNS and DHCP.

## Environment and prerequisites
VMware Workstation Pro on Windows 11, Windows Server 2022 ISO, host with 16 GB RAM.

## Diagram
```mermaid
flowchart LR
    Host["Windows 11 host"] --- NAT["VMnet8 192.168.50.0/24, gateway 192.168.50.2"] --- DC01["DC01 192.168.50.10"]
```

## Part 1: Virtual Network Editor (done before creating VMs)

**Motive:** give the lab its own isolated network with internet access, and let DC01 be its only DHCP server.

| Setting | Why |
|---|---|
| VMnet8 (NAT) | VMs reach the internet through the host but stay off the home network |
| Untick "Use local DHCP service" | Two DHCP servers on one network cause conflicting leases |
| Subnet 192.168.50.0, mask 255.255.255.0 | Avoids overlapping the home network 192.168.1.0/24 |
| NAT gateway 192.168.50.2 | The route out of the lab network |

Steps:
1. Edit > Virtual Network Editor > Change Settings.
2. Select VMnet8 (NAT) and untick the local DHCP service.
3. Set the `Subnet IP` and `Subnet mask`, then Apply.
4. Open NAT Settings and confirm the gateway.
5. Run `ipconfig` on the host and check the VMnet8 adapter (192.168.50.1).

**Screenshot 1:** Virtual Network Editor with DHCP unticked <br>
<img src="screenshots/01-vnet-editor.png" alt="DHCP Settings" width="500">


**Screenshot 2:** NAT Settings showing gateway 192.168.50.2
<br>
<img src="screenshots/02-nat-settings.png" alt="NAT Settings" width="500">


## Part 2: Server build (GUI)

1. New VM (Typical), 
- "I will install the operating system later". 
2. Options > Advanced: UEFI with Secure Boot.
3. Attach the ISO and install Standard (Desktop Experience), Custom install. 
4. Install VMware Tools and restart.
5. Server Manager > Local Server > Time zone: Canberra, Melbourne, Sydney.
6. `ncpa.cpl` > Ethernet0 > IPv4: 192.168.50.10, mask 255.255.255.0, gateway and DNS 192.168.50.2 (DNS is temporary). 

<br>

 **Screenshot 5:** Network Connection Details
 <br>
<img src="screenshots/05-ip-details.png" alt="IP details" width="500">

7. **Server Manager > Local Server > Computer name > Change:** `DC01`, restart. 

<br> 

**Screenshot 6:** computer name
![Computer name](screenshots/06-computer-name.png)

## Progress checklist
- [ ] VMnet8: NAT, VMware DHCP disabled, subnet 192.168.50.0/24
- [ ] VM: 4 GB RAM, 2 processors, 60 GB disk, NAT adapter
- [ ] Firmware: UEFI with Secure Boot
- [ ] Install Windows Server
- [ ] Install VMware Tools
- [ ] Time zone: Canberra, Melbourne, Sydney
- [ ] IP 192.168.50.10/24, gateway .2, DNS .2 (temporary)
- [ ] Rename to DC01 and restart

## Testing and verification
| Test | My result |
|---|---|
| Server Manager computer name | DC01  |
| `ping 192.168.50.2` | Pass: 4 of 4 replies, 0% loss, under 1 ms |
| `nslookup google.com` | Addresses returned Pass: server 192.168.50.2 returned IPv4 and IPv6 addresses |

**Screenshot 7:** `ping` and `nslookup` results<br>
<img src="screenshots/07-tests.png" alt="Tests" width="500" >


## Troubleshooting
`nslookup` showed `Server: UnKnown`. This means the DNS server's own address could not be resolved to a name (reverse lookup). The query for google.com still succeeded.


## Real-world relevance
Technicians build and check server network settings before adding roles.
