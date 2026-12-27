# Network Discovery

## 1. Overview

Network discovery is an important activity during the reconnaissance phase of penetration testing. It involves examining the network environment to understand its configuration, identify network interfaces, determine IP addressing information, and understand how devices communicate within a network.

In this practical exercise, network discovery is performed within the VirtualBox cybersecurity home lab consisting of Kali Linux as the attacking machine and Metasploitable 2 as the target machine.

The objective is to examine the network configuration of both virtual machines, identify their network subnet, understand routing information, and verify the communication environment between them.

This information helps establish the network environment required for subsequent host discovery and network scanning activities.

## 2. Objectives

- Examine the network interfaces of Kali Linux and Metasploitable 2.
- Identify the IP addressing configuration.
- Determine the network subnet and subnet mask.
- Examine routing information and default gateway details.
- Identify neighbouring devices using the ARP neighbour table.
- Understand the communication environment between the virtual machines.

## 3. Tools and Commands Used

| Tool / Command | Purpose |
|---|---|
| `ip addr` | Displays network interfaces and IP addresses. |
| `ip route` | Displays routing table information. |
| `ip neigh` | Displays neighbouring devices and their MAC addresses. |
| `ifconfig` | Displays network interface configuration. |
| `ping` | Checks connectivity between virtual machines. |

## 4. Practical Implementation

### 4.1 Examining Network Interfaces in Kali Linux

First, start the Kali Linux virtual machine and open the terminal.

Execute the following command:

**Command:**

```bash
ip addr
```

**Explanation:**

The `ip addr` command displays information about all available network interfaces on the system, including their IP addresses, MAC addresses, and operational status.

It helps identify the network interface through which Kali Linux communicates with other devices in the lab network.

**Information to observe:**

- Network interface names.
- Assigned IPv4 addresses.
- MAC addresses.
- Interface status.
- Subnet prefix length.

![Kali Linux Network Interfaces](Screenshots5/kali-ip.png)

### 4.2 Examining Network Interfaces in Metasploitable 2

Start the Metasploitable 2 virtual machine and log in to its terminal.

Execute the following command:

**Command:**

```bash
ifconfig
```

**Explanation:**

The `ifconfig` command displays the network interface configuration of Metasploitable 2.

It provides information about the assigned IP address, subnet mask, MAC address, and network interface status.

**Information to observe:**

- Network interface name.
- Assigned IP address.
- Subnet mask.
- MAC address.
- Interface status.

![Metasploitable 2 Network Interfaces](Screenshots5/metasploitable2-ip.png)

### 4.3 Identifying Network and Routing Information

After examining the network interfaces, identify the routing information of Kali Linux.

**Command:**

```bash
ip route
```

**Explanation:**

The `ip route` command displays the system's routing table. It provides information about how network traffic is directed towards different destinations.

It helps identify the connected network, available routes, and the default gateway, if configured.

**Information to observe:**

- Connected network subnet.
- Default gateway, if available.
- Network interface used for communication.
- Routing destination.

![Kali Linux Routing Information](Screenshots5/kali-route.png)

### 4.4 Examining the ARP Neighbour Table

Execute the following command in Kali Linux:

**Command:**

```bash
ip neigh
```

**Explanation:**

The `ip neigh` command displays the neighbour table maintained by the system. It contains information about devices on the local network that Kali Linux has recently communicated with or attempted to resolve.

The table can display IP addresses, associated MAC addresses, network interfaces, and neighbour states.

**Information to observe:**

- Neighbour IP addresses.
- Associated MAC addresses.
- Network interfaces.
- Neighbour states such as REACHABLE, STALE, and INCOMPLETE.

**Screenshot:**

![ARP Neighbour Table](Screenshots5/kali-neigh.png)

### 4.5 Verifying Network Connectivity

To understand whether the two virtual machines can communicate with each other, perform a connectivity test.

Execute the following command in Kali Linux:

**Command:**

```bash
ping <target-ip>
```

**Explanation:**

The `ping` command sends ICMP Echo Request packets to the specified target and waits for ICMP Echo Reply packets.

Successful replies indicate that the target is reachable through the network.

To stop the continuous ping operation, press:

```text
CTRL + C
```

**Information to observe:**

- Whether the target responds.
- Packet transmission and reception.
- Packet loss percentage.
- Round-trip response time.

![Network Connectivity Test](Screenshots5/kali-ping.png)

## 5. Observation and Findings

After executing the above commands, record the collected network information in the following table.

| Parameter | Kali Linux | Metasploitable 2 |
|---|---|---|
| IP Address | 192.168.56.103 | 192.168.56.101 |
| MAC Address | 08:00:27:74:05:d8 | 08:00:27:a2:39:03 |
| Network Interface | Host-only Adapter | Host-only Adapter |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |

## 6. Result

The network configuration of Kali Linux and Metasploitable 2 was examined successfully.

The IP addressing information, network interfaces, routing details, and ARP neighbour information were collected. Network connectivity between the two virtual machines was also tested.

The collected information provides an understanding of the lab network environment and prepares the system for the next reconnaissance activity.

## 7. Conclusion

Network discovery helps understand the structure and configuration of the network before performing further security assessments.

Through this practical exercise, the network interfaces, IP addressing information, subnet details, routing information, and connectivity between Kali Linux and Metasploitable 2 were examined.

This information will be used in the next stage, **Host Discovery**, to identify active devices within the lab network.
