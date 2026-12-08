# Experiment 9: RIPv1 Routing in Cisco Packet Tracer

Reference: [SYCS CN Practical-5: RIPv1 in Cisco Packet Tracer 8.2 | MU Computer Network Practical-5](http://www.youtube.com/watch?v=7Br_lgdzXkM)

This setup builds a **3-router, 3-switch, 9-PC** topology (3 PCs per LAN) using **RIPv1**.

**Key Notes:**
- Router LAN interfaces use `.1` (`10.10.10.1`, `20.20.20.1`, `30.30.30.1`).
- In the RIP configuration, all 5 classful networks (`10.0.0.0` through `50.0.0.0`) are added on every router (in standard Cisco networking, you typically only advertise directly connected networks, though advertising all of them works in Packet Tracer).

---

## 1. Network Topology & IP Addressing Breakdown
All devices use the default Class A subnet mask (`255.0.0.0`):

| Network Segment | Devices | IP Address | Subnet Mask | Default Gateway |
| --- | --- | --- | --- | --- |
| **LAN 1 (`Router0`)** | `PC0`, `PC1`, `PC2` | `10.10.10.2`, `.3`, `.4` | `255.0.0.0` | `10.10.10.1` |
| | `Router0` (`Fa0/0`) | `10.10.10.1` | `255.0.0.0` | — |
| **LAN 2 (`Router1`)** | `PC3`, `PC4`, `PC5` | `20.20.20.2`, `.3`, `.4` | `255.0.0.0` | `20.20.20.1` |
| | `Router1` (`Fa0/0`) | `20.20.20.1` | `255.0.0.0` | — |
| **LAN 3 (`Router2`)** | `PC6`, `PC7`, `PC8` | `30.30.30.2`, `.3`, `.4` | `255.0.0.0` | `30.30.30.1` |
| | `Router2` (`Fa0/0`) | `30.30.30.1` | `255.0.0.0` | — |
| **WAN Link 1** | `Router0` (`Se2/0`) | `40.40.40.1` | `255.0.0.0` | N/A |
| | `Router1` (`Se2/0`) | `40.40.40.2` | `255.0.0.0` | N/A |
| **WAN Link 2** | `Router1` (`Se3/0`) | `50.50.50.1` | `255.0.0.0` | N/A |
| | `Router2` (`Se2/0`) | `50.50.50.2` | `255.0.0.0` | N/A |

---

## 2. PC Configuration (`Desktop > IP Configuration`)
Assign static IPs to the 9 PCs (3 per switch):

- **LAN 1 (`PC0`, `PC1`, `PC2`):** IPs `10.10.10.2`, `10.10.10.3`, `10.10.10.4` | Mask `255.0.0.0` | Gateway `10.10.10.1`
- **LAN 2 (`PC3`, `PC4`, `PC5`):** IPs `20.20.20.2`, `20.20.20.3`, `20.20.20.4` | Mask `255.0.0.0` | Gateway `20.20.20.1`
- **LAN 3 (`PC6`, `PC7`, `PC8`):** IPs `30.30.30.2`, `30.30.30.3`, `30.30.30.4` | Mask `255.0.0.0` | Gateway `30.30.30.1`

---

## 3. Router CLI Commands
Open the **CLI** tab on each `PT-Router` (`FastEthernet0/0`, `Serial2/0`, and `Serial3/0`) and run:

### `Router0` Commands
Configures LAN 1 (`Fa0/0`), Serial link to `Router1` (`Se2/0`), and RIPv1:

```text
enable
configure terminal
interface FastEthernet0/0
ip address 10.10.10.1 255.0.0.0
no shutdown
exit
interface Serial2/0
ip address 40.40.40.1 255.0.0.0
no shutdown
exit
router rip
network 10.0.0.0
network 20.0.0.0
network 30.0.0.0
network 40.0.0.0
network 50.0.0.0
exit
end
write memory
```

### `Router1` Commands
Configures LAN 2 (`Fa0/0`), both serial links (`Se2/0` and `Se3/0`), and RIPv1:

```text
enable
configure terminal
interface FastEthernet0/0
ip address 20.20.20.1 255.0.0.0
no shutdown
exit
interface Serial2/0
ip address 40.40.40.2 255.0.0.0
no shutdown
exit
interface Serial3/0
ip address 50.50.50.1 255.0.0.0
no shutdown
exit
router rip
network 10.0.0.0
network 20.0.0.0
network 30.0.0.0
network 40.0.0.0
network 50.0.0.0
exit
end
write memory
```

### `Router2` Commands
Configures LAN 3 (`Fa0/0`), Serial link to `Router1` (`Se2/0`), and RIPv1:

```text
enable
configure terminal
interface FastEthernet0/0
ip address 30.30.30.1 255.0.0.0
no shutdown
exit
interface Serial2/0
ip address 50.50.50.2 255.0.0.0
no shutdown
exit
router rip
network 10.0.0.0
network 20.0.0.0
network 30.0.0.0
network 40.0.0.0
network 50.0.0.0
exit
end
write memory
```

---

## 4. Verification
1. **Check the Routing Table:** Run `show ip route` in any router's CLI to confirm that routes to remote networks appear with an `R` prefix.
2. **Test Connectivity via Ping:** Open **Command Prompt** on `PC0` (`10.10.10.2`) and run:

```text
ping 20.20.20.2
```

*(The first packet typically times out while ARP resolves the MAC address; the remaining 3 packets should succeed.)*
