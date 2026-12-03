# DHCP Configuration Lab

## Project Overview
This project demonstrates how to configure a Dynamic Host Configuration Protocol (DHCP) server using Cisco Packet Tracer.

## Network Devices
 1 × Cisco 2911 Router (R1)
 1 × Cisco 2960 Switch (SW1)
 3 × PCs (PC1, PC2, PC3)

## Network Topology


                 R1
               G0/0
                 |
               Fa0/1
                SW1
          _______|_______
         |       |       |
       Fa0/2   Fa0/3   Fa0/4
         |       |       |
        PC1     PC2     PC3


## IP Addressing

| Device | IP Address |
|---|---|
| Router R1 | 192.168.1.1 |
| PC1 | DHCP |
| PC2 | DHCP |
| PC3 | DHCP |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 8.8.8.8 |

## DHCP Configuration

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

ip dhcp excluded-address 192.168.1.1 192.168.1.10

ip dhcp pool LAN_POOL
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit

end
write memory
```

## Verification Commands

```cisco
show ip dhcp binding
show ip dhcp pool
show ip interface brief
```

## Connectivity Testing

```bash
ping 192.168.1.1
```

## Learning Objectives
 Understand DHCP fundamentals.
 Configure DHCP on a Cisco router.
 Assign IP addresses automatically.
 Configure Default Gateway and DNS.
 Verify DHCP operation.
 Test network connectivity.

## Technologies Used
 Cisco Packet Tracer
 Cisco IOS
 DHCP
 IPv4 Networking

## Project Files
 DHCP_Lab.pkt
 README.md
 Network Topology Screenshots

## Author
Networking & Telecommunications Engineering Student

## Conclusion
This lab demonstrates successful DHCP configuration using a Cisco router, one switch, and three PCs. It provides practical experience in automatic IP address allocation and network connectivity testing.
