# Day 016 — VLANs part 1

| Date | Time spent | Source | Work type |
|---|---|---|---|
| {{2026-12-12}} | 0 min | Jeremy's IT Lab, Free CCNA: Day 016 (VLANs part 1) and Day 16 Lab (VLANs part 1) — [playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | **Guided** |

**Goal:** Learn about how VLANs work

## What I did

- [x] Guided: Followed the Day 16 lab instructions in Packet Tracer to assign subnets to the network.

## Topology

evidence/016-topology.drawio.png

| Host | Address | Mask | Default Gateway | Subnet |
|---|---|---|
| PC1 | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 | Subnet 2 |
| PC2 | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 | Subnet 1 |
| PC3 | 192.168.5.193 | 255.255.255.224 | 192.168.5.222 | Subnet 3 |
| PC4 | 192.168.5.225 | 255.255.255.240 | 192.168.5.238 | Subnet 4 |

| Router | P2P Address | Mask |
|---|---|---|
| R1 | 192.168.5.245 | 255.255.255.252 |
| R2 | 192.168.5.246 | 255.255.255.252 |


## ✅ Lab Tasks

> **Starting state:** In Lab 1, no device has any configuration, and the switches don't need any. Lab 2 uses the same topology, but its devices come already configured, with problems to find.
- [ ] [**Part 1**]() - Configure IP Address and Netmasks
- [ ] [**Task 1a**](#task-1--configure-all-devices) — Configure the correct IP address/subnet mask on each PC.
- [ ] [**Task 1b**](#task-1--configure-all-devices) — Set the gateway address as the LAST USABLE address of the subnet.

- [ ] [**Part 2**]() - Configure connections
- [ ] [**Task 2a**](#task-1--configure-all-devices) — Make three connections between R1 and SW1.
- [ ] [**Task 2b**](#task-1--configure-all-devices) — Configure one interface on R1 for each VLAN.
- [ ] [**Task 2c**](#task-1--configure-all-devices) — Make sure the IP addresses are the gateway address you configured on the PCs.

- [ ] [**Part 3**]() - Configure VLANs
- [ ] [**Task 3a**](#task-1--configure-all-devices) — Configure SW1's interfaces in the proper VLANs. (Remember the interfaces that connect to R1!)
- [ ] [**Task 3b**](#task-1--configure-all-devices) — Name the VLANs. (Engeering, HR, Sales)

- [ ] [**Part 4**]() - Check work
- [ ] [**Task 4a**](#task-1--configure-all-devices) — Ping between the PCs to check connectivity.
- [ ] [**Task 4b**](#task-1--configure-all-devices) — Send a broadcast ping from a PC (ping the subnet broadcast address), and see which PCs devices receive the broadcast. (use Packet Tracer's 'Simulation Mode')

## Part 1 - Configure IP Address and Netmasks
### Task 1a

### Task 1b



## Part 2 - Configure Connections
### Task 2a

### Task 2b

### Task 2c




## Part 3 - Configure VLANs
### Task 3a

### Task 3b




## Part 4 - Check Work
### Task 4a

### Task 4b


## Tests


### Issues Found:
Within the screenshot when I pinged to PC3 I checked the simulation for the package traveling through the network. I came to find that I failed to set PC3's IP address and Subnet Mask. Also when trying to ping PC4 I miss typed it out and ping to 192.168.5.255, correcting the IP address of the ping was able to succeed the ping.

## Evidence


## Key Takeaways

## Command Cheat Sheet

## Synopsis

Day 15 of Jeremy's IT Lab labs.

The lab was a true test to my knowledge when it came to configuring the interfaces after a bit of a break. Jeremy's demonstration did a bit more with IP address conservation, but I like to think to have room for expansion, but his method was better in terms of general knowledge of subnet configuration.

**Next:** Day 016 · VLANS, Part 2 · **Previous:** Day 014 · Subnetting, Part 2
