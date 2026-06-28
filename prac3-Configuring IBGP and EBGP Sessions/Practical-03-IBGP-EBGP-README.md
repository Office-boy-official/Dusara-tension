# MSCIT Modern Networking - Practical 03

## Practical Name
**Configuring IBGP and EBGP Sessions**

## Aim
To configure and verify IBGP and EBGP sessions using GNS3.

---

## Software Used
- GNS3
- Cisco IOS Router Image
- Cisco c3700/c3725 Router
- NM-4T Module
- Ethernet Interfaces
- SuperPuTTY / Console Terminal
- Windows OS

---

## Topology Overview

```text
                    AS 65100
               192.168.1.0/24
                    |
                   R1
              /           \
             / EBGP        \ EBGP
172.16.1.0/24               172.16.5.0/24
           /                 \
          R2 ---------------- R3
              10.10.10.0/24
                    IBGP
                  AS 65200
```

---

## Router Details

| Router | AS Number | Interfaces |
|---|---:|---|
| R1 | 65100 | f0/1, s1/0, s1/1 |
| R2 | 65200 | f0/0, f0/1, s1/0 |
| R3 | 65200 | f0/0, f0/1, s1/1 |

---

## Cable Connection

Connect routers in GNS3 as shown below:

```text
R1 Serial1/0  ----  R2 Serial1/0
R1 Serial1/1  ----  R3 Serial1/1
R2 FastEthernet0/0 ---- R3 FastEthernet0/0
```

Optional LAN side connection:

```text
R1 FastEthernet0/1 ---- SW1 / LAN 192.168.1.0
R2 FastEthernet0/1 ---- SW2 / LAN 192.168.2.0
R3 FastEthernet0/1 ---- SW3 / LAN 192.168.3.0
```

---

## Important GNS3 Setup

1. Add 3 routers: `R1`, `R2`, `R3`.
2. Add **NM-4T** module in every router.
3. Stop and start the routers after adding NM-4T.
4. Open console for all routers.
5. First verify serial interfaces:

```bash
show ip interface brief
```

If you are in config mode, use:

```bash
do show ip interface brief
```

---

# R1 Configuration

```bash
enable
conf t
hostname R1

int f0/1
ip address 192.168.1.1 255.255.255.0
no shutdown

int s1/0
ip address 172.16.1.1 255.255.255.0
no shutdown

int s1/1
ip address 172.16.5.1 255.255.255.0
no shutdown

router bgp 65100
network 192.168.1.0 mask 255.255.255.0
network 172.16.1.0 mask 255.255.255.0
network 172.16.5.0 mask 255.255.255.0
neighbor 172.16.1.2 remote-as 65200
neighbor 172.16.5.3 remote-as 65200

end
write
```

---

# R2 Configuration

```bash
enable
conf t
hostname R2

int f0/0
ip address 10.10.10.2 255.255.255.0
no shutdown

int f0/1
ip address 192.168.2.2 255.255.255.0
no shutdown

int s1/0
ip address 172.16.1.2 255.255.255.0
no shutdown

router ospf 1
network 10.10.10.0 0.0.0.255 area 0
network 192.168.2.0 0.0.0.255 area 1

router bgp 65200
redistribute ospf 1
network 172.16.1.0 mask 255.255.255.0
neighbor 172.16.1.1 remote-as 65100
neighbor 10.10.10.3 remote-as 65200

end
write
```

---

# R3 Configuration

```bash
enable
conf t
hostname R3

int f0/0
ip address 10.10.10.3 255.255.255.0
no shutdown

int f0/1
ip address 192.168.3.3 255.255.255.0
no shutdown

int s1/1
ip address 172.16.5.3 255.255.255.0
no shutdown

router ospf 1
network 10.10.10.0 0.0.0.255 area 0
network 192.168.3.0 0.0.0.255 area 2

router bgp 65200
redistribute ospf 1
network 172.16.5.0 mask 255.255.255.0
neighbor 172.16.5.1 remote-as 65100
neighbor 10.10.10.2 remote-as 65200

end
write
```

---

# Output Verification Commands

## R1 Output Check

```bash
show ip interface brief
show ip bgp summary
show ip route
ping 172.16.1.2
ping 172.16.5.3
```

## R2 Output Check

```bash
show ip interface brief
show ip ospf neighbor
show ip bgp summary
show ip route
ping 10.10.10.3
ping 172.16.1.1
```

## R3 Output Check

```bash
show ip interface brief
show ip ospf neighbor
show ip bgp summary
show ip route
ping 10.10.10.2
ping 172.16.5.1
```

---

## Expected Interface Output

R1 should show:

```text
FastEthernet0/1     192.168.1.1     up     up
Serial1/0           172.16.1.1      up     up
Serial1/1           172.16.5.1      up     up
```

R2 should show:

```text
FastEthernet0/0     10.10.10.2      up     up
FastEthernet0/1     192.168.2.2     up     up
Serial1/0           172.16.1.2      up     up
```

R3 should show:

```text
FastEthernet0/0     10.10.10.3      up     up
FastEthernet0/1     192.168.3.3     up     up
Serial1/1           172.16.5.3      up     up
```

---

## Expected BGP Output

Run:

```bash
show ip bgp summary
```

Expected result:

```text
Neighbor        V    AS     State/PfxRcd
172.16.1.2      4    65200  <number>
172.16.5.3      4    65200  <number>
```

Important:
- `Active` should not appear.
- `Idle` should not appear.
- Last column should show route count or established state.

---

## Expected OSPF Output

Run on R2 and R3:

```bash
show ip ospf neighbor
```

Expected result:

```text
Neighbor ID     Pri   State      Dead Time   Address      Interface
<neighbor-ip>   1     FULL/DR    00:00:xx    10.10.10.x   FastEthernet0/0
```

---

## Expected Ping Output

```text
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos...
!!!!!
Success rate is 100 percent (5/5)
```

---

## Final Result

Practical No. 3 was successfully performed in GNS3.  
IBGP and EBGP sessions were configured using BGP AS 65100 and AS 65200.  
OSPF was configured inside AS 65200.  
BGP neighbors and routing tables were verified using show commands.  
Connectivity was tested successfully using ping command.

---

# GitHub Push Commands

Use these commands to push this practical to GitHub:

```bash
git init
git add README.md
git commit -m "Add Practical 03 IBGP and EBGP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git push -u origin main
```

If remote already exists, use:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git push -u origin main
```

---

## Folder Name Suggestion

```text
Practical-03-IBGP-EBGP
```
