<div align="center">
<a id="readme-top"></a>

# 💻 Day 018 — VLANs, Part 3

**Swapping router-on-a-stick for a multilayer switch with SVIs**

[![Day](https://img.shields.io/badge/Day-018_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-SVIs_%26_Layer_3_Switching-049FD9?style=for-the-badge)
![Tasks](https://img.shields.io/badge/Tasks-6%2F6_Complete-2EA44F?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-14 | 37 min | Jeremy's IT Lab, Free CCNA<br>Day 18 (VLANs, Part 3)<br>Day 18 Lab (VLANs, Part 3)<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Guided |

</div>

> 🎯 **Goal:** Move inter-VLAN routing from R1 to a multilayer switch, and give the network a way out to the Internet.

## 📋 What I Did

- [x] **Guided:** Followed the Day 18 lab in Packet Tracer to replace router-on-a-stick with SVIs on SW2, link SW2 to R1 over a point-to-point Layer 3 connection, and test pings between VLANs and to the Internet.

## 🗺️ Topology

<p align="center">
  <img src="evidence/018-topology.drawio.png" alt="Day 018 topology: SW1 has PC1 and PC2 (VLAN10) and PC3 and PC4 (VLAN30). Multilayer switch SW2 has PC5 (VLAN20) and PC6 and PC7 (VLAN10). SW1 and SW2 connect with a trunk. SW2 connects to R1 G0/0, and R1 connects to the Internet.">
</p>

| VLAN | Subnet | Gateway (SW2 SVI) | Hosts |
|:--|:--|:--|:--|
| 10 | 10.0.0.0/26 | Vlan10 · 10.0.0.62 | PC1 .1, PC2 .2 (SW1) · PC7 .3, PC6 .4 (SW2) |
| 20 | 10.0.0.64/26 | Vlan20 · 10.0.0.126 | PC5 .65 (SW2) |
| 30 | 10.0.0.128/26 | Vlan30 · 10.0.0.190 | PC3 .129, PC4 .130 (SW1) |

| Link | Subnet | Addresses |
|:--|:--|:--|
| SW2 G1/0/2 ↔ R1 G0/0 | 10.0.0.192/30 | SW2 .193 · R1 .194 |
| R1 G0/0/0 ↔ Internet | — | R1 1.1.1.2 |

## ✅ Lab Tasks

> **Starting state:** Everything is preconfigured from the end of Day 17's lab, except SW2 is now a multilayer switch. Hosts are in the correct VLANs, SW1 and SW2 are connected with a trunk, and R1 and SW2 are connected with router-on-a-stick.

- [x] [**Part 1**](#-part-1--point-to-point-layer-3-link) — Point-to-point Layer 3 link
  - [x] Replace the ROAS configuration on R1–SW2 with a point-to-point Layer 3 connection, using the IP addresses in the network diagram
  - [x] Configure a default route on SW2, with R1's G0/0 interface as the next hop
- [x] [**Part 2**](#-part-2--svis) — SVIs
  - [x] Configure SVIs on SW2, one for each VLAN
  - [x] Assign the last usable IP address of each subnet to the appropriate SVI
- [x] [**Part 3**](#-part-3--check-work) — Check work
  - [x] Test inter-VLAN connectivity by pinging between VLANs
  - [x] Test connectivity to the Internet by pinging 1.1.1.1 (routes are already configured on R1 and the Internet router)

## 🔌 Part 1 — Point-to-Point Layer 3 Link

### R1: remove router-on-a-stick

💡 **My solution:** Deleted the three subinterfaces, reset G0/0 to its defaults, then gave it a plain IP address on the new /30.

```
R1(config)# no int g0/0.10
R1(config)# no int g0/0.20
R1(config)# no int g0/0.30
R1(config)# default int g0/0
Interface GigabitEthernet0/0 set to default configuration
R1(config)# do show ip int br
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down
GigabitEthernet0/2     unassigned      YES NVRAM  administratively down down
GigabitEthernet0/0/0   1.1.1.2         YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
R1(config)# int g0/0
R1(config-if)# ip add 10.0.0.194 255.255.255.252
R1(config-if)# no shutdown
```

### SW2: routed port and default route

💡 **My solution:** Turned on routing, made the port facing R1 a routed port, addressed it, and pointed a default route at R1.

```
SW2(config)# ip routing                             ← lets the switch route between subnets
SW2(config)# int g1/0/2
SW2(config-if)# no switchport                      ← Layer 2 port becomes a routed port
SW2(config-if)# ip add 10.0.0.193 255.255.255.252
SW2(config-if)# no shutdown
SW2(config-if)# ip route 0.0.0.0 0.0.0.0 10.0.0.194   ← anything unknown goes to R1
```

## 🔖 Part 2 — SVIs

💡 **My solution:** One SVI per VLAN, each taking the gateway address the PCs already used, so no PC settings had to change.

```
SW2(config)# vlan 10
SW2(config-vlan)# int vlan 10
%LINK-5-CHANGED: Interface Vlan10, changed state to up
SW2(config-if)# ip add 10.0.0.62 255.255.255.192
SW2(config)# vlan 20
SW2(config-vlan)# int vlan 20
%LINK-5-CHANGED: Interface Vlan20, changed state to up
SW2(config-if)# ip add 10.0.0.126 255.255.255.192
SW2(config)# vlan 30
SW2(config-vlan)# int vlan 30
%LINK-5-CHANGED: Interface Vlan30, changed state to up
SW2(config-if)# ip add 10.0.0.190 255.255.255.192
```

## ✅ Part 3 — Check Work

### Between VLANs

Same-VLAN pings came back with **TTL=128** (switched). Pings to other VLANs came back with **TTL=127**, routed once by SW2's SVIs instead of R1.

| From VLAN 10 (PC1) | From VLAN 20 (PC5) | From VLAN 30 (PC3) |
|:--:|:--:|:--:|
| <img src="evidence/VLAN10_pings.png" width="270" alt="PC1 pings 10.0.0.3 (TTL=128), 10.0.0.65 and 10.0.0.130 (TTL=127), 4 of 4 each."> | <img src="evidence/VLAN20_pings.png" width="270" alt="PC5 pings 10.0.0.2 (3 of 4) and 10.0.0.129 (4 of 4), TTL=127."> | <img src="evidence/VLAN30_pings.png" width="270" alt="PC3 pings 10.0.0.130 (TTL=128), 10.0.0.2 and 10.0.0.65 (TTL=127), 4 of 4 each."> |

### To the Internet

PC4 reached 1.1.1.1: 3 of 4 on the first ping, then 4 of 4. **TTL=253** means two routing hops on the way back: R1, then SW2.

<p align="center">
  <img src="evidence/PC4_default_route_ping.png" width="520" alt="PC4 pings 1.1.1.1: 3 of 4 on the first try, 4 of 4 on the second, TTL=253.">
</p>

<p align="center">
  <img src="evidence/PC4_default_route.gif" width="620" alt="Packet Tracer simulation of PC4's ping following SW2's default route to R1 and out to the Internet.">
</p>

## 🧪 Tests

| Test | Expected | Actual | Evidence |
|:--|:--|:--|:--|
| T1 · Pings within a VLAN | Replies, no routing | ✅ TTL=128 | [01](evidence/VLAN10_pings.png) · [03](evidence/VLAN30_pings.png) |
| T2 · Pings between VLANs | Routed by SW2 | ✅ TTL=127, all VLANs | [01](evidence/VLAN10_pings.png) · [02](evidence/VLAN20_pings.png) · [03](evidence/VLAN30_pings.png) |
| T3 · PC4 pings 1.1.1.1 | Out via the default route | ✅ 4 of 4, TTL=253 | [04](evidence/PC4_default_route_ping.png) · [05](evidence/PC4_default_route.gif) |

## 📁 Evidence

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [VLAN10_pings.png](evidence/VLAN10_pings.png) | PC1 (VLAN 10) pinging VLANs 10, 20, and 30 |
| 02 | [VLAN20_pings.png](evidence/VLAN20_pings.png) | PC5 (VLAN 20) pinging VLANs 10 and 30 |
| 03 | [VLAN30_pings.png](evidence/VLAN30_pings.png) | PC3 (VLAN 30) pinging VLANs 30, 10, and 20 |
| 04 | [PC4_default_route_ping.png](evidence/PC4_default_route_ping.png) | PC4 pinging 1.1.1.1 |
| 05 | [PC4_default_route.gif](evidence/PC4_default_route.gif) | PC4's ping following the default route out |

## 🧠 Key Takeaways

- **An SVI is a virtual router interface for a VLAN:** a multilayer switch with SVIs routes between VLANs itself, so traffic no longer has to go up to R1 and back.
- **`ip routing` comes first:** without it, a multilayer switch only switches.
- **`no switchport` turns a switch port into a routed port** that takes an IP address, like a router interface.
- **A default route covers everything else:** SW2 knows its own VLANs, and `0.0.0.0/0` sends everything it doesn't know to R1.
- **Reusing the gateway addresses** on the SVIs meant the PCs never noticed the change.
- **TTL counts the routing hops:** 127 between VLANs (SW2), 253 back from the Internet (R1, then SW2).

## 📚 Command Cheat Sheet

| Command | Where | What it does |
|:--|:--|:--|
| `no interface g0/0.10` | Global config | Delete a subinterface |
| `default interface g0/0` | Global config | Reset an interface to its default config |
| `ip routing` | Global config | Turn on routing on a multilayer switch |
| `no switchport` | Interface config | Make a switch port a routed port |
| `interface vlan 10` | Global config | Create or enter the SVI for a VLAN |
| `ip route 0.0.0.0 0.0.0.0 <next-hop>` | Global config | Add a default route |

<sub>The CLI output uses the short forms: `conf t`, `int`, `ip add`, and `show ip int br`.</sub>

## 📝 Synopsis

***Day 18 of Jeremy's IT Lab labs.***

---

<div align="center">

⬅️ **Previous:** [Day 017 · VLANs, Part 2](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-017/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** [Day 019 · Spanning Tree Protocol, Part 1](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-019/README.md) ➡️

**[⬆ Back to top](#readme-top)**

</div>
