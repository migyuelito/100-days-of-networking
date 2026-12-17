<div align="center">
<a id="readme-top"></a>

# 💻 Day 019 — Spanning Tree Protocol, Part 1

**How STP stops Layer 2 loops by choosing which ports to block**

[![Day](https://img.shields.io/badge/Day-019_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-Spanning_Tree_Protocol-049FD9?style=for-the-badge)
![Also working on](https://img.shields.io/badge/Also_working_on-Fortinet_Firewall_Cert-DA291C?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-16 | N/A | Jeremy's IT Lab, Free CCNA<br>Day 19 (Spanning Tree Protocol, Part 1)<br>Lab skipped for firewall studies<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Lecture |

</div>

> 🎯 **Goal:** Learn why switched networks need STP, and how it decides which ports forward and which block.

## 📋 What I Did

- [x] **Lecture:** Watched Jeremy's IT Lab Day 19 on Spanning Tree Protocol.
- [x] **Firewall studies:** Skipped the Day 19 lab, since it isn't on the CCNA, and spent the time on my Fortinet firewall certification instead.

## 🔁 Review: How STP Builds the Tree

Redundant links between switches create loops, and Ethernet frames have no TTL, so a broadcast can circle forever (a broadcast storm). STP keeps the redundant links but blocks just enough ports to leave one loop-free path.

| Step | Rule | Ends up as |
|:--|:--|:--|
| 1 · Elect the root bridge | Lowest bridge ID: priority first, then MAC address | Every port on the root is **designated** (forwarding) |
| 2 · One root port per other switch | Lowest total cost to the root | **Root port** (forwarding) |
| 3 · One designated port per link | The side with the lowest cost to the root | **Designated port** (forwarding) |
| 4 · Everything else | — | **Non-designated** (blocking) |

| Link speed | STP cost |
|:--|:--:|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

- **Bridge ID = priority + MAC address.** The default priority is 32768, plus the VLAN number, so a switch's priority looks like 32769 in VLAN 1.
- **Ties are broken in order:** lowest neighbor bridge ID, then lowest neighbor port ID.
- **Blocking isn't off:** a blocked port still listens for STP messages, so it can take over if the active path fails.

## 📝 Synopsis

***Day 19 of Jeremy's IT Lab.***

No lab for me today: I watched the STP lecture and put the lab time toward my Fortinet firewall certification.

---

<div align="center">

⬅️ **Previous:** [Day 018 · VLANs, Part 3](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-018/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** Day 020 · Spanning Tree Protocol, Part 2 ➡️

**[⬆ Back to top](#readme-top)**

</div>
