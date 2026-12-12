# Day 015 — Subnetting (VLSM)

<!-- Pre-drafted plan. Fill in every {{ }} with what you actually did and saw, tick the boxes you completed, and delete lines you didn't do. -->

| Date | Time spent | Source | Work type |
|---|---|---|---|
| {{2026-12-11}} | 38 min | Jeremy's IT Lab, Free CCNA: Day 015 (Subnetting part 3 - VLSM) and Day 15 Lab (Subnetting | VLSM) — [playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) | **Guided** |

**Goal:** Learn about how Switches learn Layer 2 addressing and how ARP helps with providing devices destination 

## What I did

- [x] Guided: Followed the Day 15 lab instructions in Packet Tracer to assign subnets to the network.

## Topology

evidence/015-topology.drawio.png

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

## Lab Tasks

R1 IP Assignment
```
R1>en
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/0
R1(config-if)#ip add 192.168.5.190 255.255.255.192
R1(config-if)#no shut

R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

R1(config-if)#int g0/1
R1(config-if)#ip add 192.168.5.126 255.255.255.128
R1(config-if)#no shut

R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up

R1(config-if)#int g0/0/0
R1(config-if)#ip add 192.168.5.245 255.255.255.252
R1(config-if)#no shut

%LINK-5-CHANGED: Interface GigabitEthernet0/0/0, changed state to down
R1(config-if)#
```

R2 IP Assingment
[!Note] Made a mistake by assigning the wrong IP address to int g0/0. I then made 1 additional mistake by not removing the IP address on the right int since I found out the error while in g0/1 and used no on the wrong int. I then went out and fully corrected my mistake and reviewed along the way to make sure everything was configured appropriately.

```
R2>en
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#int g0/0
R2(config-if)#ip add 192.168.5.193 255.255.255.224
R2(config-if)#no shut

R2(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

R2(config-if)#int g0/1
R2(config-if)#ip add 192.168.5.238 255.255.255.240
R2(config-if)#no shut

R2(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up

R2(config-if)#no ip add 192.168.5.193 255.255.255.224
R2(config-if)#ip add 192.168.
                     ^
% Invalid input detected at '^' marker.
	
R2(config-if)#ip add 192.168.5.222 255.255.255.224
% 192.168.5.192 overlaps with GigabitEthernet0/0
R2(config-if)#show ip int
                ^
% Invalid input detected at '^' marker.
	
R2(config-if)#do show ip int
GigabitEthernet0/0 is up, line protocol is up (connected)
  Internet address is 192.168.5.193/27
  Broadcast address is 255.255.255.255
  Address determined by setup command
  MTU is 1500 bytes
  Helper address is not set
  Directed broadcast forwarding is disabled
  Outgoing access list is not set
  Inbound  access list is not set
  Proxy ARP is enabled
  Security level is default
  Split horizon is enabled
  ICMP redirects are always sent
  ICMP unreachables are always sent
  ICMP mask replies are never sent
  IP fast switching is disabled
  IP fast switching on the same interface is disabled
  IP Flow switching is disabled
  IP Fast switching turbo vector
  IP multicast fast switching is disabled
  IP multicast distributed fast switching is disabled
  Router Discovery is disabled

R2(config-if)#do show ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.5.193   YES manual up                    up 
GigabitEthernet0/1     unassigned      YES manual up                    up 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
GigabitEthernet0/0/0   unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R2(config-if)#int g0/1
R2(config-if)#ip add 192.168.5.238 255.255.255.240
R2(config-if)#exit
R2(config)#int g0/0
R2(config-if)#no ip add 192.168.5.193 255.255.255.224
R2(config-if)#do show ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES manual up                    up 
GigabitEthernet0/1     192.168.5.238   YES manual up                    up 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
GigabitEthernet0/0/0   unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R2(config-if)#ip add 192.168.5.222 255.255.255.224
R2(config-if)#do show ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.5.222   YES manual up                    up 
GigabitEthernet0/1     192.168.5.238   YES manual up                    up 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
GigabitEthernet0/0/0   unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R2(config-if)#int g0/0/0
R2(config-if)#ip add 192.168.5.246 255.255.255.252
R2(config-if)#no shut

R2(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/0, changed state to up

R2(config-if)#do show ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.5.222   YES manual up                    up 
GigabitEthernet0/1     192.168.5.238   YES manual up                    up 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
GigabitEthernet0/0/0   192.168.5.246   YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
R2(config-if)#
```

R1 Route Assignment

[!Note] Initially set the route to the IP of the host instead of the network. This was due to how I have the IP addresses written confusing myself in the process.

```
R1(config)#ip route 192.168.5.193 255.255.255.224 192.168.5.246
%Inconsistent address and mask
R1(config)#ip route 192.168.5.192 255.255.255.224 192.168.5.246
R1(config)#ip route 192.168.5.224 255.255.255.240 192.168.5.246
R1(config)#
```

R2 Route Assignment
```
R2(config)#ip route 192.168.5.0 255.255.255.128 192.168.5.245
R2(config)#ip route 192.168.5.128 255.255.255.192 192.168.5.245
R2(config)#
```

Both switches have an empty MAC address table, and all PCs have an empty ARP table.

- [x] 1. If PC1 pings to PC3, what messages will be sent over the network, 
     and which devices will receive them?
     **My Solution**: Since PC1 doesn't know the destination MAC for PC3 it will send an ARP Request with the destination of the IP address. This ARP Request will broadcast to every device connected to the SW1 and SW2 other than PC1 for SW1 and SW1 for SW2.

- [x] 2. Send the ping and use Packet Tracer's 'simulation mode' to verify your answer.

- [x] 3. Use pings to generate network traffic and allow the switches to learn the MAC addresses 
     of all PCs on the network.

- [x] 4. Use 'show' commands on the switches to identify the MAC address of each PC.

- [x] 5. Clear the dynamic MAC addresses from the MAC address table of each switch.

## Tests


Issues Found:
Within the screenshot when I pinged to PC3 I checked the simulation for the package traveling through the network. I came to find that I failed to set PC3's IP address and Subnet Mask. Also when trying to ping PC4 I miss typed it out and ping to 192.168.5.255, correcting the IP address of the ping was able to succeed the ping.

## Evidence


## Key Takeaways

## Command Cheat Sheet

## Synopsis

Day 15 of Jeremy's IT Lab labs.

The lab was a true test to my knowledge when it came to configuring the interfaces after a bit of a break. Jeremy's demonstration did a bit more with IP address conservation, but I like to think to have room for expansion, but his method was better in terms of general knowledge of subnet configuration.

**Next:** Day 016 · VLANS, Part 2 · **Previous:** Day 014 · Subnetting, Part 2
