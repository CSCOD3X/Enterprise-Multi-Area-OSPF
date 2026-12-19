# Enterprise-Multi-Area-OSPF
# Multi-Area Enterprise Network Infrastructure & NOC Operations Lab (EVE-NG)

<img width="1852" height="942" alt="Screenshot 2026-12-19 160847" src="https://github.com/user-attachments/assets/4ae9af2a-0627-419d-a3da-9edb38a2288f" />


## Overview
An end-to-end, fault-tolerant enterprise network simulation designed and implemented in **EVE-NG** using Cisco IOS/IOL routers, Layer 2/Layer 3 switches, and Linux infrastructure servers. The topology integrates **Multi-Area OSPF** (implementing all special area types), **EIGRP**, **eBGP**, **Layer 2 high availability/security**, and a complete **Network Operations Center (NOC)** stack featuring **Zabbix 6.4 (SNMPv3)**, centralized **Syslog**, **NTP**, and automated **TFTP/FTP configuration backups**.

---

## Architecture & Engineering Features

### 1. Layer 3 Dynamic Routing & WAN Edge
* **OSPFv2 Multi-Area Core (Process 1):**
  * **Area 0 (Backbone):** Redundant dual-core full-mesh (`CORE-R1-A0`, `CORE-R2-A0`) interconnected with four Area Border Routers (`ABR-A1` through `ABR-A4`) across `/30` point-to-point links with **MD5 authentication** (`area X authentication message-digest`) and `ip ospf network point-to-point` for sub-second convergence without DR/BDR elections.
  * **Area 1 (Stub Area):** Configured with `area 1 stub` across `ABR-A1`, `R1-A1`, and `R2-A1` to filter external Type-5 LSAs while retaining inter-area (`O IA`) routing for LAN 1 (`VLAN 10`, `VLAN 20`).
  * **Area 2 (Totally Stubby Area):** Configured with `area 2 stub no-summary` on `ABR-A2` to minimize routing table size on `R1-A2` and `R2-A2` (`VLAN 30`, `VLAN 40`) to a single summary default route (`O*IA 0.0.0.0/0`).
  * **Area 3 (Not-So-Stubby Area — NSSA):** Configured with `area 3 nssa` across `ABR-A3`, `R1-A3`, `R2-A3`, and `ASBR-A3` (`VLAN 50`, `VLAN 60`), permitting Type-7 LSA injection from the WAN edge while blocking external Type-5 LSAs from the core.
  * **Area 4 (Totally NSSA):** Configured with `area 4 nssa no-summary` on `ABR-A4` to isolate internal area routers (`R1-A4`, `ASBR-A4`) from both Type-5 external and Type-3 inter-area LSA flooding (`VLAN 70`, `VLAN 80`).
* **EIGRP (AS 100) & Multi-Protocol Redistribution:**
  * Operates across the **NOC-LAN** (`VLAN 90` Zabbix, `VLAN 100` Ubuntu Services, and Loopback `10.10.10.10/32`) with mutual redistribution into OSPF Area 4 on `ASBR-A4` and `R-EIGRP100`, propagating NOC subnets dynamically as inter-area (`O IA`) routes across the entire enterprise (including NSSA Area 3).
* **External BGP (eBGP) & NAT Overload (PAT):**
  * MD5-authenticated eBGP peering between **`ASBR-A3` (AS 65001)** and **`ISP-ROUTER` (AS 65002)** over `203.0.113.0/30`.
  * `ISP-ROUTER` originates `0.0.0.0/0` via BGP (`default-originate`) and performs PAT (`ip nat inside source list 100 interface Ethernet0/1 overload`) to provide live internet connectivity across all internal user and NOC VLANs.

### 2. Layer 2 Switching, High Availability & Hardening
* **First-Hop Redundancy (FHRP):** Active/standby HSRP gateway pairs (`.254` Virtual IPs) per VLAN across all user LAN segments.
* **Spanning Tree & Link Aggregation:** Rapid PVST+ (`spanning-tree mode rapid-pvst`) with Root Guard, BPDU Guard, PortFast on access ports, and LACP EtherChannel bundles.
* **Layer 2 Security Controls:** DHCP Snooping, Dynamic ARP Inspection (DAI), and VTPv3 domain synchronization.
* **Control & Management Plane Security:** SSHv2 (`modulus 2048`), local privilege-15 authentication, encrypted `enable secret`, console/VTY idle timeouts, and OSPF `passive-interface` on all end-user subinterfaces/SVIs.

### 3. NOC Monitoring & Automated Infrastructure Services
* **Zabbix 6.4 Server (`192.168.90.10` / VLAN 90):** Monitors all routers and switches via **SNMPv3 (`authPriv` — SHA1 authentication & AES128 encryption)** with `read v1default write v1default` views for interface throughput, CPU/memory utilization, and availability alerts.
* **Ubuntu Infrastructure Server (`192.168.100.10` / VLAN 100):**
  * **NTP (`ntpd`):** Stratum-8 authoritative time source synchronizing timestamps across all network devices.
  * **Centralized Syslog (`rsyslog`):** Listens on UDP/TCP `514`, dynamically sorting logs by hostname into `/var/log/cisco/%HOSTNAME%.log`.
  * **Automated TFTP Backups (`tftpd-hpa`):** Cisco IOS `archive` automatically uploads running-config backups (`tftp://192.168.100.10/$h-`) upon every `write memory`.
  * **FTP Server (`proftpd`):** Centralized repository for IOS image staging and manual configuration transfers.

---

## IP Addressing & VLAN Allocation

| Network Segment | Subnet | Gateway / VIP | Routing Domain | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Backbone Mesh** | `10.0.1.0/30` – `10.0.1.32/30` | Point-to-Point | OSPF Area 0 | Dual-Core (`CORE-R1/R2`) to `ABR-A1`..`A4` |
| **Area 1 Transit** | `10.0.1.36/30`, `10.0.1.40/30` | Point-to-Point | OSPF Area 1 (Stub) | `ABR-A1` to `R1-A1` & `R2-A1` |
| **Area 2 Transit** | `10.0.1.44/30`, `10.0.1.48/30` | Point-to-Point | OSPF Area 2 (Totally Stub) | `ABR-A2` to `R1-A2` & `R2-A2` |
| **Area 3 Transit** | `10.0.1.52/30`, `10.0.1.56/30`, `10.0.1.68/30` | Point-to-Point | OSPF Area 3 (NSSA) | `ABR-A3` to `R1-A3`, `R2-A3` & `ASBR-A3` |
| **Area 4 Transit** | `10.0.1.60/30`, `10.0.1.64/30` | Point-to-Point | OSPF Area 4 (Totally NSSA) | `ABR-A4` to `R1-A4` & `ASBR-A4` |
| **NOC Transit** | `10.0.1.72/30` | Point-to-Point | OSPF Area 4 / EIGRP 100 | `ASBR-A4` to `R-EIGRP100` |
| **eBGP WAN Link** | `203.0.113.0/30` | `.1` / `.2` | eBGP (`AS 65001` ↔ `AS 65002`) | `ASBR-A3` to `ISP-ROUTER` |
| **LAN 1 (VLAN 10 / 20)** | `192.168.10.0/24`, `192.168.20.0/24` | `.254` (HSRP) | OSPF Area 1 | End-User Workstations |
| **LAN 2 (VLAN 30 / 40)** | `192.168.30.0/24`, `192.168.40.0/24` | `.254` (HSRP) | OSPF Area 2 | End-User Workstations |
| **LAN 3 (VLAN 50 / 60)** | `192.168.50.0/24`, `192.168.60.0/24` | `.254` (HSRP) | OSPF Area 3 | End-User Workstations |
| **LAN 4 (VLAN 70 / 80)** | `192.168.70.0/24`, `192.168.80.0/24` | `.254` (HSRP) | OSPF Area 4 | End-User Workstations |
| **NOC-LAN (VLAN 90)** | `192.168.90.0/24` | `192.168.90.254` | OSPF Area 4 / EIGRP 100 | Zabbix Monitoring Server (`192.168.90.10`) |
| **NOC-LAN (VLAN 100)** | `192.168.100.0/24` | `192.168.100.254` | OSPF Area 4 / EIGRP 100 | Ubuntu Services Server (`192.168.100.10`) |

---

## Real-World Troubleshooting & Design Resolutions

1. **Dynamic Propagation of NOC Subnets into NSSA (`Area 3`) Without Static Routes:**
   * *Challenge:* Because OSPF NSSA (`Area 3`) blocks Type-5 External LSAs (`O E2`), redistributing NOC-LAN subnets (`192.168.90.0/24`, `192.168.100.0/24`) solely from EIGRP 100 prevented `R2-A3` and `ASBR-A3` from learning return paths to the Zabbix and Syslog/TFTP servers while `ASBR-A3` originated `0.0.0.0/0` for internet access.
   * *Resolution:* Configured `R-EIGRP100` to advertise `192.168.90.0/24` and `192.168.100.0/24` natively into OSPF Area 4 while keeping Loopback `10.10.10.10/32` redistributed via EIGRP 100. `ABR-A4` subsequently advertised the NOC subnets into Area 0 as Type-3 (`O IA`) routes, allowing `ABR-A3` to inject them dynamically into NSSA Area 3 without static routes.
2. **Eliminating Route Feedback Loops & `Null0` Blackholes During eBGP-to-OSPF Redistribution:**
   * *Challenge:* BGP `aggregate-address ... summary-only` on `ASBR-A3` generated local `Null0` discard routes for `10.0.0.0/8` and `192.168.0.0/16`, blackholing internal return traffic transiting `ASBR-A3`.
   * *Resolution:* Removed the summary `Null0` aggregates on `ASBR-A3` and used targeted BGP `network` advertisements paired with clean NSSA default-route origination (`area 3 nssa default-information-originate` + `default-information originate`).
3. **Preventing OSPF MD5 Authentication Warnings on NAT Virtual Interfaces (`NVI0`):**
   * *Challenge:* Enabling NAT on Cisco IOL created a virtual `NVI0` interface cloning the inside interface IP, triggering `%OSPF-4-NOVALIDKEY` syslog alerts under broad `network` statements.
   * *Resolution:* Switched OSPF attachment on NAT-enabled routers to explicit interface-level OSPF (`ip ospf 1 area X`), isolating `NVI0` from the OSPF process.
4. **Resolving Zabbix 6.4 SNMPv3 Polling & EngineID Caching on Cloned Cisco IOL Nodes:**
   * *Challenge:* Cloned Cisco IOL routers exhibited restricted MIB view permissions and stale SNMPv3 `engineID` caching in Zabbix poller memory.
   * *Resolution:* Assigned explicit `read v1default write v1default` views to the SNMPv3 group, enabled `Use combined requests` for Zabbix 6.4 `walk` master items, and flushed cached poller state via `systemctl restart zabbix-server`.

---

## Verification Commands

```ios
! Verify OSPF Multi-Area Adjacencies & MD5 Authentication
show ip ospf neighbor
show ip ospf interface Ethernet0/0

! Verify eBGP Peering & Advertised Prefixes
show ip bgp summary
show ip bgp

! Verify EIGRP & Multi-Protocol Routing Table
show ip eigrp neighbors
show ip route

! Verify NTP Synchronization & Automated TFTP Config Archive
show ntp status
show archive
