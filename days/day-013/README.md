<div align="center">
<a id="readme-top"></a>

# 💻 Day 013 — Subnetting, Part 1

**CIDR, and splitting a Class C network into smaller subnets**

[![Day](https://img.shields.io/badge/Day-013_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-CIDR_%26_Subnetting-049FD9?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Lecture_Day-2EA44F?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-11 | N/A | Jeremy's IT Lab, Free CCNA<br>Day 13 (Subnetting, Part 1)<br>No lab for this day<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Lecture |

</div>

> 🎯 **Goal:** Learn CIDR notation and how to subnet a Class C network.

## 📋 What I Did

- [x] **Lecture:** Watched Jeremy's IT Lab Day 13 on CIDR and subnetting Class C networks. The course has no lab for this day.

## 🔁 Review: Subnetting a /24

Each bit borrowed from the host portion doubles the subnets and halves the hosts in each one.

| Prefix | Mask | Block size | Subnets in a /24 | Usable hosts |
|:--:|:--|:--:|:--:|:--:|
| /25 | 255.255.255.128 | 128 | 2 | 126 |
| /26 | 255.255.255.192 | 64 | 4 | 62 |
| /27 | 255.255.255.224 | 32 | 8 | 30 |
| /28 | 255.255.255.240 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 32 | 6 |
| /30 | 255.255.255.252 | 4 | 64 | 2 |
| /31 | 255.255.255.254 | 2 | 128 | 2 (point-to-point only) |
| /32 | 255.255.255.255 | 1 | 256 | 1 host route |

- **CIDR replaced the fixed class masks:** any prefix length can be used, so a network can be sized to fit instead of wasting addresses.
- **Usable hosts = 2<sup>host bits</sup> − 2:** the network and broadcast addresses can't go on a host. /31 is the exception: a two-device link with no network or broadcast address.
- **Block size = 256 − the last mask octet:** subnets start at multiples of it. With /26 that's .0, .64, .128, and .192.

## 📝 Synopsis

***Day 13 of Jeremy's IT Lab.***

No lab for this day, just the subnetting lecture.

---

<div align="center">

⬅️ **Previous:** [Day 012 · The Life of a Packet](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-012/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** [Day 014 · Subnetting, Part 2](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-014/README.md) ➡️

**[⬆ Back to top](#readme-top)**

</div>
