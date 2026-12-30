# Ticket-001: CLIENT01 Not Receiving an IP Address

**Type:** Lab incident  
**System:** Windows 11 client / Windows Server DHCP  
**Status:** Resolved  
**Affected device:** CLIENT01  
**DHCP server:** DC01 (`192.168.50.10`)  
**Domain:** `ad.vista.internal`

## 1. Incident

During Windows 11 setup, CLIENT01 became stuck on the **“Let's connect you to a network”** page. The only available option was **Install driver**.

CLIENT01 had no working network connection and was not receiving an IP address from DHCP.

<img src="screenshots/no_int.png" alt="No Internet" width="700">

## 2. Initial diagnosis

Opened Command Prompt from Windows Setup using **Shift + Fn + F10**

<img src="screenshots/cmd_prmpt.png" alt="Opened Command Prompt" width="700">

 and ran:

```cmd
ipconfig /all
```

The IPv4 address was:

```text
169.254.54.236
```

This is an APIPA address, which Windows assigns automatically when it cannot obtain an IPv4 address from a DHCP server.

Installed VMware Tools using `D:\setup.exe` and restarted CLIENT01, but the issue remained. Running:

```cmd
ipconfig /renew
```

returned an error indicating that Ethernet0 could not contact the DHCP server and the request had timed out.

A temporary local account was created to complete Windows setup:

```cmd
start ms-cxh:localonly
```

This allowed setup to continue, but did not resolve the network problem.

## 3. Investigation

### 3.1 VMware and DHCP checks

Checked the following:

| Check | Result |
|---|---|
| DC01 running | Confirmed |
| CLIENT01 network adapter | NAT |
| CLIENT01 adapter connected | Confirmed |
| DHCP Server service | Running |
| DHCP server authorisation | Authorised |
| `VISTA-LAN` scope | Active |
| DHCP server binding | Bound to `Ethernet0` (`192.168.50.10`) |

### 3.2 Network connectivity test

Configured a temporary static IPv4 address on CLIENT01:

| Setting | Temporary value |
|---|---|
| IP address | `192.168.50.50` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.50.2` |
| Preferred DNS | `192.168.50.10` |

Tested connectivity:

```cmd
ping 192.168.50.10
ping 192.168.50.2
```

**Result:** Both addresses replied successfully.

This confirmed that CLIENT01 could communicate with DC01 and the gateway. The basic network path was working, so the investigation focused on DHCP configuration rather than a general connectivity failure.

### 3.3 DHCP Address Pool investigation

Opened the DHCP management console on DC01 and inspected:

**IPv4 → VISTA-LAN → Address Pool**

Found that the pool contained the distribution range:

```text
192.168.50.100 - 192.168.50.199
```

However, an exclusion entry also covered the entire same range:

```text
192.168.50.100 - 192.168.50.199
```

This meant every address in the scope was excluded from allocation. Although DHCP was running, authorised, active and correctly bound, it had no available address to lease to CLIENT01.

<img src="screenshots/exculsion.png" alt="Exculsion" width="700">

## 4. Root cause

The DHCP Address Pool had an exclusion range covering the entire DHCP distribution range.

- **Distribution range:** `192.168.50.100` to `192.168.50.199`
- **Exclusion range:** `192.168.50.100` to `192.168.50.199`

As a result, the DHCP server had no available IP addresses to offer. CLIENT01 therefore received an APIPA address (`169.254.54.236`) instead of a DHCP lease.

## 5. Resolution

1. Opened the DHCP management console on DC01.
2. Expanded **IPv4 → VISTA-LAN → Address Pool**.
3. Located the exclusion covering `192.168.50.100` to `192.168.50.199`.
4. Deleted the incorrect exclusion.
5. On CLIENT01, restored the IPv4 settings to:
   - **Obtain an IP address automatically**
   - **Obtain DNS server address automatically**
6. Ran the following commands:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

CLIENT01 then received normal network configuration from DHCP.

## 6. Verification

The DHCP configuration on DC01 was checked using PowerShell.

### DHCP service

```powershell
Get-Service DHCPServer
```

Result:

| Status | Name | Display name |
|---|---|---|
| Running | DHCPServer | DHCP Server |

### DHCP authorisation

```powershell
Get-DhcpServerInDC
```

Result:

| IPAddress | DnsName |
|---|---|
| `192.168.50.10` | `dc01.ad.vista.internal` |

### DHCP scope

```powershell
Get-DhcpServerv4Scope
```

Result:

| Scope ID | Subnet mask | Name | State | Start range | End range | Lease duration |
|---|---|---|---|---|---|---|
| `192.168.50.0` | `255.255.255.0` | `VISTA-LAN` | Active | `192.168.50.100` | `192.168.50.199` | 8 hours |

### DHCP binding

```powershell
Get-DhcpServerv4Binding
```

Result:

| Interface alias | IP address | Binding state |
|---|---|---|
| Ethernet0 | `192.168.50.10` | True |

These checks confirmed that the DHCP service was running, the server was authorised, the scope was active, and the server was bound to the correct interface.

**Final client verification:** After removing the exclusion and restoring automatic IP and DNS configuration, CLIENT01 displayed normal network settings and successfully obtained its configuration from DHCP.

## 7. Workaround used during Windows Setup

Because Windows Setup could not continue without a network connection, used:

```cmd
start ms-cxh:localonly
```

This opened the local-account creation flow on the Windows 11 setup screen (availability can vary by Windows 11 build). It was a temporary setup workaround, not the DHCP fix.

## 8. Lessons learned

- A DHCP service can be running, authorised and correctly bound while still being unable to lease addresses.
- Always inspect the DHCP Address Pool and exclusions when a client receives an APIPA address.
- An exclusion that overlaps the entire distribution range leaves no addresses available for clients.
- A temporary static IP and successful ping tests can help distinguish basic network connectivity problems from DHCP allocation problems.
- Changing DNS settings does not fix a DHCP discovery or address-allocation failure.
- After troubleshooting with a static IP, restore the client to automatic IP and DNS configuration if it is intended to use DHCP.

## 9. Ticket summary

| Field | Entry |
|---|---|
| **Incident** | CLIENT01 was stuck on the Windows 11 “Let's connect you to a network” page and received APIPA address `169.254.54.236`. |
| **Investigation** | Installed VMware Tools; checked DHCP service, authorisation, scope and binding; tested connectivity to DC01 and the gateway using a temporary static IP; inspected the DHCP Address Pool. |
| **Root cause** | An exclusion from `192.168.50.100` to `192.168.50.199` covered the entire DHCP distribution range. |
| **Resolution** | Deleted the incorrect exclusion and restored CLIENT01 to automatic IP and DNS configuration. |
| **Verification** | CLIENT01 obtained normal network settings. PowerShell confirmed the DHCP service was running, the server was authorised, the scope was active and the Ethernet0 binding was enabled. |
| **Status** | **Resolved** |

---

## 10. Next step: Join CLIENT01 to the domain

Once network connectivity is working, continue with the domain-join task.



1. Run `winver` on CLIENT01 and confirm that Windows is **Pro** or **Enterprise**. Windows Home cannot join a traditional Active Directory domain.

<img src="screenshots/winver.png" alt="winver" width="500">

<br>
2. Check DNS resolution:

   ```cmd
   nslookup ad.vista.internal
   ```

   It should resolve to `192.168.50.10`.


3. Press **Win + R**, run `sysdm.cpl` , and select **Computer Name → Change**.


4. Set the computer name to `CLIENT01`, apply the change and restart if prompted.

5. Open the same window again, select **Domain**, and enter:

   ```text
   ad.vista.internal
   ```


<img src="screenshots/change-domain.png" alt="Change Domain" width="700">
<br>

6. When prompted, enter an account authorised to join computers to the domain, such as the domain Administrator account.

7. Restart `CLIENT01` when the domain-join process completes.

### Domain-join verification

On CLIENT01, sign in with a domain account and run:

```cmd
whoami
nltest /dsgetdc:ad.vista.internal
```

On `DC01`, open **Active Directory Users and Computers** and confirm that CLIENT01 appears in the appropriate location, commonly the **Computers** container unless another OU was selected.

**Note:** The DHCP incident is resolved. The domain join is a separate follow-up task and should only be marked complete after the verification steps succeed.
