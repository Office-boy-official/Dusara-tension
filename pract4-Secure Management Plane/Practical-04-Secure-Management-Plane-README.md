# MSCIT Modern Networking
# Practical No. 4: Secure Management Plane

## Aim
To configure and verify secure management plane on routers using console password, VTY password, AUX security, password encryption, MOTD banner and Telnet access.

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
        R1 ---------------- R2 ---------------- R3
     10.1.1.1           10.1.1.2           10.2.2.3
     Lo0:192.168.1.1    10.2.2.2           Lo0:192.168.3.3
```

---

## Cable Connection

```text
R1 Serial1/0  →  R2 Serial1/0
R2 Serial1/1  →  R3 Serial1/1
```

---

## IP Addressing Table

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | Serial1/0 | 10.1.1.1 | 255.255.255.0 |
| R1 | Loopback0 | 192.168.1.1 | 255.255.255.0 |
| R2 | Serial1/0 | 10.1.1.2 | 255.255.255.0 |
| R2 | Serial1/1 | 10.2.2.2 | 255.255.255.0 |
| R3 | Serial1/1 | 10.2.2.3 | 255.255.255.0 |
| R3 | Loopback0 | 192.168.3.3 | 255.255.255.0 |

---

## R1 Configuration

```bash
enable
conf t
hostname r1

int s1/0
ip address 10.1.1.1 255.255.255.0
no shutdown

int lo0
ip address 192.168.1.1 255.255.255.0

ip route 0.0.0.0 0.0.0.0 10.1.1.2

security password min-length 10
enable secret class12345

line console 0
password ciscoconpass
exec-timeout 5 0
login
logging synchronous
exit

line vty 0 4
password ciscovtypass
exec-timeout 5 0
login
exit

line aux 0
no exec
exit

service password-encryption
banner motd $Unauthorized access not allowed$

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
ip address 10.1.1.2 255.255.255.0
no shutdown

int s1/1
ip address 10.2.2.2 255.255.255.0
no shutdown

ip route 192.168.1.0 255.255.255.0 10.1.1.1
ip route 192.168.3.0 255.255.255.0 10.2.2.3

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
ip address 10.2.2.3 255.255.255.0
no shutdown

int lo0
ip address 192.168.3.3 255.255.255.0

ip route 0.0.0.0 0.0.0.0 10.2.2.2

security password min-length 10
enable secret class12345

line console 0
password ciscoconpass
exec-timeout 5 0
login
logging synchronous
exit

line vty 0 4
password ciscovtypass
exec-timeout 5 0
login
exit

line aux 0
no exec
exit

service password-encryption
banner motd $Unauthorized access not allowed$

end
write
```

---

## Output Verification Commands

### R1 Output Check

```bash
show ip interface brief
show ip route
ping 192.168.3.3
show running-config | section line
show running-config | include enable secret
show running-config | include banner
show running-config | include service password-encryption
```

### Expected R1 Output

```text
Gateway of last resort is 10.1.1.2 to network 0.0.0.0

C    10.1.1.0 is directly connected, Serial1/0
C    192.168.1.0 is directly connected, Loopback0
S*   0.0.0.0/0 via 10.1.1.2

Success rate is 100 percent (5/5)
```

---

### R2 Output Check

```bash
show ip interface brief
show ip route
ping 192.168.1.1
ping 192.168.3.3
```

### Expected R2 Output

```text
C    10.1.1.0 is directly connected, Serial1/0
C    10.2.2.0 is directly connected, Serial1/1
S    192.168.1.0/24 via 10.1.1.1
S    192.168.3.0/24 via 10.2.2.3

Success rate is 100 percent (5/5)
```

---

### R3 Output Check

```bash
show ip interface brief
show ip route
ping 192.168.1.1
```

### Expected R3 Output

```text
Gateway of last resort is 10.2.2.2 to network 0.0.0.0

C    10.2.2.0 is directly connected, Serial1/1
C    192.168.3.0 is directly connected, Loopback0
S*   0.0.0.0/0 via 10.2.2.2

Success rate is 100 percent (5/5)
```

---

## Telnet Verification

Run this command on R3:

```bash
telnet 10.1.1.1
```

When password is asked, type:

```text
ciscovtypass
```

### Expected Telnet Output

```text
Trying 10.1.1.1 ... Open
Unauthorized access not allowed

User Access Verification

Password:
r1>
```

To enter privileged mode:

```bash
enable
```

Password:

```text
class12345
```

Expected:

```text
r1#
```

---

## Important Notes

If prompt is in configuration mode:

```text
r1(config)#
```

Use `do` before show and ping commands:

```bash
do show ip route
do ping 192.168.3.3
```

If prompt is privileged mode:

```text
r1#
```

Use direct commands:

```bash
show ip route
ping 192.168.3.3
```

---

## Executed Output Summary

```text
R1 to R3 ping: Success rate is 100 percent (5/5)
R2 to R1 ping: Success rate is 100 percent (5/5)
R3 to R1 ping: Success rate is 100 percent (5/5)
Telnet from R3 to R1: Successful
MOTD Banner: Unauthorized access not allowed
VTY Password: ciscovtypass
Enable Secret: class12345
```

---

## Result

Practical No. 4 was successfully performed. Static routing was configured between R1, R2 and R3. Console, VTY and AUX management access were secured. Password encryption and MOTD banner were configured. Connectivity and Telnet access were verified successfully.

---

## GitHub Push Commands

```bash
git init
git add README.md
git commit -m "Add Practical 4 Secure Management Plane"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY-NAME.git
git push -u origin main
```
