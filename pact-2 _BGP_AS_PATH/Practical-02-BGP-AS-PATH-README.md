# MSCIT Modern Networking
## Practical No. 2: Implementation of BGP using AS_PATH Attribute

## Aim
To implement Border Gateway Protocol (BGP) using AS_PATH attribute in GNS3 and verify connectivity between different autonomous systems.

## Software Used
- GNS3
- Cisco IOS Router Image
- Cisco Router c3725 / c3745
- NM-4T Module
- SuperPuTTY / Console Terminal
- Windows OS

## Topology
Three routers are used:

```text
        R1
       /  \
      /    \
    R2      R3
```

## Autonomous System Details

| Router | AS Number | Loopback Network |
|--------|-----------|------------------|
| R1 | AS 100 | 10.1.1.0/24 |
| R2 | AS 200 | 10.2.2.0/24 |
| R3 | AS 300 | 10.3.3.0/24 |

## IP Addressing Table

| Router | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| R1 | Serial1/0 | 192.168.1.1 | 255.255.255.0 |
| R1 | Serial1/1 | 172.24.1.1 | 255.255.255.0 |
| R1 | Loopback0 | 10.1.1.1 | 255.255.255.0 |
| R2 | Serial1/0 | 192.168.1.2 | 255.255.255.0 |
| R2 | Loopback0 | 10.2.2.2 | 255.255.255.0 |
| R3 | Serial1/1 | 172.24.1.3 | 255.255.255.0 |
| R3 | Loopback0 | 10.3.3.3 | 255.255.255.0 |

## Step 1: Create Topology in GNS3

1. Open GNS3.
2. Add three Cisco routers: R1, R2, and R3.
3. Add NM-4T module in each router.
4. Stop and start routers after adding NM-4T.

## Step 2: Connect Routers

```text
R1 Serial1/0  ----  R2 Serial1/0
R1 Serial1/1  ----  R3 Serial1/1
```

## Step 3: Check Interfaces

Run this command on every router:

```bash
show ip interface brief
```

Serial interfaces should be visible before configuration.

---

# Router Configuration

## R1 Configuration

```bash
enable
conf t
hostname R1

int s1/0
ip address 192.168.1.1 255.255.255.0
no shutdown

int s1/1
ip address 172.24.1.1 255.255.255.0
no shutdown

int lo0
ip address 10.1.1.1 255.255.255.0

router bgp 100
neighbor 192.168.1.2 remote-as 200
neighbor 172.24.1.3 remote-as 300
network 10.1.1.0 mask 255.255.255.0

end
write
```

## R2 Configuration

```bash
enable
conf t
hostname R2

int s1/0
ip address 192.168.1.2 255.255.255.0
no shutdown

int lo0
ip address 10.2.2.2 255.255.255.0

router bgp 200
neighbor 192.168.1.1 remote-as 100
network 10.2.2.0 mask 255.255.255.0

end
write
```

## R3 Configuration

```bash
enable
conf t
hostname R3

int s1/1
ip address 172.24.1.3 255.255.255.0
no shutdown

int lo0
ip address 10.3.3.3 255.255.255.0

router bgp 300
neighbor 172.24.1.1 remote-as 100
network 10.3.3.0 mask 255.255.255.0

end
write
```

---

# Output Verification

6) Verification Commands
After configuration, wait 30-60 seconds for BGP convergence.

R1 Output Check

```bash

show ip interface brief
show ip bgp summary
show ip route
ping 10.2.2.2 source lo0
ping 10.3.3.3 source lo0
```


R2 Output Check

```bash

show ip bgp summary
show ip route
ping 10.1.1.1 source lo0
ping 10.3.3.3 source lo0
```

```bash

R3 Output Check
show ip bgp summary
show ip route
ping 10.1.1.1 source lo0
ping 10.2.2.2 source lo0
```

## Check BGP Neighbor

Run on all routers:

```bash
show ip bgp summary
```

Expected output should show BGP neighbor state as established.

## Check Routing Table

Run on all routers:

```bash
show ip route
```

BGP routes should be visible with code `B`.

## Ping Test

### R1

```bash
ping 10.2.2.2 source lo0
ping 10.3.3.3 source lo0
```

### R2

```bash
ping 10.1.1.1 source lo0
ping 10.3.3.3 source lo0
```

### R3

```bash
ping 10.1.1.1 source lo0
ping 10.2.2.2 source lo0
```

## Expected Output

```text
!!!!!
Success rate is 100 percent (5/5)
```

---

## Result

BGP using AS_PATH attribute was successfully configured in GNS3. Three routers were configured in different autonomous systems and BGP neighbor relationships were established. Connectivity between loopback networks was verified using ping command.

## Conclusion

This practical demonstrated how BGP exchanges routes between different autonomous systems. The AS_PATH attribute helps BGP identify the path taken by routes across multiple autonomous systems.
