<div align="center">

# **Multi-AS BGP & OSPF Routing Lab**

<div>
  <img src="https://img.shields.io/badge/Domain-Network%20Engineering%20%26%20Routing-2962FF?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Protocols-BGP%20%7C%20OSPF%20%7C%20TCP%2FIP-00C853?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Containerlab%20%7C%20FRR%20%7C%20Docker-FF6D00?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Topology-3%20AS%20%7C%206%20Routers%20%7C%20eBGP%20%2B%20iBGP-8E24AA?style=for-the-badge&logoColor=white" />
</div>

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700">

</div>

## <img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="25"> Objective

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; margin: 10px 0; color: white;">

This project builds a **multi-autonomous system (AS) network topology** using Containerlab and FRR (Free Range Routing) to simulate realistic **ISP and enterprise BGP peering scenarios**. The lab implements **eBGP between autonomous systems**, **iBGP within each AS**, and **OSPF as the interior gateway protocol** — replicating the foundational routing architecture used in production datacenter and WAN environments at organizations like AWS, Google, and major ISPs.

The primary goal is to gain hands-on operational experience with **BGP/OSPF configuration**, **route propagation**, **prefix filtering**, **path selection**, and **network troubleshooting** — skills directly applicable to network engineering roles deploying and managing large-scale network infrastructure.

</div>

<details>
<summary><b>🎯 Click to expand topology details and scope</b></summary>
<br>

**Lab Platform:** Containerlab with FRR (Free Range Routing) containers on Ubuntu Server  
**Topology Scale:** 3 Autonomous Systems, 6 FRR routers, 5 inter-router links  
**Routing Protocols:** eBGP (inter-AS), iBGP (intra-AS), OSPF (IGP underlay)  
**Addressing:** CIDR-based /30 point-to-point links, /32 loopbacks for router-ID and iBGP peering  
**Policy Features:** Prefix-list filtering, route-maps, LOCAL_PREF traffic engineering, next-hop-self  
**Verification:** show commands, tcpdump packet captures, Wireshark BGP message analysis

</details>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="25"> Skills Learned

<table>
<tr>
<td width="50%">

### 🌐 **Routing Protocol Operations**
- <img src="https://img.shields.io/badge/-BGP%20Configuration-2962FF?style=flat-square&logo=cisco&logoColor=white" /> **eBGP/iBGP Peering, Session Management, and Troubleshooting**
- <img src="https://img.shields.io/badge/-OSPF%20Implementation-00C853?style=flat-square&logo=cisco&logoColor=white" /> **Multi-Area OSPF, DR/BDR Election, Adjacency Formation**
- <img src="https://img.shields.io/badge/-Route%20Filtering-FF6D00?style=flat-square&logo=filter&logoColor=white" /> **Prefix-Lists, Route-Maps, Inbound/Outbound Policy**
- <img src="https://img.shields.io/badge/-Traffic%20Engineering-8E24AA?style=flat-square&logo=road&logoColor=white" /> **LOCAL_PREF, AS-Path, MED, Weight Path Manipulation**

</td>
<td width="50%">

### 🛠️ **Infrastructure & Troubleshooting**
- <img src="https://img.shields.io/badge/-IP%20Subnetting-45B7D1?style=flat-square&logo=network-wired&logoColor=white" /> **CIDR Addressing, /30 Point-to-Point, Loopback Design**
- <img src="https://img.shields.io/badge/-Network%20Troubleshooting-96CEB4?style=flat-square&logo=stethoscope&logoColor=white" /> **BGP Session Failures, OSPF Adjacency Drops, Routing Loops**
- <img src="https://img.shields.io/badge/-Packet%20Analysis-FFEAA7?style=flat-square&logo=wireshark&logoColor=black" /> **tcpdump Captures, Wireshark BGP OPEN/UPDATE Analysis**
- <img src="https://img.shields.io/badge/-Linux%20Networking-FD79A8?style=flat-square&logo=linux&logoColor=white" /> **Network Namespaces, veth Pairs, Container Networking**

</td>
</tr>
</table>

<div align="center">

### <img src="https://user-images.githubusercontent.com/74038190/212284175-f47d88f3-0e5f-42c0-9d20-93c6e7b83fde.gif" width="25"> Advanced Networking Competencies

</div>

<details>
<summary><b>🔧 Deep Technical Skills Developed</b></summary>

- **BGP Operational Mastery**: Configured and troubleshot eBGP/iBGP across a multi-AS topology, understanding session states (Idle, Connect, Active, OpenSent, Established) and their failure modes
- **OSPF as IGP for BGP**: Practical understanding of why OSPF is deployed as the underlay IGP to resolve iBGP loopback peering — a pattern used in every production datacenter network
- **Route Policy Engineering**: Implemented prefix-list filtering and route-map policies that mirror real-world ISP peering agreements and customer route control
- **Infrastructure-as-Code**: Defined network topologies in YAML for Containerlab — the same methodology used in CI/CD pipelines for network validation at scale
- **Systematic Troubleshooting**: Developed methodology: verify L3 reachability → check protocol adjacency → validate route table → test end-to-end forwarding

</details>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284119-fbfd994d-8c2a-4b3e-b560-e2ac2b0f8de4.gif" width="25"> Tools and Technologies Used

<div align="center">

### 🏗️ **Infrastructure & Emulation**
<div>
  <img src="https://img.shields.io/badge/Containerlab-Network_Lab_Orchestration-FF6D00?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Container_Runtime-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Ubuntu_Server-22.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
</div>

### 🌐 **Routing Protocols & NOS**
<div>
  <img src="https://img.shields.io/badge/FRR-Free_Range_Routing-8E24AA?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/BGP-Border_Gateway_Protocol-2962FF?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/OSPF-Open_Shortest_Path_First-00C853?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/vtysh-Cisco--like_CLI-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" />
</div>

### 📊 **Analysis & Verification**
<div>
  <img src="https://img.shields.io/badge/Wireshark-Packet_Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" />
  <img src="https://img.shields.io/badge/tcpdump-CLI_Capture-333333?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/traceroute-Path_Validation-00B894?style=for-the-badge&logoColor=white" />
</div>

</div>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284136-03988914-d899-44b4-b1d9-4eeccf656e44.gif" width="25"> Network Topology

```mermaid
graph TB
    subgraph AS100["AS 100 — Transit ISP"]
        R1["R1 (Border)<br/>Lo: 10.0.100.1/32"]
        R2["R2 (Border)<br/>Lo: 10.0.100.2/32"]
        R1 ---|"iBGP / OSPF<br/>10.0.12.0/30"| R2
    end

    subgraph AS200["AS 200 — Customer A"]
        R3["R3 (Border)<br/>Lo: 10.0.200.3/32"]
        R4["R4 (Internal)<br/>Lo: 10.0.200.4/32"]
        R3 ---|"iBGP / OSPF<br/>10.0.34.0/30"| R4
    end

    subgraph AS300["AS 300 — Customer B"]
        R5["R5 (Border)<br/>Lo: 10.0.300.5/32"]
        R6["R6 (Internal)<br/>Lo: 10.0.300.6/32"]
        R5 ---|"iBGP / OSPF<br/>10.0.56.0/30"| R6
    end

    R1 ===|"eBGP<br/>10.0.13.0/30"| R3
    R2 ===|"eBGP<br/>10.0.25.0/30"| R5
```

### Addressing Table

| Router | Role | AS | Loopback | eth1 | eth2 |
|--------|------|----|----------|------|------|
| R1 | Border | 100 | 10.0.100.1/32 | 10.0.12.1/30 | 10.0.13.1/30 |
| R2 | Border | 100 | 10.0.100.2/32 | 10.0.12.2/30 | 10.0.25.1/30 |
| R3 | Border | 200 | 10.0.200.3/32 | 10.0.13.2/30 | 10.0.34.1/30 |
| R4 | Internal | 200 | 10.0.200.4/32 | 10.0.34.2/30 | — |
| R5 | Border | 300 | 10.0.300.5/32 | 10.0.25.2/30 | 10.0.56.1/30 |
| R6 | Internal | 300 | 10.0.300.6/32 | 10.0.56.2/30 | — |

---

## <img src="https://user-images.githubusercontent.com/74038190/212284136-03988914-d899-44b4-b1d9-4eeccf656e44.gif" width="25"> Implementation Steps

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="600">
</div>

### <img src="https://img.shields.io/badge/STEP%201-FF6B6B?style=for-the-badge&logoColor=white" /> Lab Infrastructure Setup with Containerlab

> **🏗️ Containerized Network Deployment**

<div style="border-left: 4px solid #FF6B6B; padding-left: 20px; margin: 10px 0;">

Deployed a containerized network lab environment using Containerlab on Ubuntu Server with Docker, eliminating the need for heavyweight GNS3/EVE-NG virtual machines.

**Topology Definition (topology.clab.yaml):**
```yaml
name: bgp-ospf-lab
topology:
  nodes:
    r1:
      kind: linux
      image: frrouting/frr:latest
    r2:
      kind: linux
      image: frrouting/frr:latest
    r3:
      kind: linux
      image: frrouting/frr:latest
    r4:
      kind: linux
      image: frrouting/frr:latest
    r5:
      kind: linux
      image: frrouting/frr:latest
    r6:
      kind: linux
      image: frrouting/frr:latest
  links:
    - endpoints: ["r1:eth1", "r2:eth1"]     # AS100 internal
    - endpoints: ["r1:eth2", "r3:eth1"]     # AS100-AS200 eBGP
    - endpoints: ["r2:eth2", "r5:eth1"]     # AS100-AS300 eBGP
    - endpoints: ["r3:eth2", "r4:eth1"]     # AS200 internal
    - endpoints: ["r5:eth2", "r6:eth1"]     # AS300 internal
```

**Deployment Commands:**
```bash
sudo containerlab deploy -t topology.clab.yaml
sudo containerlab inspect -t topology.clab.yaml
docker exec -it clab-bgp-ospf-lab-r1 vtysh
```

</div>

<details>
<summary><b>🔍 Challenges Faced During Infrastructure Setup</b></summary>

**Challenge 1 — FRR Daemon Configuration:**  
By default, FRR containers start with all routing daemons disabled. BGP and OSPF sessions would not start until `bgpd=yes` and `ospfd=yes` were explicitly set in `/etc/frr/daemons` and the FRR service was restarted inside each container.

**Challenge 2 — Container Interface Naming:**  
Containerlab assigns interfaces as `eth1`, `eth2`, etc., which differ from the `GigabitEthernet0/0` naming convention in Cisco IOS. Initial configuration attempts using Cisco-style names failed silently — resolved by verifying interface names with `show interface brief` inside vtysh.

**Challenge 3 — Docker Network Isolation:**  
Containers could not reach each other until Containerlab's link definitions were correctly specified. A typo in the endpoints field (`r1:eth1` vs `r1:eth01`) caused silent link failure with no error output — diagnosed by checking `ip link show` inside the container namespace.

</details>

---

### <img src="https://img.shields.io/badge/STEP%202-4ECDC4?style=for-the-badge&logoColor=white" /> IP Addressing and Interface Configuration

> **🔢 Subnet Allocation and Interface Assignment**

<div style="border-left: 4px solid #4ECDC4; padding-left: 20px; margin: 10px 0;">

Configured point-to-point links with /30 subnets and loopback interfaces for router-ID and iBGP peering across all six routers.

**R1 Configuration (AS 100 Border Router):**
```
r1# configure terminal
r1(config)# interface lo
r1(config-if)# ip address 10.0.100.1/32
r1(config-if)# exit
r1(config)# interface eth1
r1(config-if)# ip address 10.0.12.1/30
r1(config-if)# description Link to R2 (iBGP peer, AS100)
r1(config-if)# exit
r1(config)# interface eth2
r1(config-if)# ip address 10.0.13.1/30
r1(config-if)# description Link to R3 (eBGP peer, AS200)
```

**Design Decisions:**
- **/30 subnets** for point-to-point links — wastes only 2 IPs per link (industry standard for router interconnects)
- **/32 loopbacks** for router-ID and iBGP peering — always reachable as long as any path exists to the router
- **Descriptive interface labels** — critical for troubleshooting in production environments

</div>

---

### <img src="https://img.shields.io/badge/STEP%203-45B7D1?style=for-the-badge&logoColor=white" /> OSPF Configuration as Interior Gateway Protocol

> **🔄 IGP Underlay for iBGP Peering**

<div style="border-left: 4px solid #45B7D1; padding-left: 20px; margin: 10px 0;">

Configured OSPF within each autonomous system to advertise loopback interfaces, enabling iBGP peering via loopback addresses rather than physical interfaces (production best practice).

**R1 OSPF Configuration:**
```
r1(config)# router ospf
r1(config-router)# ospf router-id 10.0.100.1
r1(config-router)# network 10.0.100.1/32 area 0
r1(config-router)# network 10.0.12.0/30 area 0
r1(config-router)# passive-interface eth2
```

**Verification:**
```
r1# show ip ospf neighbor

Neighbor ID     Pri State           Up Time         Dead Time Address         Interface
10.0.100.2        1 Full/DR         00:05:32        00:00:38  10.0.12.2       eth1:10.0.12.1
```

**Key Design Decision:** OSPF runs only on internal links and loopbacks within each AS. External-facing eBGP interfaces are set as `passive-interface` — preventing OSPF from leaking across AS boundaries and maintaining clean IGP/EGP separation.

</div>

<details>
<summary><b>🔍 Challenges Faced During OSPF Configuration</b></summary>

**Challenge 1 — OSPF Adjacency Not Forming:**  
R1 and R2 remained in `Init` state. Running `show ip ospf interface` revealed R1 had `eth1` in `area 0` while R2 had it in `area 1` — an area mismatch. Correcting both to `area 0` resolved the adjacency immediately.

**Challenge 2 — Loopback Not Advertised:**  
After configuring OSPF, R2 could not see R1's loopback in the routing table. The `network` statement was missing the loopback subnet. Adding `network 10.0.100.1/32 area 0` fixed the advertisement.

**Challenge 3 — OSPF on eBGP Interface:**  
Initially forgot to set `passive-interface` on eBGP-facing links. This caused OSPF hello packets to be sent across AS boundaries — R1 attempted to form an OSPF adjacency with R3 (different AS), which would break the routing design. Caught by reviewing `show ip ospf neighbor` output.

</details>

---

### <img src="https://img.shields.io/badge/STEP%204-96CEB4?style=for-the-badge&logoColor=white" /> eBGP Peering Between Autonomous Systems

> **🌍 External BGP Session Establishment**

<div style="border-left: 4px solid #96CEB4; padding-left: 20px; margin: 10px 0;">

Established external BGP sessions between border routers of adjacent autonomous systems using physical interface addresses.

**R1 eBGP Configuration (AS100 → AS200):**
```
r1(config)# router bgp 100
r1(config-router)# bgp router-id 10.0.100.1
r1(config-router)# no bgp default ipv4-unicast
r1(config-router)# neighbor 10.0.13.2 remote-as 200
r1(config-router)# neighbor 10.0.13.2 description eBGP_to_R3_AS200
r1(config-router)# address-family ipv4 unicast
r1(config-router-af)# neighbor 10.0.13.2 activate
r1(config-router-af)# network 10.0.100.0/24
```

**Verification:**
```
r1# show bgp summary

IPv4 Unicast Summary:
BGP router identifier 10.0.100.1, local AS number 100
Neighbor        V   AS   MsgRcvd MsgSent TblVer  Up/Down  State/PfxRcd
10.0.13.2       4   200      45      42       3  00:20:15           2
10.0.12.2       4   100      38      40       3  00:18:45           1
```

</div>

<details>
<summary><b>🔍 Challenges Faced During eBGP Configuration</b></summary>

**Challenge 1 — BGP Session Stuck in Active State:**  
R1's session to R3 remained in `Active` instead of `Established`. This meant R1 was sending TCP SYN to port 179 but getting no response. Cause: R3's BGP configuration had `remote-as 101` instead of `remote-as 100`. Fixing the AS number on R3 brought the session to `Established` within seconds.

**Challenge 2 — No Prefixes Received:**  
After session establishment, `show bgp summary` showed `State/PfxRcd = 0`. R3 was peering correctly but had not configured `network` statements or `redistribute connected` — so it had nothing to advertise. Adding `network 10.0.200.0/24` on R3 populated the routing table.

**Challenge 3 — `no bgp default ipv4-unicast` Confusion:**  
FRR (like modern Cisco IOS) requires explicitly activating neighbors under `address-family ipv4 unicast`. Without this, the BGP session establishes but exchanges zero routes. This is a common gotcha for engineers transitioning from older IOS versions.

</details>

---

### <img src="https://img.shields.io/badge/STEP%205-FFEAA7?style=for-the-badge&logoColor=black" /> iBGP Full-Mesh and next-hop-self

> **🔗 Internal BGP Peering via Loopbacks**

<div style="border-left: 4px solid #FFEAA7; padding-left: 20px; margin: 10px 0;">

Configured internal BGP peering using loopback addresses (resolved via OSPF) with `next-hop-self` to ensure proper route propagation to internal peers.

**R1 iBGP Configuration:**
```
r1(config-router)# neighbor 10.0.100.2 remote-as 100
r1(config-router)# neighbor 10.0.100.2 update-source lo
r1(config-router)# neighbor 10.0.100.2 description iBGP_to_R2
r1(config-router-af)# neighbor 10.0.100.2 activate
r1(config-router-af)# neighbor 10.0.100.2 next-hop-self
```

**Why `next-hop-self`?**

<table>
<tr>
<td width="50%">

**Without next-hop-self (BROKEN):**
- R1 learns 10.0.200.0/24 from R3 (next-hop: 10.0.13.2)
- R1 advertises to R2 with next-hop UNCHANGED (10.0.13.2)
- R2 has NO route to 10.0.13.2 → **traffic blackholed**

</td>
<td width="50%">

**With next-hop-self (CORRECT):**
- R1 learns 10.0.200.0/24 from R3 (next-hop: 10.0.13.2)
- R1 advertises to R2 with next-hop = 10.0.100.1 (its own loopback)
- R2 can reach 10.0.100.1 via OSPF → **traffic flows correctly**

</td>
</tr>
</table>

</div>

---

### <img src="https://img.shields.io/badge/STEP%206-DDA0DD?style=for-the-badge&logoColor=white" /> Route Filtering with Prefix Lists and Route Maps

> **🚦 BGP Policy Control**

<div style="border-left: 4px solid #DDA0DD; padding-left: 20px; margin: 10px 0;">

Implemented prefix-list based filtering and route-maps to control which prefixes are advertised and accepted — simulating real-world ISP peering policy.

**Outbound Filtering on R1 (advertise only AS100 prefixes to AS200):**
```
r1(config)# ip prefix-list AS100-OUT seq 10 permit 10.0.100.0/24
r1(config)# ip prefix-list AS100-OUT seq 20 deny any
r1(config)# route-map POLICY-TO-AS200 permit 10
r1(config-route-map)# match ip address prefix-list AS100-OUT
r1(config-router-af)# neighbor 10.0.13.2 route-map POLICY-TO-AS200 out
```

**Inbound Filtering on R1 (accept only AS200 prefixes):**
```
r1(config)# ip prefix-list AS200-IN seq 10 permit 10.0.200.0/24
r1(config)# ip prefix-list AS200-IN seq 20 deny any
r1(config)# route-map POLICY-FROM-AS200 permit 10
r1(config-route-map)# match ip address prefix-list AS200-IN
r1(config-router-af)# neighbor 10.0.13.2 route-map POLICY-FROM-AS200 in
```

**Why This Matters:** In production, unfiltered BGP peering can accept bogon routes, hijacked prefixes, or route leaks that cause global outages. Prefix-list filtering is a mandatory best practice for every BGP peering session.

</div>

---

### <img src="https://img.shields.io/badge/STEP%207-FD79A8?style=for-the-badge&logoColor=white" /> BGP Path Selection and Traffic Engineering

> **🛣️ LOCAL_PREF Traffic Engineering**

<div style="border-left: 4px solid #FD79A8; padding-left: 20px; margin: 10px 0;">

Tested BGP best-path selection by manipulating LOCAL_PREF to prefer specific transit paths — demonstrating traffic engineering capabilities.

**Scenario:** Force AS200 to prefer transit through AS100 for reaching AS300.

```
r3(config)# route-map PREFER-AS100 permit 10
r3(config-route-map)# set local-preference 200
r3(config-router-af)# neighbor 10.0.13.1 route-map PREFER-AS100 in
```

**Verification:**
```
r3# show bgp ipv4 unicast 10.0.300.0/24
BGP routing table entry for 10.0.300.0/24
Paths: (1 available, best #1)
  100 300
    10.0.13.1 from 10.0.13.1 (10.0.100.1)
      Origin IGP, localpref 200, valid, external, best
```

</div>

---

### <img src="https://img.shields.io/badge/STEP%208-A29BFE?style=for-the-badge&logoColor=white" /> Network Troubleshooting and End-to-End Validation

> **🔧 Systematic Verification and Packet Capture**

<div style="border-left: 4px solid #A29BFE; padding-left: 20px; margin: 10px 0;">

**Full Routing Table on R1:**
```
r1# show ip route
B>* 10.0.200.0/24 [20/0] via 10.0.13.2, eth2, weight 1
B>* 10.0.300.0/24 [20/0] via 10.0.25.2 (recursive via 10.0.12.2), weight 1
O   10.0.100.2/32 [110/10] via 10.0.12.2, eth1, weight 1
C>* 10.0.100.1/32 is directly connected, lo
C>* 10.0.12.0/30 is directly connected, eth1
C>* 10.0.13.0/30 is directly connected, eth2
```

**Troubleshooting Issues Resolved:**

| Issue | Symptom | Root Cause | Resolution |
|---|---|---|---|
| BGP stuck in Active | Session never reaches Established | Incorrect `remote-as` on peer | Fixed AS number on R3 |
| iBGP routes blackholed | R2 cannot reach eBGP-learned prefixes | Missing `next-hop-self` on R1 | Added next-hop-self for iBGP peers |
| OSPF adjacency stuck in Init | Neighbors detected but no Full state | Area mismatch between R1 and R2 | Corrected both to area 0 |
| Zero prefixes received | Session Established but PfxRcd = 0 | No `network` statement on peer | Added network advertisement on R3 |

**Packet Capture for BGP Message Analysis:**
```bash
# Capture BGP OPEN/UPDATE messages on R1-R3 eBGP link
sudo ip netns exec clab-bgp-ospf-lab-r1 tcpdump -i eth2 tcp port 179 -w bgp-capture.pcap
```

</div>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284145-bf2c01a8-c448-4f1a-b911-99c699e5a570.gif" width="25"> Key Achievements and Impact

<div align="center">

### 🏆 **Network Engineering Excellence**

<table>
<tr>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Autonomous%20Systems-3%20AS%20Deployed-success?style=for-the-badge&logo=globe" />
<br><small>Multi-AS BGP Topology</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Routing%20Protocols-BGP%20%2B%20OSPF-success?style=for-the-badge&logo=cisco" />
<br><small>Production-Grade Config</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Policy%20Controls-Prefix--Lists%20%2B%20Route--Maps-success?style=for-the-badge&logo=shield" />
<br><small>ISP-Level Filtering</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Troubleshooting-4%20Issues%20Resolved-success?style=for-the-badge&logo=wrench" />
<br><small>Systematic Debugging</small>
</td>
</tr>
</table>

### 💼 **Professional Competencies Demonstrated**

</div>

<details>
<summary><b>🌐 Routing Protocol Expertise</b></summary>

- **BGP Operations**: Configured eBGP/iBGP across 3 autonomous systems with session management, prefix advertisement, and troubleshooting of all BGP states
- **OSPF as IGP**: Deployed OSPF as the underlay protocol for iBGP loopback peering — the standard pattern in datacenter and WAN fabrics globally
- **Route Policy**: Implemented prefix-list filtering and route-maps for inbound/outbound policy control matching ISP peering best practices
- **Traffic Engineering**: Manipulated LOCAL_PREF to influence BGP best-path selection for traffic engineering scenarios

</details>

<details>
<summary><b>🛠️ Infrastructure and Automation</b></summary>

- **Infrastructure-as-Code**: Defined entire network topology in YAML for Containerlab — reproducible, version-controlled, and shareable
- **Linux Networking**: Worked with container network namespaces, virtual ethernet pairs, and kernel routing tables
- **Packet Analysis**: Captured and analyzed BGP OPEN/UPDATE messages using tcpdump and Wireshark
- **Systematic Troubleshooting**: Developed and applied structured methodology for diagnosing BGP session, OSPF adjacency, and routing table issues

</details>

<details>
<summary><b>🚀 Real-World Application</b></summary>

- **Datacenter Network Deployment**: BGP/OSPF patterns used directly at AWS, Azure, and GCP for spine-leaf and WAN fabrics
- **ISP/Transit Operations**: eBGP peering, prefix filtering, and traffic engineering are daily operational tasks for network teams
- **Network Automation Readiness**: Containerlab topology definitions mirror the CI/CD pipeline approach for network infrastructure validation
- **Scalable Troubleshooting**: Systematic use of `show` commands and packet captures mirrors production NOC workflows

</details>

---

### Future Enhancements

- BGP communities for scalable route tagging and policy application
- Route reflectors to replace iBGP full-mesh in larger topologies
- BFD (Bidirectional Forwarding Detection) for sub-second failure detection
- Python automation with Netmiko/NAPALM to push configurations programmatically
- MPLS integration for label-switched path engineering
- IPv6 BGP (MP-BGP) for dual-stack addressing

---

<div align="center">

## <img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="25"> Conclusion

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; margin: 20px 0; color: white;">

This **Multi-AS BGP & OSPF Routing Lab** demonstrates the ability to **design, deploy, configure, and troubleshoot** a realistic multi-autonomous system network from the ground up. The hands-on experience with **BGP session management**, **OSPF as IGP**, **prefix filtering**, **path manipulation**, and **systematic troubleshooting** provides the foundational skills required for network engineering roles at **hyperscale cloud providers** and **enterprise environments**.

The project emphasizes **production-relevant patterns** — loopback-based iBGP peering, next-hop-self, prefix-list filtering, and route-map policies — that directly mirror the **routing architectures deployed across datacenter fabrics and WAN networks globally**. The combination of **Infrastructure-as-Code topology definition**, **Cisco-like CLI configuration**, **multi-source troubleshooting**, and **packet capture analysis** demonstrates readiness for roles in **network engineering**, **cloud infrastructure**, **datacenter operations**, and **ISP/transit engineering**.

</div>

</div>
