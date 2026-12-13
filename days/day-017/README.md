# Day 017 — VLANs part 2

| Date | Time spent | Source | Work type |
|---|---|---|---|
| {{2026-12-13}} | 0 min | Jeremy's IT Lab, Free CCNA: Day 017 (VLANs part 2) and Day 17 Lab (VLANs part 2) — [playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | **Guided** |

**Goal:** Learn about how VLANs work, Router on a Stick

## What I did

- [x] Guided: Followed the Day 17 lab instructions in Packet Tracer to set up Router-on-a-Stick on the router.

## Topology

evidence/017-topology.drawio.png

## ✅ Lab Tasks

> **Starting state:** In Lab 17, 7 PCs, 2 switches, and one router. PC interfaces have already been configured with their proper IP addresses and default gateways. 

- [x] [**Part 1**]() - Configure IP Address and Netmasks
- [x] [**Task 1**](#task-1--configure-all-devices) — Configure the switch interfaces connected to PCs as access ports in the correct VLAN.

- [x] [**Part 2**]() - Configure connections
- [x] [**Task 2a**](#task-1--configure-all-devices) — Configure the connection between SW1 and SW2 as a trunk, allowing only the necessary VLANs.
- [x] [**Task 2b**](#task-1--configure-all-devices) — Configure an unused VLAN as the native VLAN. (Make sure all necessary VLANs exist on each switch)

- [x] [**Part 3**]() - Configure VLANs
- [x] [**Task 3a**](#task-1--configure-all-devices) — Configure the connection between SW2 and R1 using 'router on a stick'.
- [x] [**Task 3b**](#task-1--configure-all-devices) — Assign the last usable address of each subnet to R1's subinterfaces.

- **Tests**
- [x] [**Part 4**]() - Check work
- [x] [**Task 4a**](#task-1--configure-all-devices) — Test connectivity by pinging between PCs.  All PCs should be able to reach each other.

## Part 1 - Configure IP Address and Netmasks
### Task 1

> **SW1 CLI Interface Configuration**

```
SW1>en
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int range f0/1 - 4
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#
```

> **SW2 CLI Interface Configuration**

```
SW2>en
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#int range f0/1 - 3
SW2(config-if-range)#switchport mode access
SW2(config-if-range)#
```

### Task 1b

> Set the gateway address as the LAST USABLE address of the subnet.


| Host | Address | Mask | Default Gateway | VLAN |
|---|---|---|
| PC1 | 10.0.0.1 | 255.255.255.192 | 10.0.0.62| VLAN10 |
| PC2 | 10.0.0.2 | 255.255.255.192 | 10.0.0.62 | VLAN10 |
| PC3 | 10.0.0.65 | 255.255.255.192 | 10.0.0.126 | VLAN20 |
| PC4 | 10.0.0.66 | 255.255.255.192 | 10.0.0.126 | VLAN20 |
| PC5 | 10.0.0.129 | 255.255.255.192 | 10.0.0.190 | VLAN30 |
| PC6 | 10.0.0.130 | 255.255.255.192 | 10.0.0.190 | VLAN30 |

| Host | Default Gateway | Subnet |
|---|---|---|
| PC1 | 10.0.0.62| 10.0.0.0/26 |
| PC2 | 10.0.0.62 | 10.0.0.0/26 |
| PC3 | 10.0.0.126 | 10.0.0.64/26 |
| PC4 | 10.0.0.126 | 10.0.0.64/26 |
| PC5 | 10.0.0.190 | 10.0.0.128/26 |
| PC6 | 10.0.0.190 | 10.0.0.128/26 |

## Part 2 - Configure Connections
### Task 2a

> **SW1 CLI Trunk Configuration**
```
SW1(config)#int g0/1
SW1(config-if)#switchport mode trunk

SW1(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up

SW1(config-if)#switchport trunk allowed vlan 10,30
```

> **SW2 CLI Trunk Configuration**
```
SW2(config)#int g0/1
SW2(config-if)#switchport mode trunk
SW2(config-if)#switchport trunk allowed vlan 10,30
```


### Task 2b

> **SW1 CLI Native Trunk VLAN Configuration**
```
SW1(config-if)#switchport trunk native vlan 999
SW1(config-if)#exit

SW1(config)#vlan 10
SW1(config-vlan)#exit
SW1(config)#vlan 20
SW1(config-vlan)#exit
SW1(config)#vlan 30
SW1(config-vlan)#exit
SW1(config)#
```

> **SW2 CLI Native Trunk VLAN Configuration**
```
SW2(config-if)#switchport trunk native vlan 999
SW2(config-if)#exit

SW2(config)#vlan 10
SW2(config-vlan)#exit
SW2(config)#vlan 20
SW2(config-vlan)#exit
SW2(config)#vlan 30
SW2(config-vlan)#
SW2(config-vlan)#exit
```

evidence/SW1_trunk.png
evidence/SW1_vlans.png
evidence/SW2_trunk.png
evidence/SW2_vlans.png


Router 1
| Interface | Address | Mask |
|---|---|---|
| G0/0 | 10.0.0.62 | 255.255.255.192 |
| G0/1 | 10.0.0.126 | 255.255.255.192 |
| G0/2 | 10.0.0.190 | 255.255.255.192 |

### Task 2c

> Make sure the IP addresses are the gateway address you configured on the PCs.

Review task 1b

## Part 3 - Configure VLANs
### Task 3a

> Configure SW1's interfaces in the proper VLANs.

R1
```
R1>en
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/0
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

```
### Task 3b

> Name the VLANs.

SW1
```
SW1(config)#vlan 10
SW1(config-vlan)#name Engineering

SW1(config)#vlan 20
SW1(config-vlan)#name HR

SW1(config)#vlan 30
SW1(config-vlan)#name Sales
```

## Tests

## Part 4 - Check Work
### Task 4a

> Ping between the PCs to check connectivity.

evidence/ping_tests.png

### Task 4b

>  Send a broadcast ping from a PC

**VLAN 10 Broadcast Ping**

evidence/VLAN10_broadcast.gif

**VLAN 20 Broadcast Ping**

evidence/VLAN20_broadcast.gif

**VLAN 30 Broadcast Ping**

evidence/VLAN30_broadcast.gif

## Evidence



### Issues Found:
Within the screenshot when I pinged to PC3 I checked the simulation for the package traveling through the network. I came to find that I failed to set PC3's IP address and Subnet Mask. Also when trying to ping PC4 I miss typed it out and ping to 192.168.5.255, correcting the IP address of the ping was able to succeed the ping.

## 📁 Evidence

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [R1-running-config.txt](evidence/R1_running_config.txt) | R1's running config after the lab |
| 02 | [SW1-running-config.txt](evidence/SW1_running_config.txt) | SW1's running config after the lab |

## Key Takeaways

## Command Cheat Sheet

## Synopsis

Day 16 of Jeremy's IT Lab labs.

The lab was a true test to my knowledge when it came to configuring the interfaces after a bit of a break. Jeremy's demonstration did a bit more with IP address conservation, but I like to think to have room for expansion, but his method was better in terms of general knowledge of subnet configuration.

**Next:** Day 016 · VLANS, Part 2 · **Previous:** Day 014 · Subnetting, Part 2
