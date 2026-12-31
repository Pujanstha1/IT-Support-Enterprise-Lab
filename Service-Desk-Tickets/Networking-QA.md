# Networking Questions and Model Answers


## 1. What happens when you open https://www.ato.gov.au?
1. The browser reads the URL: protocol HTTPS, host `www.ato.gov.au`.
2. **DNS:** the browser and Windows check their caches (and the hosts file). If there is no answer, the PC asks its DNS server for the IP address.
3. **Routing:** the address is outside the local subnet, so the PC sends traffic to the default gateway.
4. **ARP:** the PC finds the gateway's MAC address.
5. **NAT:** the router swaps the private source address for its public one.
6. **TCP handshake** on port 443: SYN, SYN-ACK, ACK. (Some sites use QUIC over UDP 443 instead.)
7. **TLS:** the certificate is checked and encryption is set up.
8. **HTTPS:** the browser requests the page, receives it (often from a content delivery network) and renders it.

## 2. What do a switch, router and firewall do?
- **Switch:** connects devices in a LAN and forwards frames by MAC address.
- **Router:** connects different networks and forwards packets by IP address.
- **Firewall:** allows or blocks traffic using rules, such as address, port and application.

## 3. Which destination IP and MAC are used to reach a remote server?
Destination IP: the **remote server**. Destination MAC: the **default gateway**. MAC addresses only work on the local network and change at each hop. IP addresses normally stay the same end to end, except where NAT changes them.

## 4. Analyse 192.168.10.70/26. Can it reach .60 without a router?
- /26 is mask `255.255.255.192`, block size 64.
- Subnets start at .0, .64, .128 and .192.
- Network `.64`, broadcast `.127`, usable `.65` to `.126`.
- Usable hosts: 64 − 2 = **62**.
- `.60` is in the `.0` subnet, so a **router is needed**.

## 5. TCP or UDP?
| | TCP | UDP |
|---|---|---|
| Connection | Handshake first | None |
| Delivery | Acknowledged, ordered, resent if lost | Not guaranteed |
| Examples | HTTPS, SMB, RDP | DHCP, most DNS queries, voice and video |

RDP can also use UDP.

## 6. Ports
| Service | Port |
|---|---|
| DNS | 53 (UDP and TCP) |
| HTTPS | 443 |
| RDP | 3389 |
| SMB | 445 |
| Kerberos | 88 |
| LDAP | 389 |
| LDAPS | 636 |

## 7. A Finance PC has 169.254.23.8. What now?
It has an **APIPA** address: it is set to use DHCP but no DHCP server answered.
1. Check the cable, Wi-Fi and link light.
2. Check the adapter is enabled and set to obtain an address automatically.
3. Run `ipconfig /release`, then `ipconfig /renew`, then `ipconfig /all`.

If others are affected, check the DHCP service, whether the scope is full, and the VLAN or DHCP relay. Escalate if it is a network or server fault.

## 8. Ping 8.8.8.8 works but google.com does not open
Suspect DNS.
- `ipconfig /all`: which DNS server is set?
- `nslookup google.com`: does it fail?
- `nslookup google.com 8.8.8.8`: if this works, the configured DNS server or the path to it is the problem.
- `ipconfig /flushdns`: clears a stale cache.

If DNS works, check the proxy, firewall (port 443) and browser. On a corporate network, public DNS may be blocked.

## 9. A domain PC browses the web but cannot open \\FS01\Finance. DNS is 8.8.8.8.
Public DNS knows nothing about the internal domain, so the PC cannot reliably find `FS01` or domain controllers. **Fix:** set DNS to the domain's DNS server (usually through DHCP), run `ipconfig /flushdns`, then test `nslookup FS01` and open the share.

## 10. "The internet is down." What do you ask?
- Who is affected: one person, a team or everyone?
- What exactly fails, and what is the error?
- When did it start?
- What changed?
- Wi-Fi, cable or VPN?

##  Why not use 192.168.1.0/24 for the lab?
It matches the home network. Overlapping subnets cause routing conflicts, because the host cannot tell which network an address belongs to.

##  Which DNS server should DC01 use after promotion?
**Itself** (`192.168.50.10` or `127.0.0.1`), because it hosts the DNS zone that holds the records used to locate domain services. Internet names are resolved through forwarders or root hints. With two domain controllers, each usually points to its partner first and itself second.
