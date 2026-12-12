<div align="center">
<a id="readme-top"></a>

# 💻 Day 015 — Subnetting, Part 3 (VLSM)

**Carving one /24 into right-sized subnets for four LANs and a point-to-point link**

[![Day](https://img.shields.io/badge/Day-015_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-VLSM-049FD9?style=for-the-badge)
![Lab](https://img.shields.io/badge/Lab-Complete-2EA44F?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-11 | 38 min | Jeremy's IT Lab, Free CCNA<br>Day 15 (Subnetting, Part 3: VLSM)<br>Day 15 Lab (Subnetting: VLSM)<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Guided |

</div>

> 🎯 **Goal:** Split 192.168.5.0/24 into subnets sized for each LAN, then address and route the network so every PC can reach every other.

## 📋 What I Did

- [x] **Guided:** Followed the Day 15 lab in Packet Tracer to assign subnets to the network, address R1 and R2, and add static routes.

## 🗺️ Topology

<p align="center">
  <img src="evidence/015-topology.drawio.png" alt="Day 015 topology: R1 serves LAN1 (192.168.5.128/26, PC1) on G0/0 and LAN2 (192.168.5.0/25, PC2) on G0/1. R2 serves LAN3 (192.168.5.192/27, PC3) on G0/0 and LAN4 (192.168.5.224/28, PC4) on G0/1. R1 and R2 connect on G0/0/0 through 192.168.5.244/30.">
</p>

**Subnet plan**, largest LAN first:

| Subnet | Network | Mask | Serves | Usable | Gateway (last usable) |
|:--|:--|:--|:--|:--:|:--|
| 1 | 192.168.5.0/25 | 255.255.255.128 | LAN2 · 64 hosts | 126 | 192.168.5.126 (R1 G0/1) |
| 2 | 192.168.5.128/26 | 255.255.255.192 | LAN1 · 45 hosts | 62 | 192.168.5.190 (R1 G0/0) |
| 3 | 192.168.5.192/27 | 255.255.255.224 | LAN3 · 14 hosts | 30 | 192.168.5.222 (R2 G0/0) |
| 4 | 192.168.5.224/28 | 255.255.255.240 | LAN4 · 9 hosts | 14 | 192.168.5.238 (R2 G0/1) |
| 5 | 192.168.5.244/30 | 255.255.255.252 | R1 ↔ R2 | 2 | R1 .245 · R2 .246 |

**Hosts**

| Host | Address | Mask | Default gateway |
|:--|:--|:--|:--|
| PC1 | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 |
| PC2 | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 |
| PC3 | 192.168.5.193 | 255.255.255.224 | 192.168.5.222 |
| PC4 | 192.168.5.225 | 255.255.255.240 | 192.168.5.238 |

## 🔌 Part 1 — Address the Routers

### R1

```
R1> en
R1# conf t
R1(config)# int g0/0
R1(config-if)# ip add 192.168.5.190 255.255.255.192
R1(config-if)# no shut
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
R1(config-if)# int g0/1
R1(config-if)# ip add 192.168.5.126 255.255.255.128
R1(config-if)# no shut
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
R1(config-if)# int g0/0/0
R1(config-if)# ip add 192.168.5.245 255.255.255.252
R1(config-if)# no shut
%LINK-5-CHANGED: Interface GigabitEthernet0/0/0, changed state to down    ← R2's end wasn't up yet
```

### R2

> [!NOTE]
> Made a mistake by assigning the wrong IP address to int g0/0 (PC3's address, .193, instead of the gateway, .222). I then made one more mistake: I spotted the error while in g0/1 and used `no` there, which removed g0/1's address instead. I went back, fully corrected both, and checked along the way that everything was configured correctly.

```
R2(config)# int g0/0
R2(config-if)# ip add 192.168.5.193 255.255.255.224          ← wrong: that's PC3's address
R2(config-if)# no shut
R2(config-if)# int g0/1
R2(config-if)# ip add 192.168.5.238 255.255.255.240
R2(config-if)# no shut
R2(config-if)# no ip add 192.168.5.193 255.255.255.224       ← still in g0/1, so g0/1 lost its address
R2(config-if)# ip add 192.168.5.222 255.255.255.224
% 192.168.5.192 overlaps with GigabitEthernet0/0              ← g0/0 already owns that subnet
R2(config-if)# do show ip int br
GigabitEthernet0/0     192.168.5.193   YES manual up                    up
GigabitEthernet0/1     unassigned      YES manual up                    up
...
R2(config-if)# int g0/1
R2(config-if)# ip add 192.168.5.238 255.255.255.240
R2(config-if)# int g0/0
R2(config-if)# no ip add 192.168.5.193 255.255.255.224
R2(config-if)# ip add 192.168.5.222 255.255.255.224
R2(config-if)# int g0/0/0
R2(config-if)# ip add 192.168.5.246 255.255.255.252
R2(config-if)# no shut
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/0, changed state to up
R2(config-if)# do show ip int br
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.5.222   YES manual up                    up
GigabitEthernet0/1     192.168.5.238   YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
GigabitEthernet0/0/0   192.168.5.246   YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
```

> [!TIP]
> IOS refuses an address that overlaps a subnet another interface already uses. That error is what exposed the first mistake.

## 🧭 Part 2 — Static Routes

Each router needs a route to the two LANs on the other router, via the other end of the /30.

> [!NOTE]
> Initially set the route to the IP of a host instead of the network, because of how I had the addresses written down. IOS rejected it.

```
R1(config)# ip route 192.168.5.193 255.255.255.224 192.168.5.246
%Inconsistent address and mask                                  ← .193 is a host, not the network
R1(config)# ip route 192.168.5.192 255.255.255.224 192.168.5.246
R1(config)# ip route 192.168.5.224 255.255.255.240 192.168.5.246

R2(config)# ip route 192.168.5.0 255.255.255.128 192.168.5.245
R2(config)# ip route 192.168.5.128 255.255.255.192 192.168.5.245
```

📄 **Evidence:** running configs for [R1](evidence/R1-running-config.txt) and [R2](evidence/R2-running-config.txt)

## 🧪 Tests

| Test | Expected | Actual | Evidence |
|:--|:--|:--|:--|
| T1 · PC1 pings PC3 | Replies | ❌ PC3 had no address | [01](evidence/failed-ping.png) |
| T2 · PC1 pings PC2 | Replies through R1 | ✅ 3 of 4, TTL=127 | [02](evidence/ping-tests.png) |
| T3 · PC1 pings PC3, fixed | Replies through R1 and R2 | ✅ 3 of 4, TTL=126 | [02](evidence/ping-tests.png) |
| T4 · PC1 pings 192.168.5.255 (typo) | No reply | ❌ R1: Destination host unreachable | [02](evidence/ping-tests.png) |
| T5 · PC1 pings PC4 | Replies through R1 and R2 | ✅ 3 of 4, TTL=126 | [02](evidence/ping-tests.png) |
| T6 · Routes saved | 2 on each router | ✅ In both running configs | [03](evidence/R1-running-config.txt) · [04](evidence/R2-running-config.txt) |

**Issues found:** The simulation showed that I never set PC3's IP address and subnet mask. When pinging PC4 I mistyped the address as 192.168.5.255; correcting it made the ping succeed.

<p align="center">
  <img src="evidence/failed-ping.png" width="640" alt="Packet Tracer simulation: PC1's ICMP reaches R2, R2 sends ARP requests through SW3 to PC3 repeatedly, and PC3's config shows empty IPv4 address and subnet mask fields.">
</p>

After the fixes, PC1 reached every PC. The replies show how many routers each one crossed: TTL=127 from PC2 (R1 only) and TTL=126 from PC3 and PC4 (R2, then R1).

<p align="center">
  <img src="evidence/ping-tests.png" width="520" alt="PC1's Command Prompt: ping 192.168.5.1 gets 3 of 4 replies with TTL=127; two pings to 192.168.5.193 time out, then a third gets 3 of 4 with TTL=126; ping 192.168.5.255 gets Destination host unreachable from 192.168.5.190; ping 192.168.5.225 gets 3 of 4 with TTL=126.">
</p>

## 📁 Evidence

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [failed-ping.png](evidence/failed-ping.png) | The failed ping to PC3, and PC3's empty IP settings |
| 02 | [ping-tests.png](evidence/ping-tests.png) | PC1 pinging PC2, PC3, the typo, and PC4 |
| 03 | [R1-running-config.txt](evidence/R1-running-config.txt) | R1's running config: addresses and both static routes |
| 04 | [R2-running-config.txt](evidence/R2-running-config.txt) | R2's running config: addresses and both static routes |

## 🧠 Key Takeaways

- **VLSM: biggest subnet first.** Allocating in size order keeps every subnet on its own block boundary with no overlaps.
- **A route points at a network, not a host:** the address in `ip route` must have all host bits set to 0, or IOS says `Inconsistent address and mask`.
- **192.168.5.255 isn't in any of these subnets:** .248–.255 is unused space, so R1 had no route for it and answered `Destination host unreachable`.
- **TTL counts the routers:** 127 means one router hop, 126 means two.
- **A ping that dies at ARP points at the last hop:** R2 could route to PC3's subnet but got no ARP reply, so the problem was PC3 itself.

## 📚 Command Cheat Sheet

| Command | Where | What it does |
|:--|:--|:--|
| `interface <name>` | Global config | Configure an interface |
| `ip address <ip> <mask>` | Interface config | Set the interface's IPv4 address and mask |
| `no ip address <ip> <mask>` | Interface config | Remove that address from the current interface |
| `no shutdown` | Interface config | Enable the interface |
| `ip route <net> <mask> <next-hop>` | Global config | Add a static route |
| `do show ip interface brief` | Any config mode | Check addresses and status without leaving config mode |

<sub>The CLI output uses the short forms: `en`, `conf t`, `int`, `ip add`, `no shut`, and `show ip int br`.</sub>

## 📝 Synopsis

***Day 15 of Jeremy's IT Lab labs.***

The lab was a true test of my knowledge when it came to configuring the interfaces after a bit of a break. Jeremy's demonstration did a bit more with IP address conservation, while I like to leave room for expansion, but his method was better in terms of general knowledge of subnet configuration.

---

<div align="center">

⬅️ **Previous:** [Day 014 · Subnetting, Part 2](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-014/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** [Day 016 · VLANs, Part 1](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-016/README.md) ➡️

**[⬆ Back to top](#readme-top)**

</div>
