# Experiment 15: Implement Subnetting and Test IP Addressing Schemes Using Cisco Packet Tracer

## 1. Aim
To implement subnetting in a computer network using Cisco Packet Tracer and test IP addressing schemes by configuring IP addresses and verifying connectivity between devices.

## 2. Requirements
- Cisco Packet Tracer software
- 1 Router (2911)
- 2 Switches (2960)
- 4 PCs (`PC0`, `PC1`, `PC2`, `PC3`)
- Copper Straight-Through cables

## 3. Create the Network Topology
Connect the devices using Copper Straight-Through cables:

| Device 1 | Device 2 |
| --- | --- |
| `PC0` | `Switch0` |
| `PC1` | `Switch0` |
| `Switch0` | `Router0` (`GigabitEthernet0/0`) |
| `Router0` (`GigabitEthernet0/1`) | `Switch1` |
| `PC2` | `Switch1` |
| `PC3` | `Switch1` |

## 4. Calculate Subnetting
Consider the network: `192.168.1.0/24`

Divide it into **2 subnets** by borrowing **1 bit** from the host portion:
- **Original subnet mask:** `255.255.255.0` (`/24`)
- **New subnet mask:** `255.255.255.128` (`/25`)
- **Number of subnets:** `2`
- **Usable hosts per subnet:** `126`

### Subnet Details

| Details | Subnet 1 | Subnet 2 |
| --- | --- | --- |
| Network ID | `192.168.1.0` | `192.168.1.128` |
| First usable IP | `192.168.1.1` | `192.168.1.129` |
| Last usable IP | `192.168.1.126` | `192.168.1.254` |
| Broadcast IP | `192.168.1.127` | `192.168.1.255` |
| Subnet Mask | `255.255.255.128` | `255.255.255.128` |

## 5. Assign IP Addresses to PCs
Open each PC in Packet Tracer → **Desktop → IP Configuration** and enter:

| Device | IP Address | Subnet Mask | Default Gateway |
| --- | --- | --- | --- |
| `PC0` | `192.168.1.10` | `255.255.255.128` | `192.168.1.1` |
| `PC1` | `192.168.1.20` | `255.255.255.128` | `192.168.1.1` |
| `PC2` | `192.168.1.130` | `255.255.255.128` | `192.168.1.129` |
| `PC3` | `192.168.1.140` | `255.255.255.128` | `192.168.1.129` |

## 6. Configure the Router
Click **Router0 → CLI** and enter:

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.128
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.1.129 255.255.255.128
no shutdown
exit
end
write memory
```

The router now connects both subnets.

## 7. Test IP Addressing and Connectivity
1. Open **PC0 → Desktop → Command Prompt**:
   - Same subnet (`PC0` → `PC1`):
     ```text
     ping 192.168.1.20
     ```
   - Different subnet (`PC0` → `PC2`):
     ```text
     ping 192.168.1.130
     ```
2. Open **PC2 → Desktop → Command Prompt**:
   ```text
   ping 192.168.1.10
   ```
You should receive successful replies if the configuration is correct.

## 8. Verify Router Configuration
Click **Router0 → CLI** and enter:

```text
show ip interface brief
```

Both `GigabitEthernet0/0` and `GigabitEthernet0/1` should show:
- **Status:** `up`
- **Protocol:** `up`

## 9. Expected Result
- Two subnets were successfully created.
- IP addresses and subnet masks were assigned to all PCs.
- Router interfaces were configured.
- Communication between devices in the same subnet and across different subnets was verified using `ping`.

**Result:** Subnetting was successfully implemented and IP addressing schemes were tested using Cisco Packet Tracer.

## 10. Important Viva Questions
1. **What is subnetting?**  
   Subnetting is the process of dividing a large network into smaller networks.
2. **What is an IP address?**  
   An IP address is a unique logical address assigned to a device on a network.
3. **What is a subnet mask?**  
   A subnet mask identifies the network portion and host portion of an IP address.
4. **What is the use of a default gateway?**  
   It allows devices to communicate with devices on other networks.
5. **What is the use of the `ping` command?**  
   It checks connectivity between two network devices.
6. **What is the difference between `/24` and `/25`?**  
   `/24` provides 254 usable host addresses, whereas `/25` provides 126 usable host addresses per subnet.

> **Exam Tip:** Remember the three main steps—calculate the subnet addresses, assign IP addresses to PCs and configure the router, and use `ping` to verify connectivity.
