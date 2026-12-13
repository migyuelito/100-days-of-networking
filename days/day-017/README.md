# Day 016 — VLANs part 1

| Date | Time spent | Source | Work type |
|---|---|---|---|
| {{2026-12-12}} | 0 min | Jeremy's IT Lab, Free CCNA: Day 016 (VLANs part 1) and Day 16 Lab (VLANs part 1) — [playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | **Guided** |

**Goal:** Learn about how VLANs work

## What I did

- [x] Guided: Followed the Day 16 lab instructions in Packet Tracer to assign subnets to the network.

## Topology

evidence/016-topology.drawio.png

## ✅ Lab Tasks

> **Starting state:** In Lab 1, no device has any configuration, and the switches don't need any. Lab 2 uses the same topology, but its devices come already configured, with problems to find.

- [x] [**Part 1**]() - Configure IP Address and Netmasks
- [x] [**Task 1a**](#task-1--configure-all-devices) — Configure the correct IP address/subnet mask on each PC.
- [x] [**Task 1b**](#task-1--configure-all-devices) — Set the gateway address as the LAST USABLE address of the subnet.

- [x] [**Part 2**]() - Configure connections
- [x] [**Task 2a**](#task-1--configure-all-devices) — Make three connections between R1 and SW1.
- [x] [**Task 2b**](#task-1--configure-all-devices) — Configure one interface on R1 for each VLAN.
- [x] [**Task 2c**](#task-1--configure-all-devices) — Make sure the IP addresses are the gateway address you configured on the PCs.

- [x] [**Part 3**]() - Configure VLANs
- [x] [**Task 3a**](#task-1--configure-all-devices) — Configure SW1's interfaces in the proper VLANs. (Remember the interfaces that connect to R1!)
- [x] [**Task 3b**](#task-1--configure-all-devices) — Name the VLANs. (Engeering, HR, Sales)

- **Tests**
- [x] [**Part 4**]() - Check work
- [x] [**Task 4a**](#task-1--configure-all-devices) — Ping between the PCs to check connectivity.
- [x] [**Task 4b**](#task-1--configure-all-devices) — Send a broadcast ping from a PC (ping the subnet broadcast address), and see which PCs devices receive the broadcast. (use Packet Tracer's 'Simulation Mode')

## Part 1 - Configure IP Address and Netmasks
### Task 1a

> Configure the correct IP address/subnet mask on each PC.

| Host | Address | Mask | Default Gateway | VLAN |
|---|---|---|
| PC1 | 10.0.0.1 | 255.255.255.192 | 10.0.0.62| VLAN10 |
| PC2 | 10.0.0.2 | 255.255.255.192 | 10.0.0.62 | VLAN10 |
| PC3 | 10.0.0.65 | 255.255.255.192 | 10.0.0.126 | VLAN20 |
| PC4 | 10.0.0.66 | 255.255.255.192 | 10.0.0.126 | VLAN20 |
| PC5 | 10.0.0.129 | 255.255.255.192 | 10.0.0.190 | VLAN30 |
| PC6 | 10.0.0.130 | 255.255.255.192 | 10.0.0.190 | VLAN30 |
### Task 1b

> Set the gateway address as the LAST USABLE address of the subnet.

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

> Make three connections between R1 and SW1.

evidence/016-topology.drawio.png

### Task 2b

> Configure one interface on R1 for each VLAN.

Router 1
```
R1>en
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/0
R1(config-if)#ip add 10.0.0.62 255.255.255.192
R1(config-if)#no shutdown

R1(config-if)#int g0/1
R1(config-if)#ip add 10.0.0.126 255.255.255.192
R1(config-if)#no shut

R1(config-if)#int g0/2
R1(config-if)#ip add 10.0.0.190 255.255.255.192
R1(config-if)#no shut
```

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

SW1
```
SW1>en
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int g0/1
SW1(config-if)#switchport access vlan 10
% Access VLAN does not exist. Creating vlan 10
SW1(config-if)#int range F3/1, F4/1
SW1(config-if-range)#switchport access vlan 10

SW1(config-if-range)#int g1/1
SW1(config-if)#switchport access vlan 20
% Access VLAN does not exist. Creating vlan 20
SW1(config-if)#int range F5/1, F6/1
SW1(config-if-range)#switchport access vlan 20

SW1(config-if-range)#int g2/1
SW1(config-if)#switchport access vlan 30
% Access VLAN does not exist. Creating vlan 30
SW1(config-if)#int range F7/1, F8/1
SW1(config-if-range)#switchport access vlan 30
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
