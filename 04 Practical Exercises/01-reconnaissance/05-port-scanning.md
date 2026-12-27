# Port Scanning

## 1. Overview

Port scanning is an important phase of network reconnaissance used to identify open, closed, and filtered ports on a target machine. It helps determine which network communication endpoints are accessible and can provide an initial understanding of the services that may be running on the target.

In this practical exercise, Nmap is used from the Kali Linux machine to scan the Metasploitable 2 virtual machine. Since Metasploitable 2 is intentionally vulnerable, it provides multiple open ports that can be examined during the reconnaissance process.

The purpose of this exercise is limited to identifying port states. Detailed service and version identification will be covered in the next practical exercise.

## 2. Objectives

- Understand the concept of port scanning.
- Identify open, closed, and filtered ports.
- Perform basic TCP port scanning using Nmap.
- Scan all TCP ports on the target machine.
- Perform scanning on selected ports.
- Understand the difference between TCP and UDP port scanning.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Attacking and scanning machine |
| Metasploitable 2 | Intentionally vulnerable target machine |
| Nmap | Network and port scanning tool |
| Terminal | Executing scanning commands |

## 4. Target Information

Before starting the scan, ensure that both virtual machines are running and connected through the recommended isolated lab network.

| Parameter | Details |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.101 |
| Scanning Tool | Nmap |
| Scanning Type | TCP Port Scanning |

## 5. Practical Implementation

### Step 1: Verify Target Connectivity

Before performing port scanning, verify that the target machine is reachable from Kali Linux.

**Command:**

```bash
ping -c 4 192.168.56.101
```

**Explanation:**

- `ping` sends ICMP echo requests to the target.
- `-c 4` specifies that four packets should be sent.
- `192.168.56.101` represents the IP address of Metasploitable 2.

![Target Connectivity](Screenshots5/target-ping.png)

### Step 2: Perform a Basic Port Scan

Execute the following command to perform a basic TCP port scan against the target.

**Command:**

```bash
nmap 192.168.56.101
```

**Explanation:**

- `nmap` starts the Nmap scanning utility.
- `192.168.56.101` specifies the target machine.
- By default, Nmap scans the 1,000 most commonly used TCP ports.

**Observation:**

Nmap displays information about the scanned ports and their states, such as open, closed, or filtered.

![Port Scan](Screenshots5/port-scan.png)

### Step 3: Scan All TCP Ports

To examine all TCP ports on the target machine, use the following command.

**Command:**

```bash
nmap -p- 192.168.56.101
```

**Explanation:**

- `-p-` instructs Nmap to scan all 65,535 TCP ports.
- This scan can identify ports that are not included in the default 1,000-port scan.
- It may take longer than a basic scan.

**Observation:**

The output displays the TCP ports discovered during the scan, including any additional open ports that were not detected in the basic scan.

![TCP Scan](Screenshots5/tcp-scan.png)

### Step 4: Understand Port States

During scanning, Nmap identifies ports using different states.

| Port State | Meaning |
|---|---|
| Open | An application is accepting connections on the port. |
| Closed | The port is reachable, but no application is listening on it. |
| Filtered | Nmap cannot determine whether the port is open because packet filtering or other network restrictions prevent a clear response. |
| Open\|Filtered | Nmap cannot determine whether the port is open or filtered. |
| Closed\|Filtered | Nmap cannot distinguish between a closed port and a filtered port. |

These states help understand how the target machine is communicating over the network.

### Step 5: Perform a UDP Port Scan

TCP and UDP are two different transport-layer protocols. Nmap can also scan UDP ports to identify services that communicate using UDP.

**Command:**

```bash
sudo nmap -sU --top-ports 20 192.168.56.101
```

**Explanation:**

- `sudo` runs Nmap with elevated privileges.
- `-sU` performs a UDP scan.
- `--top-ports 20` scans the 20 most commonly used UDP ports.
- `192.168.56.101` specifies the target machine.

**Note:** UDP scanning can take longer than TCP scanning because many UDP services do not respond to probes. This step is optional for the current exercise.

![UDP Scan](Screenshots5/udp-scan.png)

## 6. Observation and Findings

Record the results obtained from the scans performed against Metasploitable 2.

### Basic Port Scan

| Parameter | Observation |
|---|---|
| Target IP Address | `192.168.56.101` |
| Scanning Command | `nmap 192.168.56.101` |
| Total Open Ports | `TCP + UDP = 28` |
| Closed Ports | `15` |
| Filtered Ports | `03` |

### All TCP Ports Scan

| Parameter | Observation |
|---|---|
| Scanning Command | `nmap -p- 192.168.56.101` |
| Total Open TCP Ports | `30` |
| Additional Ports Identified | `07` |

## 7. Result

Successfully performed port scanning against the Metasploitable 2 virtual machine using Nmap.

The exercise helped identify accessible TCP ports, examine different port states, and understand the process of scanning selected and complete port ranges. An optional UDP scan was also introduced to understand the difference between TCP and UDP scanning.

## 8. Conclusion

Port scanning is an essential part of network reconnaissance because it helps identify the communication ports exposed by a target machine.

Through this practical exercise, different Nmap scanning techniques were performed to examine the TCP and UDP ports of Metasploitable 2. The discovered ports provide useful information for the next stage of reconnaissance, where the services and their versions will be identified.

All scanning activities were performed within the isolated and authorized cybersecurity home lab environment.
