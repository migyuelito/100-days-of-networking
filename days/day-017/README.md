<div align="center">
<a id="readme-top"></a>

# 💻 Day 017 — VLANs, Part 2

**A trunk between two switches, and router-on-a-stick on R1**

[![Day](https://img.shields.io/badge/Day-017_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-Trunks_%26_ROAS-049FD9?style=for-the-badge)
![Tasks](https://img.shields.io/badge/Tasks-6%2F6_Complete-2EA44F?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-13 | N/A | Jeremy's IT Lab, Free CCNA<br>Day 17 (VLANs, Part 2)<br>Day 17 Lab (VLANs, Part 2)<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Guided |

</div>

> 🎯 **Goal:** Learn how VLANs work across switches, and set up router-on-a-stick.

## 📋 What I Did

- [x] **Guided:** Followed the Day 17 lab in Packet Tracer to set up access ports, a trunk between SW1 and SW2, and router-on-a-stick on R1.

## 🗺️ Topology

<p align="center">
  <img src="evidence/017-topology.drawio.png" alt="Day 017 topology: SW1 has PC1 and PC2 (VLAN10) and PC3 and PC4 (VLAN30). SW2 has PC5 (VLAN20) and PC6 and PC7 (VLAN10). SW1 and SW2 connect with a trunk, and SW2 connects to R1 G0/0 with a second trunk.">
</p>

| VLAN | Subnet | Gateway (R1) | Hosts |
|:--|:--|:--|:--|
| 10 | 10.0.0.0/26 | G0/0.10 · 10.0.0.62 | PC1 .1, PC2 .2 (SW1) · PC7 .3, PC6 .4 (SW2) |
| 20 | 10.0.0.64/26 | G0/0.20 · 10.0.0.126 | PC5 .65 (SW2) |
| 30 | 10.0.0.128/26 | G0/0.30 · 10.0.0.190 | PC3 .129, PC4 .130 (SW1) |

| Link | Type | VLANs allowed | Native VLAN |
|:--|:--|:--|:--|
| SW1 G0/1 ↔ SW2 G0/1 | Trunk | 10, 30 | 999 |
| SW2 G0/2 ↔ R1 G0/0 | Trunk (router-on-a-stick) | 10, 20, 30 | 1 |

## ✅ Lab Tasks

> **Starting state:** 7 PCs, 2 switches, and 1 router. The PCs already have their IP addresses and default gateways.

- [x] [**Part 1**](#-part-1--access-ports) — Configure the switch interfaces connected to PCs as access ports in the correct VLAN
- [x] [**Part 2**](#-part-2--trunk-between-the-switches) — Trunk between the switches
  - [x] Configure the connection between SW1 and SW2 as a trunk, allowing only the necessary VLANs
  - [x] Configure an unused VLAN as the native VLAN (make sure all necessary VLANs exist on each switch)
- [x] [**Part 3**](#-part-3--router-on-a-stick) — Router-on-a-stick
  - [x] Configure the connection between SW2 and R1 using router on a stick
  - [x] Assign the last usable address of each subnet to R1's subinterfaces
- [x] [**Part 4**](#-part-4--check-work) — Test connectivity by pinging between PCs. All PCs should be able to reach each other

## 🔌 Part 1 — Access Ports

> [!NOTE]
> Accidentally skipped the VLAN assignment at first, so I created the VLANs on the switch, then assigned them to the interfaces.

```
SW1(config)# int range f0/1 - 4
SW1(config-if-range)# switchport mode access
SW1(config)# int range f0/1 - 2
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# int range f0/3 - 4
SW1(config-if-range)# switchport access vlan 30

SW2(config)# int range f0/1 - 3
SW2(config-if-range)# switchport mode access
SW2(config)# int f0/1
SW2(config-if)# switchport access vlan 20
SW2(config-if)# int range f0/2 - 3
SW2(config-if-range)# switchport access vlan 10
```

| SW1 VLANs | SW2 VLANs |
|:--:|:--:|
| <img src="evidence/SW1_vlans.png" width="400" alt="SW1 show vlan brief: Fa0/1 and Fa0/2 in VLAN 10, Fa0/3 and Fa0/4 in VLAN 30, VLAN 20 exists with no ports."> | <img src="evidence/SW2_vlans.png" width="400" alt="SW2 show vlan brief: Fa0/2 and Fa0/3 in VLAN 10, Fa0/1 in VLAN 20, VLAN 30 exists with no ports."> |

## 🔗 Part 2 — Trunk Between the Switches

💡 **My solution:** VLAN 20 only lives on SW2, so the SW1–SW2 trunk only needs 10 and 30. SW2's trunk to R1 carries all three. Native VLAN 999 on the SW1–SW2 trunk, on both ends.

```
SW1(config)# int g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,30
SW1(config-if)# switchport trunk native vlan 999
SW1(config)# vlan 10
SW1(config)# vlan 20
SW1(config)# vlan 30

SW2(config)# int g0/1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,30
SW2(config-if)# switchport trunk native vlan 999
SW2(config)# int g0/2
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
SW2(config)# vlan 10
SW2(config)# vlan 20
SW2(config)# vlan 30
```

| SW1 trunks | SW2 trunks |
|:--:|:--:|
| <img src="evidence/SW1_trunks.png" width="400" alt="SW1 show interface trunk: Gig0/1 trunking, 802.1q, native VLAN 999, allowed VLANs 10 and 30."> | <img src="evidence/SW2_trunks.png" width="400" alt="SW2 show interface trunk: Gig0/1 native VLAN 999 allowing 10 and 30; Gig0/2 native VLAN 1 allowing 10, 20, and 30."> |

## 🧭 Part 3 — Router-on-a-Stick

💡 **My solution:** One physical link to SW2, split into a subinterface per VLAN. Each subinterface tags its VLAN with `encapsulation dot1q` and takes the last usable address as the gateway.

```
R1(config)# int g0/0
R1(config-if)# no shutdown
R1(config-if)# int g0/0.10
R1(config-subif)# ip add 10.0.0.62 255.255.255.192

% Configuring IP routing on a LAN subinterface is only allowed if that
subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q,
or ISL vLAN.                                         ← the VLAN tag has to come first

R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip add 10.0.0.62 255.255.255.192
R1(config)# int g0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip add 10.0.0.126 255.255.255.192
R1(config)# int g0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip add 10.0.0.190 255.255.255.192
```

## ✅ Part 4 — Check Work

PC1 reached every other PC. Same-VLAN pings came back with **TTL=128**: they crossed the trunk without touching R1. Pings to VLANs 20 and 30 came back with **TTL=127**, routed by R1's subinterfaces.

| Same VLAN (10) | VLAN 20 | VLAN 30 |
|:--:|:--:|:--:|
| <img src="evidence/PC1_ping_VLAN10_test.png" width="270" alt="PC1 pings 10.0.0.2, 10.0.0.3, and 10.0.0.4: 4 of 4 each, TTL=128."> | <img src="evidence/PC1_ping_VLAN20_test.png" width="270" alt="PC1 pings 10.0.0.65: 3 of 4, TTL=127."> | <img src="evidence/PC1_ping_VLAN30_test.png" width="270" alt="PC1 pings 10.0.0.129 and 10.0.0.130: 3 of 4 each, TTL=127."> |

## 🧪 Tests

| Test | Expected | Actual | Evidence |
|:--|:--|:--|:--|
| T1 · PC1 pings PC2, PC7, PC6 | Replies, no router | ✅ 4 of 4, TTL=128 | [01](evidence/PC1_ping_VLAN10_test.png) |
| T2 · PC1 pings PC5 | Replies through R1 | ✅ 3 of 4, TTL=127 | [02](evidence/PC1_ping_VLAN20_test.png) |
| T3 · PC1 pings PC3, PC4 | Replies through R1 | ✅ 3 of 4, TTL=127 | [03](evidence/PC1_ping_VLAN30_test.png) |
| T4 · SW1–SW2 trunk | 10, 30; native 999 | ✅ Both ends match | [04](evidence/SW1_trunks.png) · [05](evidence/SW2_trunks.png) |

## 📁 Evidence

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [PC1_ping_VLAN10_test.png](evidence/PC1_ping_VLAN10_test.png) | PC1 pinging the rest of VLAN 10, across the trunk |
| 02 | [PC1_ping_VLAN20_test.png](evidence/PC1_ping_VLAN20_test.png) | PC1 pinging PC5 in VLAN 20 |
| 03 | [PC1_ping_VLAN30_test.png](evidence/PC1_ping_VLAN30_test.png) | PC1 pinging PC3 and PC4 in VLAN 30 |
| 04 | [SW1_trunks.png](evidence/SW1_trunks.png) | SW1's trunk: allowed VLANs and native VLAN |
| 05 | [SW2_trunks.png](evidence/SW2_trunks.png) | SW2's two trunks |
| 06 | [SW1_vlans.png](evidence/SW1_vlans.png) | SW1's VLANs and access ports |
| 07 | [SW2_vlans.png](evidence/SW2_vlans.png) | SW2's VLANs and access ports |

## 🧠 Key Takeaways

- **A trunk carries many VLANs over one link** by tagging each frame with its VLAN (802.1Q). That's how VLAN 10 spans both switches.
- **Only allow what's needed:** VLAN 20 has no ports on SW1, so the SW1–SW2 trunk leaves it out.
- **The native VLAN must match on both ends** of a trunk. An unused one, like 999, keeps untagged traffic out of real VLANs.
- **Router-on-a-stick replaces one router port per VLAN** (Day 16) with one link and a subinterface per VLAN.
- **`encapsulation dot1q` comes before the IP address** on a subinterface, or IOS rejects the address.
- **TTL tells you the path:** 128 means switched inside the VLAN, 127 means routed through R1.

## 📚 Command Cheat Sheet

| Command | Where | What it does |
|:--|:--|:--|
| `switchport mode access` | Interface config | Make the port an access port |
| `switchport access vlan <id>` | Interface config | Put the access port in a VLAN |
| `switchport mode trunk` | Interface config | Make the port a trunk |
| `switchport trunk allowed vlan 10,30` | Interface config | Limit which VLANs the trunk carries |
| `switchport trunk native vlan 999` | Interface config | Set the trunk's untagged (native) VLAN |
| `interface g0/0.10` | Global config | Create or enter a subinterface |
| `encapsulation dot1q 10` | Subinterface config | Tag the subinterface with a VLAN |
| `show interfaces trunk` | Privileged EXEC | List trunks, allowed VLANs, and native VLANs |
| `show vlan brief` | Privileged EXEC | List VLANs and their access ports |

<sub>The CLI output uses the short forms: `en`, `conf t`, `int`, `int range`, `ip add`, and `show vlan br`.</sub>

## 📝 Synopsis

***Day 17 of Jeremy's IT Lab labs.***

I'm doing these labs at a slower pace to help with memorization and to get a better feel for network layouts.

---

<div align="center">

⬅️ **Previous:** [Day 016 · VLANs, Part 1](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-016/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** [Day 018 · VLANs, Part 3](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-018/README.md) ➡️

**[⬆ Back to top](#readme-top)**

</div>
