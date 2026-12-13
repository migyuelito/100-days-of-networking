<div align="center">
<a id="readme-top"></a>

# 💻 Day 016 — VLANs, Part 1

**Three VLANs on one switch, each with its own router interface**

[![Day](https://img.shields.io/badge/Day-016_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-VLANs-049FD9?style=for-the-badge)
![Tasks](https://img.shields.io/badge/Tasks-9%2F9_Complete-2EA44F?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-12 | 47 min | Jeremy's IT Lab, Free CCNA<br>Day 16 (VLANs, Part 1)<br>Day 16 Lab (VLANs, Part 1)<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Guided |

</div>

> 🎯 **Goal:** Learn how VLANs work.

## 📋 What I Did

- [x] **Guided:** Followed the Day 16 lab in Packet Tracer to address the PCs and R1, put SW1's ports into three VLANs, and test pings and broadcasts.

## 🗺️ Topology

<p align="center">
  <img src="evidence/016-topology.drawio.png" alt="Day 016 topology: SW1 with PC1 and PC2 (VLAN10, Engineering, 10.0.0.0/26) on F3/1 and F4/1, PC3 and PC4 (VLAN20, HR, 10.0.0.64/26) on F5/1 and F6/1, and PC5 and PC6 (VLAN30, Sales, 10.0.0.128/26) on F7/1 and F8/1. R1 connects to SW1 with three links: G0/0 to G0/1, G0/1 to G1/1, and G0/2 to G2/1.">
</p>

## ✅ Lab Tasks

- [x] [**Part 1**](#-part-1--ip-addresses-and-netmasks) — Configure IP addresses and netmasks
  - [x] Configure the correct IP address/subnet mask on each PC
  - [x] Set the gateway address as the LAST USABLE address of the subnet
- [x] [**Part 2**](#-part-2--connections) — Configure connections
  - [x] Make three connections between R1 and SW1
  - [x] Configure one interface on R1 for each VLAN
  - [x] Make sure the IP addresses are the gateway address you configured on the PCs
- [x] [**Part 3**](#-part-3--vlans) — Configure VLANs
  - [x] Configure SW1's interfaces in the proper VLANs (remember the interfaces that connect to R1!)
  - [x] Name the VLANs (Engineering, HR, Sales)
- [x] [**Part 4**](#-part-4--check-work) — Check work
  - [x] Ping between the PCs to check connectivity
  - [x] Send a broadcast ping from a PC (ping the subnet broadcast address), and see which PCs receive the broadcast (use Packet Tracer's Simulation mode)

## 🧮 Part 1 — IP Addresses and Netmasks

💡 **My solution:** Split 10.0.0.0 into three /26 subnets, one per VLAN, and gave each PC an address, mask, and gateway (the last usable address).

**Hosts**

| Host | Address | Default gateway | SW1 port | VLAN |
|:--|:--|:--|:--|:--|
| PC1 | 10.0.0.1 | 10.0.0.62 | F3/1 | 10 · Engineering |
| PC2 | 10.0.0.2 | 10.0.0.62 | F4/1 | 10 · Engineering |
| PC3 | 10.0.0.65 | 10.0.0.126 | F5/1 | 20 · HR |
| PC4 | 10.0.0.66 | 10.0.0.126 | F6/1 | 20 · HR |
| PC5 | 10.0.0.129 | 10.0.0.190 | F7/1 | 30 · Sales |
| PC6 | 10.0.0.130 | 10.0.0.190 | F8/1 | 30 · Sales |

Every subnet is a /26 (255.255.255.192), and each gateway is its subnet's last usable address.

## 🔌 Part 2 — Connections

💡 **My solution:** Three cables between R1 and SW1, one per VLAN, then each R1 interface got the gateway address of its VLAN.

<p align="center">
  <img src="evidence/R1_to_SW1_links.drawio.png" alt="R1 to SW1 links: R1 G0/0 to SW1 G0/1, R1 G0/1 to SW1 G1/1, R1 G0/2 to SW1 G2/1.">
</p>

> 💻 **R1 CLI Interface Configuration**
```
R1> en
R1# conf t
R1(config)# int g0/0
R1(config-if)# ip add 10.0.0.62 255.255.255.192
R1(config-if)# no shutdown
R1(config-if)# int g0/1
R1(config-if)# ip add 10.0.0.126 255.255.255.192
R1(config-if)# no shut
R1(config-if)# int g0/2
R1(config-if)# ip add 10.0.0.190 255.255.255.192
R1(config-if)# no shut
```

**R1**, one interface per VLAN:

| Interface | Address | Mask | SW1 port | VLAN |
|:--|:--|:--|:--|:--|
| G0/0 | 10.0.0.62 | 255.255.255.192 | G0/1 | 10 · Engineering |
| G0/1 | 10.0.0.126 | 255.255.255.192 | G1/1 | 20 · HR |
| G0/2 | 10.0.0.190 | 255.255.255.192 | G2/1 | 30 · Sales |

## 🔖 Part 3 — VLANs

💡 **My solution:** Each VLAN gets its PC ports plus the SW1 port that leads to its R1 interface. Then each VLAN gets its name.

> 💻 **SW1 CLI Interface Configuration**
```
SW1> en
SW1# conf t
SW1(config)# int g0/1
SW1(config-if)# switchport access vlan 10
% Access VLAN does not exist. Creating vlan 10       ← assigning a port creates the VLAN
SW1(config-if)# int range f3/1, f4/1
SW1(config-if-range)# switchport access vlan 10

SW1(config-if-range)# int g1/1
SW1(config-if)# switchport access vlan 20
% Access VLAN does not exist. Creating vlan 20
SW1(config-if)# int range f5/1, f6/1
SW1(config-if-range)# switchport access vlan 20

SW1(config-if-range)# int g2/1
SW1(config-if)# switchport access vlan 30
% Access VLAN does not exist. Creating vlan 30
SW1(config-if)# int range f7/1, f8/1
SW1(config-if-range)# switchport access vlan 30
```

> 💻 **SW1 CLI VLAN Configuration**

```
SW1(config)# vlan 10
SW1(config-vlan)# name Engineering
SW1(config)# vlan 20
SW1(config-vlan)# name HR
SW1(config)# vlan 30
SW1(config-vlan)# name Sales
```

## ✅ Part 4 — Check Work

### Pings between VLANs

PC1 reached every PC in the other two VLANs, through R1. Every reply shows **TTL=127**, one router hop.

<p align="center">
  <img src="evidence/ping_tests.png" width="560" alt="PC1's Command Prompt: pings to 10.0.0.130, 10.0.0.65, 10.0.0.129, and 10.0.0.66 each get 3 of 4 replies with TTL=127.">
</p>

### Broadcast pings

A ping to each subnet's broadcast address in Simulation mode. Each broadcast reaches only its own VLAN: the other PC there, and R1's interface for that VLAN. The other VLANs never see it.

| VLAN 10 · Engineering | VLAN 20 · HR | VLAN 30 · Sales |
|:--:|:--:|:--:|
| ![VLAN 10 broadcast](evidence/VLAN10_broadcast.gif) | ![VLAN 20 broadcast](evidence/VLAN20_broadcast.gif) | ![VLAN 30 broadcast](evidence/VLAN30_broadcast.gif) |

## 🧪 Tests

🛜 **Packet Tracer Tests**

| Test | Expected | Actual | Evidence |
|:--|:--|:--|:--|
| T1 · PC1 pings PC3–PC6 | Replies through R1 | ✅ 3 of 4 each, TTL=127 | [01](evidence/ping_tests.png) |
| T2 · VLAN 10 broadcast | Stays in VLAN 10 | ✅ PC2 and R1 G0/0 only | [02](evidence/VLAN10_broadcast.gif) |
| T3 · VLAN 20 broadcast | Stays in VLAN 20 | ✅ PC4 and R1 G0/1 only | [03](evidence/VLAN20_broadcast.gif) |
| T4 · VLAN 30 broadcast | Stays in VLAN 30 | ✅ PC6 and R1 G0/2 only | [04](evidence/VLAN30_broadcast.gif) |


## 📁 Evidence

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [ping_tests.png](evidence/ping_tests.png) | PC1 pinging the PCs in VLANs 20 and 30 |
| 02 | [VLAN10_broadcast.gif](evidence/VLAN10_broadcast.gif) | A broadcast ping in VLAN 10 |
| 03 | [VLAN20_broadcast.gif](evidence/VLAN20_broadcast.gif) | A broadcast ping in VLAN 20 |
| 04 | [VLAN30_broadcast.gif](evidence/VLAN30_broadcast.gif) | A broadcast ping in VLAN 30 |
| 05 | [R1_to_SW1_links.drawio.png](evidence/R1_to_SW1_links.drawio.png) | Which R1 port connects to which SW1 port |


📝 **Documentation**

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [R1-running-config.txt](evidence/R1_running_config.txt) | R1's running config after the lab |
| 02 | [SW1-running-config.txt](evidence/SW1_running_config.txt) | SW1's running config after the lab |

## 🧠 Key Takeaways

- **A VLAN is its own broadcast domain:** one switch, three separate LANs. A broadcast never crosses into another VLAN.
- **Traffic between VLANs needs a router:** PC1's pings to the other VLANs went through R1, which is why the replies show TTL=127.
- **The router's link counts as a VLAN member too:** each SW1 port facing R1 went into the same VLAN as the PCs that use that gateway.
- **`switchport access vlan` creates a missing VLAN on its own;** naming it is a separate step in VLAN config mode.
- **One router port per VLAN doesn't scale:** three VLANs already used three cables between R1 and SW1.

## 📚 Command Cheat Sheet

| Command | Where | What it does |
|:--|:--|:--|
| `interface range f3/1, f4/1` | Global config | Configure several interfaces at once |
| `switchport access vlan <id>` | Interface config | Put an access port in a VLAN, creating it if needed |
| `vlan <id>` | Global config | Enter VLAN config mode |
| `name <name>` | VLAN config | Name the VLAN |
| `ip address <ip> <mask>` | Interface config | Set the router interface's address |
| `no shutdown` | Interface config | Enable the interface |

<sub>The CLI output uses the short forms: `en`, `conf t`, `int`, `int range`, `ip add`, and `no shut`.</sub>

## 📝 Synopsis

***Day 16 of Jeremy's IT Lab labs.***

First VLAN lab: three departments on one switch, kept apart by VLANs and joined through R1.

---

<div align="center">

⬅️ **Previous:** [Day 015 · Subnetting, Part 3 (VLSM)](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-015/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** [Day 017 · VLANs, Part 2](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-017/README.md) ➡️

**[⬆ Back to top](#readme-top)**

</div>
