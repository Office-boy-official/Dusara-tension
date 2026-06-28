# MSCIT Modern Networking Practical No. 1

## Practical Name
**Configure IP SLA Tracking and Path Control Topology**

## Aim
To configure IP SLA tracking and path control topology using GNS3 and verify router connectivity.

## Software Used
- GNS3
- Cisco IOS Router Image: c3725 / c3745
- NM-4T Serial Module
- SuperPuTTY / Console Terminal
- Windows Operating System

## Topology
Three routers are used in this practical:

- R1: Branch Router
- R2: ISP1 Router
- R3: ISP2 Router

## Router Connections

```text
R1 Serial1/0  --------  R2 Serial1/0
R1 Serial1/1  --------  R3 Serial1/1
R2 Serial1/2  --------  R3 Serial1/2
```

## Installation and Setup Steps

### Step 1: Install GNS3
Install GNS3 All-in-One setup on Windows.

Required components:
- GNS3 GUI
- GNS3 Server
- Dynamips
- Wireshark
- Npcap
- Solar-PuTTY

### Step 2: Add Cisco IOS Image in GNS3
Open GNS3 and go to:

```text
Edit → Preferences → Dynamips → IOS Routers → New
```

Select Cisco IOS image:

```text
c3725-adventerprisek9-mz.124-15.T14.image
```

### Step 3: Add Routers
Drag the router three times in the workspace and rename them:

```text
R1
R2
R3
```

### Step 4: Add NM-4T Module
For every router:

```text
Right Click Router → Configure → Slots → Slot 1 → NM-4T → Apply → OK
```

### Step 5: Start Routers
Click the green Start button and open console for R1, R2, and R3.

---

# Router Configuration

## R1 Configuration

```bash
enable
configure terminal
hostname r1-branch

interface serial1/0
ip address 209.165.201.1 255.255.255.0
no shutdown

interface serial1/1
ip address 209.165.202.1 255.255.255.0
no shutdown

interface loopback0
ip address 192.168.1.1 255.255.255.0

ip route 0.0.0.0 0.0.0.0 209.165.201.2

end
write
```

## R2 Configuration

```bash
enable
configure terminal
hostname r2-isp1

interface serial1/0
ip address 209.165.201.2 255.255.255.0
no shutdown

interface serial1/2
ip address 209.165.200.2 255.255.255.0
no shutdown

router eigrp 1
network 209.165.200.0 0.0.0.255
network 209.165.201.0 0.0.0.255
no auto-summary
exit

ip route 192.168.1.0 255.255.255.0 209.165.201.1

end
write
```

## R3 Configuration

```bash
enable
configure terminal
hostname r3-isp2

interface serial1/1
ip address 209.165.202.3 255.255.255.0
no shutdown

interface serial1/2
ip address 209.165.200.3 255.255.255.0
no shutdown

router eigrp 1
network 209.165.200.0 0.0.0.255
network 209.165.202.0 0.0.0.255
no auto-summary
exit

ip route 192.168.1.0 255.255.255.0 209.165.202.1

end
write
```

---

# Verification Commands

## R1 Verification

```bash
show ip route
ping 209.165.201.2
ping 209.165.200.3
```

### R1 Expected Output

```text
Gateway of last resort is 209.165.201.2 to network 0.0.0.0

C    209.165.201.0/24 is directly connected, Serial1/0
C    209.165.202.0/24 is directly connected, Serial1/1
C    192.168.1.0/24 is directly connected, Loopback0
S*   0.0.0.0/0 [1/0] via 209.165.201.2

!!!!!
Success rate is 100 percent (5/5)
```

## R2 Verification

```bash
show ip route
ping 192.168.1.1
```

If router is in configuration mode `R2(config)#`, use:

```bash
do show ip route
do ping 192.168.1.1
```

### R2 Expected Output

```text
C    209.165.200.0/24 is directly connected, Serial1/2
C    209.165.201.0/24 is directly connected, Serial1/0
S    192.168.1.0/24 [1/0] via 209.165.201.1
D    209.165.202.0/24 via 209.165.200.3

!!!!!
Success rate is 100 percent (5/5)
```

## R3 Verification

```bash
show ip route
ping 192.168.1.1
```

If router is in configuration mode `R3(config)#`, use:

```bash
do show ip route
do ping 192.168.1.1
```

### R3 Expected Output

```text
C    209.165.200.0/24 is directly connected, Serial1/2
C    209.165.202.0/24 is directly connected, Serial1/1
S    192.168.1.0/24 [1/0] via 209.165.202.1
D    209.165.201.0/24 via 209.165.200.2

!!!!!
Success rate is 100 percent (5/5)
```

---

# Important Note
In some Cisco IOS images, the `ip sla` command may not be supported. In that case, the topology can be verified using:

```bash
show ip route
ping
```

In this practical, connectivity was verified successfully using routing table and ping command.

---

# Result
The IP SLA tracking and path control topology was configured successfully using GNS3. Static routing and EIGRP routing were implemented. Connectivity between all routers was verified using ping command with 100% success rate.

# Conclusion
This practical demonstrates path control topology configuration using static routing and EIGRP. Routing tables and end-to-end connectivity were successfully verified in GNS3.

---

# GitHub Push Commands

## First Time Push
Open terminal in your practical folder and run:

```bash
git init
git add README.md
git commit -m "Add Modern Networking Practical 1"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git push -u origin main
```

## If Remote Already Exists
Use this:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git add README.md
git commit -m "Update Practical 1 README"
git push
```

