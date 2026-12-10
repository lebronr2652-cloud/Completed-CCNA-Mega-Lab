A large, multi-site Cisco Packet Tracer lab covering most of the CCNA (200-301) exam blueprint in one network: two offices with redundant distribution switches, a routed core, an Internet edge with NAT, IPv6, network services, Layer 2 security, and wireless.

**Tool:** Cisco Packet Tracer [version] | **Difficulty:** Advanced | **Format:** Packet Tracer activity (`.pka`)

> **Credit:** The lab scenario and task list come from the free Mega Lab in Jeremy's IT Lab CCNA course. I built and verified every configuration myself from the task list; the lab design is his.

---

## Table of Contents

1. [What This Lab Covers](#what-this-lab-covers)
2. [Network Overview](#network-overview)
3. [Addressing Scheme](#addressing-scheme)
4. [VLAN Plan](#vlan-plan)
5. [HSRP and Spanning Tree Design](#hsrp-and-spanning-tree-design)
6. [Lab Walkthrough by Part](#lab-walkthrough-by-part)
7. [Known Packet Tracer Limitations](#known-packet-tracer-limitations)
8. [How to Open the Lab](#how-to-open-the-lab)
9. [Key Takeaways](#key-takeaways)
10. [About Me](#about-me)

---

## What This Lab Covers

| Area | Technologies |
|------|--------------|
| Device hardening | Hostnames, type 9 (scrypt) secrets, local users, console timeouts, synchronous logging |
| Layer 2 | VLANs, VTPv2, 802.1Q trunking, DTP disabled, custom native VLAN, Layer 2 EtherChannel (PAgP and LACP) |
| Layer 3 switching | Routed ports, Layer 3 EtherChannel, SVIs, IP routing on core and distribution |
| First-hop redundancy | HSRPv2 with per-VLAN load balancing, priority, and preemption |
| Spanning tree | Rapid PVST+, root bridge placement aligned with HSRP, PortFast, BPDU Guard |
| Routing | OSPFv2 (single area), passive interfaces, point-to-point network type, static and floating default routes, default route redistribution (ASBR) |
| IP services | DHCP server and relay, DNS, NTP (with authentication), SNMP, Syslog, FTP (IOS upgrade), SSH |
| NAT | Static NAT, dynamic pool-based PAT, Internet failover testing |
| Security | Extended ACLs, standard ACL for VTY access, port security, DHCP snooping, Dynamic ARP Inspection |
| Discovery protocols | CDP disabled, LLDP enabled |
| IPv6 | Dual-stack preparation, EUI-64 addressing, IPv6 routing, recursive and fully specified floating default routes |
| Wireless | Wireless LAN Controller (WLC), lightweight APs, dynamic interface, WPA2/AES WLAN |

---

## Network Overview

- **Edge:** Router **R1** connects to the Internet through two links (`G0/0/0` primary and `G0/1/0` backup, both DHCP clients) and to the internal network through two links to the core.
- **Core:** **CSW1** and **CSW2**, Layer 3 switches joined by a Layer 3 EtherChannel (`Po1`).
- **Office A:** Distribution switches **DSW-A1** and **DSW-A2**, access switches **ASW-A1** through **ASW-A3**, and a wireless LAN controller (**WLC1**) with lightweight APs.
- **Office B:** Distribution switches **DSW-B1** and **DSW-B2**, access switches **ASW-B1** through **ASW-B3**, and a server (**SRV1**).
- **Services:** SRV1 provides DNS and Syslog, and acts as the FTP server for the IOS upgrade. R1 provides DHCP, NTP, and NAT.

---

## Addressing Scheme

### Routed Links and Loopbacks

| Device | Interface | IPv4 Address |
|--------|-----------|--------------|
| R1 | G0/0/0 | DHCP client |
| R1 | G0/1/0 | DHCP client |
| R1 | G0/0 | 10.0.0.33/30 |
| R1 | G0/1 | 10.0.0.37/30 |
| R1 | Loopback0 | 10.0.0.76/32 |
| CSW1 | G1/0/1 | 10.0.0.34/30 |
| CSW1 | Po1 | 10.0.0.41/30 |
| CSW1 | G1/1/1 | 10.0.0.45/30 |
| CSW1 | G1/1/2 | 10.0.0.49/30 |
| CSW1 | G1/1/3 | 10.0.0.53/30 |
| CSW1 | G1/1/4 | 10.0.0.57/30 |
| CSW1 | Loopback0 | 10.0.0.77/32 |
| CSW2 | G1/0/1 | 10.0.0.38/30 |
| CSW2 | Po1 | 10.0.0.42/30 |
| CSW2 | G1/1/1 | 10.0.0.61/30 |
| CSW2 | G1/1/2 | 10.0.0.65/30 |
| CSW2 | G1/1/3 | 10.0.0.69/30 |
| CSW2 | G1/1/4 | 10.0.0.73/30 |
| CSW2 | Loopback0 | 10.0.0.78/32 |
| DSW-A1 | G1/1/1 | 10.0.0.46/30 |
| DSW-A1 | G1/1/2 | 10.0.0.62/30 |
| DSW-A1 | Loopback0 | 10.0.0.79/32 |
| DSW-A2 | G1/1/1 | 10.0.0.50/30 |
| DSW-A2 | G1/1/2 | 10.0.0.66/30 |
| DSW-A2 | Loopback0 | 10.0.0.80/32 |
| DSW-B1 | G1/1/1 | 10.0.0.54/30 |
| DSW-B1 | G1/1/2 | 10.0.0.70/30 |
| DSW-B1 | Loopback0 | 10.0.0.81/32 |
| DSW-B2 | G1/1/1 | 10.0.0.58/30 |
| DSW-B2 | G1/1/2 | 10.0.0.74/30 |
| DSW-B2 | Loopback0 | 10.0.0.82/32 |

### Access Switch Management (VLAN 99)

| Device | Interface | Default Gateway (HSRP VIP) |
|--------|-----------|----------------------------|
| ASW-A1 | 10.0.0.4/28 | 10.0.0.1 |
| ASW-A2 | 10.0.0.5/28 | 10.0.0.1 |
| ASW-A3 | 10.0.0.6/28 | 10.0.0.1 |
| ASW-B1 | 10.0.0.20/28 | 10.0.0.17 |
| ASW-B2 | 10.0.0.21/28 | 10.0.0.17 |
| ASW-B3 | 10.0.0.22/28 | 10.0.0.17 |

### Servers and Wireless

| Device | Address | Notes |
|--------|---------|-------|
| SRV1 | 10.5.0.4, gateway = 10.5.0.1 | Static; DNS and Syslog server |
| WLC1 | 10.0.0.7 | Management GUI at https://10.0.0.7 |

### IPv6

| Device | Interface | IPv6 Address |
|--------|-----------|--------------|
| R1 | G0/0/0 | 2001:db8:a::2/64 |
| R1 | G0/1/0 | 2001:db8:b::2/64 |
| R1/CSW1 | G0/0 / G1/0/1 | 2001:db8:a1::/64 prefix, EUI-64 |
| R1/CSW2 | G0/1 / G1/0/1 | 2001:db8:a2::/64 prefix, EUI-64 |
| CSW1, CSW2 | Po1 | IPv6 enable without IPv6 address (link-local) |

---

## VLAN Plan

### Office A

| VLAN | Name | Subnet |
|------|------|--------|
| 10 | PCs | 10.1.0.0/24 |
| 20 | Phones | 10.2.0.0/24 |
| 40 | Wi-Fi | 10.6.0.0/24 |
| 99 | Management | 10.0.0.0/28 |

### Office B

| VLAN | Name | Subnet |
|------|------|--------|
| 10 | PCs | 10.3.0.0/24 |
| 20 | Phones | 10.4.0.0/24 |
| 30 | Servers | 10.5.0.0/24 |
| 99 | Management | 10.0.0.16/28 |

Native VLAN on all trunks: **1000** (unused). Each office runs its own VTPv2 domain (`JeremysITLab`) with one distribution switch as server and the rest as clients.

---

## HSRP and Spanning Tree Design

HSRPv2 is configured on the distribution pairs, with active gateways split between the two switches in each office so both are used. Priority is the default plus 5 (105) on the active router, with preemption enabled. The spanning tree root for each VLAN is aligned with the HSRP active router (priority 0) and the standby router is set one increment higher (4096).

### Office A

| Group | VLAN | VIP | DSW-A1 | DSW-A2 | Active Router |
|-------|------|-----|--------|--------|---------------|
| 1 | 99 Management | 10.0.0.1 | 10.0.0.2 | 10.0.0.3 | DSW-A1 |
| 2 | 10 PCs | 10.1.0.1 | 10.1.0.2 | 10.1.0.3 | DSW-A1 |
| 3 | 20 Phones | 10.2.0.1 | 10.2.0.2 | 10.2.0.3 | DSW-A2 |
| 4 | 40 Wi-Fi | 10.6.0.1 | 10.6.0.2 | 10.6.0.3 | DSW-A2 |

### Office B

| Group | VLAN | VIP | DSW-B1 | DSW-B2 | Active Router |
|-------|------|-----|--------|--------|---------------|
| 1 | 99 Management | 10.0.0.17 | 10.0.0.18 | 10.0.0.19 | DSW-B1 |
| 2 | 10 PCs | 10.3.0.1 | 10.3.0.2 | 10.3.0.3 | DSW-B1 |
| 3 | 20 Phones | 10.4.0.1 | 10.4.0.2 | 10.4.0.3 | DSW-B2 |
| 4 | 30 Servers | 10.5.0.1 | 10.5.0.2 | 10.5.0.3 | DSW-B2 |

---

## Lab Walkthrough by Part

### Part 1: Initial Setup

- Configured the hostname on every router and switch.
- Enable secret `jeremysitlab` using type 9 hashing (type 5 where type 9 wasn't supported).
- Local user `cisco` with secret `ccna`, also type 9.
- Console line: `login local`, 30-minute inactivity timeout, synchronous logging.

### Part 2: VLANs and Layer 2 EtherChannel

- **Office A:** `PortChannel1` between DSW-A1 and DSW-A2 using **PAgP** (Cisco-proprietary), both sides `desirable`.
- **Office B:** `PortChannel1` between DSW-B1 and DSW-B2 using **LACP** (open standard), both sides `active`.
- All Access-to-Distribution links (including the EtherChannels) are trunks with DTP disabled, native VLAN 1000, and allowed VLANs pruned per office (A: 10, 20, 40, 99; B: 10, 20, 30, 99).
- One distribution switch per office is a **VTPv2 server** (domain `JeremysITLab`); the other switches are clients and joined the domain. VLANs were created once on the server and propagated.
- Access ports: PCs in VLAN 10, phones in VLAN 20, SRV1 in VLAN 30, static access mode with DTP disabled. LWAPs do not use FlexConnect.
- ASW-A1's link to WLC1 is a trunk carrying the Wi-Fi and Management VLANs, with Management untagged (native), and DTP disabled.
- All unused ports on Access and Distribution switches are administratively shut down.

### Part 3: IP Addressing, Layer 3 EtherChannel, HSRP

- Addressed all routed interfaces, loopbacks, and SVIs per the addressing tables.
- Enabled `ip routing` on all Core and Distribution switches.
- Built a **Layer 3 EtherChannel** (PAgP, both sides `desirable`) between CSW1 and CSW2 using routed ports.
- Configured management SVIs on the Access switches with the correct default gateway.
- Configured **HSRPv2** on all four distribution switches for every VLAN, with the priority and preemption design in the HSRP table.

### Part 4: Rapid Spanning Tree

- Enabled **Rapid PVST+** on all Access and Distribution switches.
- Root bridge for each VLAN matches the HSRP active router (lowest possible priority); the HSRP standby router has one priority increment above.
- **PortFast** and **BPDU Guard** on all end-host ports (including the WLC1 port), configured in interface mode.

### Part 5: Static and Dynamic Routing

- **OSPFv2** process 1, area 0, on R1 (LAN-facing) and all Core and Distribution Layer 3 interfaces.
- Router IDs manually set to match each device's loopback.
- On switches: `network` statements with exact interface IPs. On R1: OSPF enabled in interface config mode.
- Loopbacks and Distribution SVIs (except Management) are **passive**.
- Point-to-point network type on physical links between OSPF neighbors (not on the CSW1/CSW2 Layer 3 PortChannel).
- Two **recursive default static routes** on R1, one per Internet connection. The route via `G0/1/0` is a **floating static route** (AD one higher than default).
- R1 is the **OSPF ASBR**, advertising its default route to the OSPF domain.

### Part 6: Network Services (DHCP, DNS, NTP, SNMP, Syslog, FTP, SSH, NAT)

#### DHCP

- R1 is the DHCP server for both offices. The first ten usable addresses of each pool are excluded.
- Pools: `A-Mgmt` (10.0.0.0/28), `A-PC` (10.1.0.0/24), `A-Phone` (10.2.0.0/24), `B-Mgmt` (10.0.0.16/28), `B-PC` (10.3.0.0/24), `B-Phone` (10.4.0.0/24), `Wi-Fi` (10.6.0.0/24).
- Domain `jeremysitlab.com`, DNS server SRV1 (10.5.0.4). The Management pools include the WLC address (10.0.0.7).
- Distribution switches act as **DHCP relays** pointing at R1's Loopback0.

#### DNS

- SRV1 hosts records for `google.com`, `youtube.com`, `jeremysitlab.com`, and a CNAME for `www.jeremysitlab.com`.
- All routers and switches use domain `jeremysitlab.com` and SRV1 as their DNS server.

#### NTP

- R1 is a stratum 5 NTP master and syncs from an external server (216.239.35.0).
- All Core, Distribution, and Access switches use R1's loopback as their NTP server with **authentication** (key 1, password `ccna`).

#### SNMP and Syslog

- SNMP community `SNMPSTRING` with read-only (GET) access on all devices.
- Syslog sent to SRV1 at all severity levels, plus an 8192-byte logging buffer.

#### FTP IOS upgrade

- Configured R1's FTP credentials, copied `c2900-universalk9-mz.SPA.155-3.M4a.bin` from SRV1 to flash, reloaded R1 on the new image, and deleted the old image.

#### SSH

- Largest RSA modulus, SSHv2 only, standard ACL 1 on the VTY lines permitting only the Office A PCs subnet, `transport input ssh`, `login local`, synchronous logging.

#### NAT

- **Static NAT** so the Internet can reach SRV1 at `203.0.113.113`.
- **Dynamic PAT** for the Office A/B PC, Phone, and Wi-Fi subnets using ACL 2 and pool `POOL1` (203.0.113.200 - 203.0.113.207, /29).
- Tested **Internet failover** by shutting `G0/0/0` and re-pinging `jeremysitlab.com`; re-applied `default-information originate` as needed for Packet Tracer.

#### CDP / LLDP

- Disabled CDP on all devices and enabled LLDP. LLDP transmit disabled on Access switch host ports (F0/1).

### Part 7: Security (ACLs and Layer 2 Security)

- **Extended ACL** `OfficeA_to_OfficeB`: permit ICMP from Office A PCs to Office B PCs, deny all other traffic between those subnets, permit everything else. Applied close to the source, following extended ACL best practice.
- **Port security** on each Access switch's F0/1: minimum necessary MAC addresses (SRV1 uses one), violation mode that drops invalid traffic without shutting the port and sends notifications, and sticky learning so MACs are saved to the running-config.
- **DHCP Snooping** on all Access switches: enabled on all active VLANs, trusted ports set, Option 82 insertion disabled, rate limit 15 pps on untrusted ports (100 pps on ASW-A1's link to WLC1).
- **Dynamic ARP Inspection** on all Access switches: enabled on active VLANs, trusted ports set, all optional validation checks enabled.

### Part 8: IPv6

- Enabled IPv6 routing and addressed R1, CSW1, and CSW2 (static `/64`s on R1's Internet links, EUI-64 on the internal links, link-local only on the CSW1/CSW2 PortChannel).
- Two default routes on R1: a **recursive** route via `2001:db8:a::1` and a **fully specified** floating route via `2001:db8:b::1` (AD one higher).

### Part 9: Wireless

- Logged into WLC1's GUI from a PC.
- Created a **dynamic interface** for the Wi-Fi VLAN (VLAN 40, port 1, `.4` of its subnet, gateway `.1`, DHCP server 10.0.0.76).
- Created and enabled the **Wi-Fi WLAN** (SSID `Wi-Fi`, WPA2 with AES, PSK authentication).
- Verified both lightweight APs associated with the controller.

---

## Known Packet Tracer Limitations

- NTP can take a very long time to synchronize in Packet Tracer, so the lab says not to wait for it.
- Wireless clients can't lease an IP from the Wi-Fi DHCP pool in Packet Tracer.
- Packet Tracer doesn't support `default-information originate always`, so Internet failover requires removing and re-adding `default-information originate`.
- Password encryption in this lab is intentionally minimal. Packet Tracer has a known bug where it rejects passwords configured with Type 5 and 9 encryption, so weaker encryption was used to keep the lab functional.

---

## How to Open the Lab

- Install **Cisco Packet Tracer** (free with a Cisco Networking Academy account).
- Download `CCNA_Mega_Lab.pka` from this repository.
- Open it with **File > Open**.

---

## Key Takeaways

- **Plan before you configure.** I learned to draft commands in a text editor first and review them carefully before entering them into the devices. This helped me catch typos and logic errors early, and it let me copy and paste commands, which made the process faster and less error-prone. The one caveat is that a mistake in the notes gets copied too, so the review step matters.
- **Hands-on experience deepened my understanding.** Building this lab showed me how traffic moves through a network and how different network services work together to keep it secure and functional.

---

## About Me

- **Robert LeBron:** Aspiring Network Administrator/ Network Engineer
- **LinkedIn:** https://www.linkedin.com/in/robert-lebron-945b35453/
- **Certifications:**
  - CCNA (Earned on 12/2/26)
  - Certificate in Cybersecurity from DeVry University (Earned 6/25)
  - Associate of Applied Science in Cybersecurity and Networking (Earned 6/25)
- **E-mail:** roblebron333@gmail.com
