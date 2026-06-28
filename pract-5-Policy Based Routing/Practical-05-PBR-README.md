# MSCIT Modern Networking
# Practical No. 5: Configure and Verify Path Control Using PBR

## Practical Name
**Policy Based Routing (PBR)**

---

## Aim
To configure and verify path control using Policy Based Routing (PBR) in a multi-router network topology.

---

## Software Used
- GNS3
- Cisco IOS Router
- NM-4T Module
- SuperPuTTY / Console Terminal
- Windows OS

---

## Topology Diagram

```text
              R1
        172.16.12.1      172.16.13.1
            /                 \
           /                   \
          /                     \
      R2 ----------- R3 ----------- R4
172.16.12.2    172.16.23.3   172.16.34.4
172.16.23.2    172.16.34.3

R4 Loopback0 = 192.168.4.1
R4 Loopback1 = 192.168.5.1
R1 Loopback0 = 192.168.1.1
```

---

## Cable Connection

```text
R1 Serial1/0  →  R2 Serial1/0
R1 Serial1/1  →  R3 Serial1/1
R2 Serial1/2  →  R3 Serial1/2
R3 Serial1/3  →  R4 Serial1/3
```

---

## IP Addressing Table

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | Serial1/0 | 172.16.12.1 | 255.255.255.0 |
| R1 | Serial1/1 | 172.16.13.1 | 255.255.255.0 |
| R1 | Loopback0 | 192.168.1.1 | 255.255.255.0 |
| R2 | Serial1/0 | 172.16.12.2 | 255.255.255.0 |
| R2 | Serial1/2 | 172.16.23.2 | 255.255.255.0 |
| R2 | Loopback0 | 192.168.2.2 | 255.255.255.0 |
| R3 | Serial1/1 | 172.16.13.3 | 255.255.255.0 |
| R3 | Serial1/2 | 172.16.23.3 | 255.255.255.0 |
| R3 | Serial1/3 | 172.16.34.3 | 255.255.255.0 |
| R3 | Loopback0 | 192.168.3.3 | 255.255.255.0 |
| R4 | Serial1/3 | 172.16.34.4 | 255.255.255.0 |
| R4 | Loopback0 | 192.168.4.1 | 255.255.255.0 |
| R4 | Loopback1 | 192.168.5.1 | 255.255.255.0 |

---

# Step 1: Router Configuration

## R1 Configuration

```bash
enable
conf t
hostname r1

int s1/0
ip address 172.16.12.1 255.255.255.0
bandwidth 128
no shutdown

int s1/1
ip address 172.16.13.1 255.255.255.0
bandwidth 64
no shutdown

int lo0
ip address 192.168.1.1 255.255.255.0

router eigrp 1
network 172.16.12.0 0.0.0.255
network 172.16.13.0 0.0.0.255
network 192.168.1.0 0.0.0.255
no auto-summary

end
write
```

---

## R2 Configuration

```bash
enable
conf t
hostname r2

int s1/0
ip address 172.16.12.2 255.255.255.0
bandwidth 128
no shutdown

int s1/2
ip address 172.16.23.2 255.255.255.0
bandwidth 128
no shutdown

int lo0
ip address 192.168.2.2 255.255.255.0

router eigrp 1
network 172.16.12.0 0.0.0.255
network 172.16.23.0 0.0.0.255
network 192.168.2.0 0.0.0.255
no auto-summary

end
write
```

---

## R3 Configuration

```bash
enable
conf t
hostname r3

int s1/1
ip address 172.16.13.3 255.255.255.0
bandwidth 64
no shutdown

int s1/2
ip address 172.16.23.3 255.255.255.0
bandwidth 128
no shutdown

int s1/3
ip address 172.16.34.3 255.255.255.0
bandwidth 64
no shutdown

int lo0
ip address 192.168.3.3 255.255.255.0

router eigrp 1
network 172.16.13.0 0.0.0.255
network 172.16.23.0 0.0.0.255
network 172.16.34.0 0.0.0.255
network 192.168.3.0 0.0.0.255
no auto-summary

end
write
```

---

## R4 Configuration

```bash
enable
conf t
hostname r4

int s1/3
ip address 172.16.34.4 255.255.255.0
bandwidth 64
no shutdown

int lo0
ip address 192.168.4.1 255.255.255.0

int lo1
ip address 192.168.5.1 255.255.255.0

router eigrp 1
network 172.16.34.0 0.0.0.255
network 192.168.4.0 0.0.0.255
network 192.168.5.0 0.0.0.255
no auto-summary

end
write
```

---

# Step 2: Before PBR Verification

Run on R4:

```bash
show ip route
ping 192.168.1.1
traceroute 192.168.1.1 source 192.168.4.1
traceroute 192.168.1.1 source 192.168.5.1
```

Expected ping output:

```text
!!!!!
Success rate is 100 percent (5/5)
```

Before PBR, traffic normally follows the EIGRP best path.

---

# Step 3: PBR Configuration on R3

Policy Based Routing is configured on R3.  
Traffic coming from source network `192.168.5.0/24` will be forced to use next-hop `172.16.13.1`.

```bash
enable
conf t

ip access-list standard pbr-acl
permit 192.168.5.0 0.0.0.255
exit

route-map r3-to-r1 permit
match ip address pbr-acl
set ip next-hop 172.16.13.1
exit

int s1/3
ip policy route-map r3-to-r1

end
write
```

---

# Step 4: Final Output Verification

## R3 Verification

```bash
show route-map
show ip policy
show running-config | section route-map
show running-config | include ip policy
```

Expected output:

```text
Policy routing matches: pbr-acl
Set clauses:
  ip next-hop 172.16.13.1

Interface Serial1/3
route-map r3-to-r1
```

---

## R4 Verification

```bash
traceroute 192.168.1.1 source 192.168.4.1
traceroute 192.168.1.1 source 192.168.5.1
```

Expected path:

```text
Source 192.168.4.1:
R4 → R3 → R2 → R1

Source 192.168.5.1:
R4 → R3 → R1
```

---

# Important Notes

If prompt is configuration mode:

```text
r3(config)#
```

Use `do` before show and ping commands:

```bash
do show route-map
do show ip policy
do traceroute 192.168.1.1 source 192.168.5.1
```

If prompt is privileged mode:

```text
r3#
```

Use direct commands:

```bash
show route-map
show ip policy
traceroute 192.168.1.1 source 192.168.5.1
```

---

# Executed Output Summary

```text
EIGRP routing configured successfully on all routers.
R4 successfully pinged R1 loopback 192.168.1.1.
PBR access-list pbr-acl created successfully.
Route-map r3-to-r1 created successfully.
Policy route-map applied on R3 Serial1/3.
Traffic from 192.168.5.0/24 used the forced next-hop 172.16.13.1.
Path control verified using traceroute.
```

---

# Result

Practical No. 5 was successfully performed. EIGRP routing was configured on all routers. Policy Based Routing was configured on R3 using an access-list and route-map. Traffic from `192.168.5.0/24` was forced to use path `R4 → R3 → R1`, while normal traffic used the EIGRP best path. Path control was verified successfully using traceroute.

---

# GitHub Push Commands

```bash
git init
git add README.md
git commit -m "Add Practical 5 Policy Based Routing"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY-NAME.git
git push -u origin main
```
