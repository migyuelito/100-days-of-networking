<div align="center">
<a id="readme-top"></a>

# 💻 Day 019 — DTP and VTP

**How switches negotiate trunks and share VLANs, and why both usually get turned off**

[![Day](https://img.shields.io/badge/Day-019_%2F_100-0D274D?style=for-the-badge)](https://github.com/migyuelito/100-days-of-networking)
![Topic](https://img.shields.io/badge/Topic-DTP_%26_VTP-049FD9?style=for-the-badge)
![Also working on](https://img.shields.io/badge/Also_working_on-Fortinet_Firewall_Cert-DA291C?style=for-the-badge)

| 📅 Date | ⏱️ Time spent | 📚 Source | 🛠️ Work type |
|---|---|---|---|
| 2026-12-16 | N/A | Jeremy's IT Lab, Free CCNA<br>Day 19 (DTP/VTP)<br>Lab skipped for firewall studies<br>▶️ [Playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | Lecture |

</div>

> 🎯 **Goal:** Learn what DTP and VTP do, and why they're risky to leave on.

## 📋 What I Did

- [x] **Lecture:** Watched Jeremy's IT Lab Day 19 on DTP and VTP.
- [x] **Firewall studies:** Skipped the Day 19 lab, since DTP and VTP aren't on the CCNA, and spent the time on my Fortinet firewall certification instead.

## 🔁 Review

### DTP: Dynamic Trunking Protocol

A Cisco protocol that lets two switch ports negotiate whether the link becomes a trunk or an access port.

| One end ↓ · other end → | Access | Dynamic auto | Dynamic desirable | Trunk |
|:--|:--:|:--:|:--:|:--:|
| **Access** | Access | Access | Access | ⚠️ Mismatch |
| **Dynamic auto** | Access | Access | Trunk | Trunk |
| **Dynamic desirable** | Access | Trunk | Trunk | Trunk |
| **Trunk** | ⚠️ Mismatch | Trunk | Trunk | Trunk |

- **Auto only answers, desirable asks:** two auto ports never start a trunk.
- **Set ports by hand and turn DTP off:** an attacker's device could otherwise negotiate a trunk and reach every VLAN. `switchport nonegotiate` (or an access port) stops it.

### VTP: VLAN Trunking Protocol

A Cisco protocol that copies the VLAN list from one switch to the others in the same VTP domain.

| Mode | Makes VLAN changes? | Syncs to the server's list? | Passes ads along? |
|:--|:--:|:--:|:--:|
| Server | ✅ | ✅ | ✅ |
| Client | ❌ | ✅ | ✅ |
| Transparent | ✅ (local only) | ❌ | ✅ |

- **The highest revision number wins:** every change bumps it, and switches adopt whichever VLAN list has the highest number.
- **That's the danger:** plugging in a switch with a higher revision can overwrite, or wipe, the VLANs on every switch in the domain. Many networks run transparent mode, or turn VTP off.

## 📝 Synopsis

***Day 19 of Jeremy's IT Lab.***

No lab for me today: I watched the DTP and VTP lecture and put the lab time toward my Fortinet firewall certification.

---

<div align="center">

⬅️ **Previous:** [Day 018 · VLANs, Part 3](https://github.com/migyuelito/100-days-of-networking/blob/main/days/day-018/README.md) &nbsp;&nbsp;•&nbsp;&nbsp; **Next:** Day 020 · Spanning Tree Protocol, Part 1 ➡️

**[⬆ Back to top](#readme-top)**

</div>
