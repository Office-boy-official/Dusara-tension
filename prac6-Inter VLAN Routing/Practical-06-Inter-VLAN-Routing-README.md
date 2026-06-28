# MSCIT Modern Networking
# Practical No. 6: Inter VLAN Routing

## Practical Name
**Demonstrate Inter VLAN Routing**

---

## Aim
To demonstrate Inter VLAN Routing using VLANs, trunk links, and router-on-stick configuration.

---

## Software Used
- GNS3 / Cisco Packet Tracer
- Cisco Router
- Cisco Switch 2960
- PCs / VPCS
- Console Terminal
- Windows OS

---

## Devices Used
- 1 Router
- 3 Switches
- 3 PCs

---

## Topology Diagram

```text
                  Router R1
              Fa0/1 / Gi0/0 Trunk
                      |
                     S0
                 /        \
              Trunk      Trunk
               S1          S2
                           |
        PC1 VLAN10 ---- Fa0/11
        PC2 VLAN20 ---- Fa0/12
        PC3 VLAN30 ---- Fa0/13
```

---

## VLAN and IP Addressing

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| VLAN 1 | Default | 172.17.1.0/24 | 172.17.1.1 |
| VLAN 10 | VLAN10 | 172.17.10.0/24 | 172.17.10.1 |
| VLAN 20 | VLAN20 | 172.17.20.0/24 | 172.17.20.1 |
| VLAN 30 | VLAN30 | 172.17.30.0/24 | 172.17.30.1 |
| VLAN 99 | Management | 172.17.99.0/24 | 172.17.99.1 |

---

## Switch Management IP

| Switch | VLAN | IP Address | Gateway |
|---|---|---|---|
| S0 | VLAN 99 | 172.17.99.11 | 172.17.99.1 |
| S2 | VLAN 99 | 172.17.99.12 | 172.17.99.1 |
| S1 | VLAN 99 | 172.17.99.13 | 172.17.99.1 |

---

## PC IP Configuration

| PC | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC1 | VLAN 10 | 172.17.10.10 | 255.255.255.0 | 172.17.10.1 |
| PC2 | VLAN 20 | 172.17.20.10 | 255.255.255.0 | 172.17.20.1 |
| PC3 | VLAN 30 | 172.17.30.10 | 255.255.255.0 | 172.17.30.1 |

---

# Step 1: Check VLAN

Run this command on all switches:

```bash
enable
show vlan brief
```

---

# Step 2: Disable All Switch Ports

Run this command on all switches:

```bash
enable
conf t
interface range fa0/1-24
shutdown
interface range gi0/1-2
shutdown
end
write
```

---

# Step 3: Basic Switch Configuration

## S0 Configuration

```bash
enable
conf t
hostname s0
enable secret class
no ip domain-lookup
ip default-gateway 172.17.99.1

line console 0
password cisco
login
exit

line vty 0 15
password cisco
login
exit

end
write
```

---

## S1 Configuration

```bash
enable
conf t
hostname s1
enable secret class
no ip domain-lookup
ip default-gateway 172.17.99.1

line console 0
password cisco
login
exit

line vty 0 15
password cisco
login
exit

end
write
```

---

## S2 Configuration

```bash
enable
conf t
hostname s2
enable secret class
no ip domain-lookup
ip default-gateway 172.17.99.1

line console 0
password cisco
login
exit

line vty 0 15
password cisco
login
exit

end
write
```

---

# Step 4: Create VLANs on All Switches

Run this command on S0, S1 and S2:

```bash
conf t

vlan 10
name VLAN10
exit

vlan 20
name VLAN20
exit

vlan 30
name VLAN30
exit

vlan 99
name MANAGEMENT
exit

end
write
```

---

# Step 5: Configure Trunk Ports

## S0 Trunk Ports

Assumption:
```text
S0 Fa0/1 → Router R1
S0 Fa0/2 → S1
S0 Fa0/3 → S2
```

```bash
conf t
interface range fa0/1-3
no shutdown
switchport mode trunk
switchport trunk native vlan 99
exit
end
write
```

---

## S1 Trunk Port

Assumption:
```text
S1 Fa0/1 → S0
```

```bash
conf t
interface fa0/1
no shutdown
switchport mode trunk
switchport trunk native vlan 99
exit
end
write
```

---

## S2 Trunk Port

Assumption:
```text
S2 Fa0/1 → S0
```

```bash
conf t
interface fa0/1
no shutdown
switchport mode trunk
switchport trunk native vlan 99
exit
end
write
```

---

# Step 6: Configure VLAN 99 Management IP

## S0

```bash
conf t
interface vlan 99
ip address 172.17.99.11 255.255.255.0
no shutdown
end
write
```

---

## S2

```bash
conf t
interface vlan 99
ip address 172.17.99.12 255.255.255.0
no shutdown
end
write
```

---

## S1

```bash
conf t
interface vlan 99
ip address 172.17.99.13 255.255.255.0
no shutdown
end
write
```

---

# Step 7: Configure Access Ports on S2

PCs are connected to S2:

```text
PC1 → S2 Fa0/11 → VLAN 10
PC2 → S2 Fa0/12 → VLAN 20
PC3 → S2 Fa0/13 → VLAN 30
```

```bash
conf t

interface fa0/11
no shutdown
switchport mode access
switchport access vlan 10
exit

interface fa0/12
no shutdown
switchport mode access
switchport access vlan 20
exit

interface fa0/13
no shutdown
switchport mode access
switchport access vlan 30
exit

end
write
```

---

# Step 8: Router-on-Stick Configuration on R1

> Use the actual router interface connected to S0.  
> In GNS3 it may be `fa0/1`. In Packet Tracer it may be `fa0/0` or `gi0/0`.

## R1 Configuration

```bash
enable
conf t
hostname r1
no ip domain-lookup

line console 0
password cisco
login
exit

line vty 0 15
password cisco
login
exit

enable secret class

interface fa0/1
no shutdown
exit

interface fa0/1.1
encapsulation dot1q 1
ip address 172.17.1.1 255.255.255.0
exit

interface fa0/1.10
encapsulation dot1q 10
ip address 172.17.10.1 255.255.255.0
exit

interface fa0/1.20
encapsulation dot1q 20
ip address 172.17.20.1 255.255.255.0
exit

interface fa0/1.30
encapsulation dot1q 30
ip address 172.17.30.1 255.255.255.0
exit

interface fa0/1.99
encapsulation dot1q 99 native
ip address 172.17.99.1 255.255.255.0
exit

end
write
```

---

## Packet Tracer Interface Note

If your router interface is `fa0/0`, use:

```bash
interface fa0/0
interface fa0/0.10
interface fa0/0.20
interface fa0/0.30
interface fa0/0.99
```

If your router interface is `gi0/0`, use:

```bash
interface gi0/0
interface gi0/0.10
interface gi0/0.20
interface gi0/0.30
interface gi0/0.99
```

---

# Step 9: Output Verification

## Switch Output Commands

Run on all switches:

```bash
show vlan brief
show interfaces trunk
show ip interface brief
```

### Expected Switch Output

```text
VLAN 10 active
VLAN 20 active
VLAN 30 active
VLAN 99 active

Fa0/11 access VLAN 10
Fa0/12 access VLAN 20
Fa0/13 access VLAN 30

Trunk ports are active
```

---

## Router Output Commands

Run on R1:

```bash
show ip interface brief
show running-config | section interface FastEthernet0/1
```

### Expected Router Output

```text
FastEthernet0/1.1      172.17.1.1      up up
FastEthernet0/1.10     172.17.10.1     up up
FastEthernet0/1.20     172.17.20.1     up up
FastEthernet0/1.30     172.17.30.1     up up
FastEthernet0/1.99     172.17.99.1     up up
```

---

## Ping Test from PCs

### From PC1

```bash
ping 172.17.20.10
ping 172.17.30.10
ping 172.17.99.1
```

### From PC2

```bash
ping 172.17.10.10
ping 172.17.30.10
```

### From PC3

```bash
ping 172.17.10.10
ping 172.17.20.10
```

### Expected Ping Output

```text
Reply from 172.17.20.10
Reply from 172.17.30.10
Success rate is 100 percent
```

---

# Executed Output Summary

```text
VLAN 10, VLAN 20, VLAN 30 and VLAN 99 were created successfully.
Trunk ports were configured successfully.
Access ports were assigned to VLANs successfully.
Router-on-stick subinterfaces were configured successfully.
Inter VLAN communication was verified using ping.
```

---

# Result

Practical No. 6 was successfully performed. VLANs were created and assigned to switch ports. Trunk links were configured between switches and router. Router-on-stick configuration was implemented using router subinterfaces. Communication between different VLANs was verified successfully using ping.

---

# GitHub Push Commands

```bash
git init
git add README.md
git commit -m "Add Practical 6 Inter VLAN Routing"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY-NAME.git
git push -u origin main
```
