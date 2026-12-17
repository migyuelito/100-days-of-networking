# Day 018 — VLANs part 3

| Date | Time spent | Source | Work type |
|---|---|---|---|
| {{2026-12-14}} | 37 min | Jeremy's IT Lab, Free CCNA: Day 018 (VLANs part 3) and Day 18 Lab (VLANs part 3) — [playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | **Guided** |

**Goal:** Learn about how VLANs work

## What I did

- [x] Guided: Followed the Day 16 lab instructions in Packet Tracer to assign subnets to the network.

## Topology

evidence/018-topology.drawio.png

## ✅ Lab Tasks

> **Starting state:** All devices are preconfigured from the end of Day 17's lab (SW2 has been replaced with a multilayer switch): Hosts are in the correct VLANs. SW1-SW2 are connected via trunk. R1-SW2 are connected via ROAS..

- [x] [**Part 1**]() - Configure IP Address and Netmasks
- [x] [**Task 1**](#task-1--configure-all-devices) — Replace the ROAS configuration on R1-SW2 with a point-to-point Layer 3 connection. Use the IP addresses given in the network diagram.
- [x] [**Task 1b**](#task-1--configure-all-devices) — Configure a default route on SW2, with R1's G0/0 interface as the next hop.

- [x] [**Part 2**]() - Configure connections
- [x] [**Task 2a**](#task-1--configure-all-devices) — Configure SVIs on SW2, one for each VLAN.
- [x] [**Task 2b**](#task-1--configure-all-devices) — Assign the last usable IP address of each subnet to the appropriate SVI.

- [x] [**Part 3**]() - Configure VLANs
- [x] [**Task 3a**](#task-1--configure-all-devices) — Test inter-VLAN connectivity by pinging between VLANs.

- **Tests**
- [x] [**Part 4**]() - Check work
- [x] [**Task 4a**](#task-1--configure-all-devices) — Test connectivity to the Internet by pinging 1.1.1.1 (Routes have already been configured on R1 and the Internet router)

## Part 1 - Configure IP Address and Netmasks
### Task 1

> R1 CLI Configuration

```
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#no int g0/0.10
R1(config)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to down

R1(config)#no int g0/0.20
R1(config)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to down

R1(config)#no int g0/0.30
R1(config)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to down

R1(config)#default int g0/0
Building configuration...



Interface GigabitEthernet0/0 set to default configuration
R1(config)#do show ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down 
GigabitEthernet0/2     unassigned      YES NVRAM  administratively down down 
GigabitEthernet0/0/0   1.1.1.2         YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
R1(config)#

R1(config)#int g0/0
R1(config-if)#ip add 10.0.0.194 255.255.255.252
R1(config-if)#no shutdown
```

> SW2 CLI Configuration
```
SW2>en
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#ip routing
SW2(config)#int g1/0/2
SW2(config-if)#no switchport
SW2(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

SW2(config-if)#ip add 10.0.0.193 255.255.255.252
SW2(config-if)#no shutdown
SW2(config-if)#ip route 0.0.0.0 0.0.0.0 10.0.0.194
```

## Part 2 - Configure Connections
### Task 2

> SW2 CLI Configuration

SW2
```
SW2(config)#vlan 10
SW2(config-vlan)#int vlan 10
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan10, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to up

SW2(config-if)#ip add 10.0.0.62 255.255.255.192
SW2(config-if)#exit
SW2(config)#vlan 20
SW2(config-vlan)#int vlan 20
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan20, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to up

SW2(config-if)#ip add 10.0.0.126 255.255.255.192
SW2(config-if)#exit
SW2(config)#vlan 30
SW2(config-vlan)#int vlan 30
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan30, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to up

SW2(config-if)#ip add 10.0.0.190 255.255.255.192
```

## Part 3 - Configure VLANs

> Test inter-VLAN connectivity by pinging between VLANS

evidence/VLAN10_pings.png
evidence/VLAN20_pings.png
evidence/VLAN30_pings.png


## Part 4 - Check Work

> Test connectivity to the internet by pining 1.1.1.1

evidence/PC4_default_route_ping.png
evidence/PC4_default_route.png

## Evidence


## 📁 Evidence

| # | File | What it shows |
|:--:|:--|:--|
| 01 | [R1-running-config.txt](evidence/R1_running_config.txt) | R1's running config after the lab |
| 02 | [SW1-running-config.txt](evidence/SW1_running_config.txt) | SW1's running config after the lab |

## Key Takeaways

## Command Cheat Sheet

## Synopsis

Day 17 of Jeremy's IT Lab labs.

The lab was a true test to my knowledge when it came to configuring the interfaces after a bit of a break. Jeremy's demonstration did a bit more with IP address conservation, but I like to think to have room for expansion, but his method was better in terms of general knowledge of subnet configuration.

**Next:** Day 016 · VLANS, Part 2 · **Previous:** Day 014 · Subnetting, Part 2
