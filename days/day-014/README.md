<div align="center">
<a id="readme-top"></a>

# 💻 Day 014 — Subnetting, Part 2

**Subnetting Class B networks: borrowing bits into the third octet**

[![Day](https://img.shields.io/badge/Day-014_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-Class_B_Subnetting-049FD9?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Lecture_Day-2EA44F?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-11 | N/A | Jeremy's IT Lab, Free CCNA<br>Day 14 (Subnetting, Part 2)<br>No lab for this day<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Lecture |

</div>

> 🎯 **Goal:** Subnet Class B networks, where the borrowed bits land in the third octet.

## 📋 What I Did

- [x] **Lecture:** Watched Jeremy's IT Lab Day 14 on subnetting Class B networks. The course has no lab for this day.

## 🔁 Review: Subnetting a /16

Same rules as Day 13, one octet to the left: each borrowed bit doubles the subnets and halves the hosts.

| Prefix | Mask | Block size (3rd octet) | Subnets in a /16 | Usable hosts |
|:--:|:--|:--:|:--:|--:|
| /17 | 255.255.128.0 | 128 | 2 | 32,766 |
| /18 | 255.255.192.0 | 64 | 4 | 16,382 |
| /19 | 255.255.224.0 | 32 | 8 | 8,190 |
| /20 | 255.255.240.0 | 16 | 16 | 4,094 |
| /21 | 255.255.248.0 | 8 | 32 | 2,046 |
| /22 | 255.255.252.0 | 4 | 64 | 1,022 |
| /23 | 255.255.254.0 | 2 | 128 | 510 |
| /24 | 255.255.255.0 | 1 | 256 | 254 |

- **The block size moves to the third octet:** with /20, subnets of 172.16.0.0/16 start at 172.16.0.0, 172.16.16.0, 172.16.32.0, and so on.
- **Host bits now span two octets:** a /20 has 12 host bits, so 2<sup>12</sup> − 2 = 4,094 usable hosts.
- **Broadcast = next subnet − 1:** 172.16.16.0/20's broadcast is 172.16.31.255, one below where 172.16.32.0 starts.

## 📝 Synopsis

***Day 14 of Jeremy's IT Lab.***

No lab for this day, just the subnetting lecture.

---

<div align="center">

⬅️ **Previous:** [Day 013 · Subnetting, Part 1](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-013/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** [Day 015 · Subnetting, Part 3 (VLSM)](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-015/README.md) ➡️

**[⬆ Back to top](#readme-top)**

</div>
