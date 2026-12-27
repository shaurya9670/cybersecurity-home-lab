# Host Discovery

## 1. Overview

Host discovery is an important activity during the reconnaissance phase of penetration testing. It involves identifying active devices (hosts) within a network and determining which systems are reachable for further security assessment.

In this practical exercise, host discovery is performed using Kali Linux against the VirtualBox home lab network containing Metasploitable 2 as the target machine.

Nmap (Network Mapper) is used to identify active hosts within the lab network by examining their responses to network discovery probes.

The primary objective is to discover the Metasploitable 2 machine, verify its network availability, and collect basic information about the discovered hosts before proceeding to port scanning.

## 2. Objectives

- Understand the concept of host discovery.
- Identify active devices within the lab network.
- Discover the Metasploitable 2 target machine using Nmap.
- Verify the availability of the target machine.
- Identify IP and MAC address information of discovered hosts, where available.
- Understand different host discovery techniques.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Discover active hosts within a network. |
| Ping | Verify network connectivity. |
| Linux Terminal | Execute discovery commands and examine results. |

## 4. Practical Implementation

### 4.1 Verifying Target Connectivity

Before performing host discovery, verify that Kali Linux can communicate with Metasploitable 2.

Execute the following command in Kali Linux:

**Command:**

```bash
ping <target-ip>
```

```bash
ping 192.168.56.101
```

**Explanation:**

The `ping` command sends ICMP Echo Request packets to the target machine and checks whether it responds with ICMP Echo Reply packets.

Successful responses indicate that the target is reachable through the network.

**Information to observe:**

- Target IP address.
- Successful or unsuccessful responses.
- Packet loss percentage.
- Round-trip response time.

![Target Connectivity Test](Screenshots5/kali-ping.png)

### 4.2 Discovering Active Hosts Using Nmap

Now perform host discovery across the lab network to identify active devices.

First, identify the correct network subnet using the routing information collected in the previous practical.

Execute the following command:

**Command:**

```bash
nmap -sn <network-subnet>
```

```bash
nmap -sn 192.168.56.0/24
```

**Explanation:**

The `-sn` option instructs Nmap to perform host discovery without conducting a port scan.

It examines the specified network range to identify hosts that appear to be active or reachable.

The scan may use different discovery probes depending on the network environment and privileges.

**Information to observe:**

- Number of hosts discovered.
- IP addresses of active hosts.
- MAC addresses, when available.
- Network device information, when available.

![Nmap Host Discovery](Screenshots5/nmap-host-scan.png)

### 4.3 Discovering a Specific Target Host

After discovering the active devices, perform host discovery specifically against Metasploitable 2.

**Command:**

```bash
nmap -sn <target-ip>
```

```bash
nmap -sn 192.168.56.101
```

**Explanation:**

This command checks whether the specified target host appears to be reachable without performing a port scan.

It helps confirm the presence of Metasploitable 2 within the lab network.

**Information to observe:**

- Target host status.
- Target IP address.
- MAC address, if available.
- Network interface or vendor information, if detected.

![Specific Target Discovery](Screenshots5/nmap-specific-host-scan.png)

## 5. Understanding Nmap Host Discovery Results

Nmap provides information about discovered hosts in its scan output.

Common terms include:

| Term | Description |
|---|---|
| Host is up | The host appears to be reachable. |
| Host is down | The host did not respond to the discovery probes. |
| MAC Address | Hardware address of the network interface, when available. |
| Latency | Approximate network response time. |
| Host Discovery | Process of identifying active devices without scanning their ports. |

**Note:** A host reported as down is not necessarily offline. Firewalls, network filtering, or blocked discovery probes can prevent Nmap from detecting an active system.

## 6. Observation and Findings

After performing the host discovery activities, record the results in the following table.

| Parameter | Observation |
|---|---|
| Network Subnet | 255.255.255.0 |
| Total Hosts Discovered | 1 |
| Kali Linux IP | 192.168.56.103 |
| Metasploitable 2 IP | 192.168.56.101 |
| Target Status | Up |
| Target MAC Address | 08:00:27:a2:39:03 |
| Connectivity | Successful |

### Scan Results

Record the results of the different discovery techniques:

| Discovery Method | Result |
|---|---|
| ICMP Ping | ----192.168.56.101 ping statistics----  |
            | 21 packets transmitted, 21 received, 0% |
            |   loss, time 20630ms                    |
            | rtt min/avg/max/mdev = 0.878/4.165/8.887|
            |  /2.228ms                               |
| Nmap Network Discovery | 1 Host is up |<br>
| Specific Target Discovery | Host-192.168.56.101    | <br>
                            | Hostname-metasploitable|

## 7. Result

Host discovery was performed successfully using Kali Linux and Nmap within the VirtualBox home lab environment.

Active hosts within the specified network range were identified, and the availability of the Metasploitable 2 target machine was examined using different discovery techniques.

The discovered host information will be used in the next practical exercise to perform port scanning and identify accessible network services.

## 8. Conclusion

Host discovery is an essential reconnaissance activity that helps identify active devices within a network before conducting further security assessments.

Through this practical exercise, different host discovery techniques were performed using Nmap, including network-wide discovery, specific target discovery, and TCP SYN-based discovery.

The information collected provides the foundation for the next stage of reconnaissance, which involves identifying open ports and examining the services running on the target machine.
