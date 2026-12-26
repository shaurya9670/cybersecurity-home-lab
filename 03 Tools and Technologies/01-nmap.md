# Nmap (Network Mapper)

## 1. Introduction

Nmap (Network Mapper) is an open-source network scanning and security auditing tool used to discover devices, identify open ports, detect running services, and gather information about network hosts.

It is widely used by cybersecurity professionals, penetration testers, and network administrators to understand network structures and identify potential security vulnerabilities.

In this cybersecurity home lab, Nmap is used from the Kali Linux virtual machine to scan the Metasploitable 2 virtual machine and identify its open ports, running services, and potential security weaknesses.

![Nmap Reference Picture](Screenshots4/nmap-comm.png)

## 2. Purpose of Nmap in the Home Lab

Nmap plays an important role in the reconnaissance and information-gathering phase of penetration testing.

The primary purposes of using Nmap in this lab are:

- To discover active devices on the virtual network.
- To identify open, closed, and filtered ports.
- To detect services running on open ports.
- To identify service versions.
- To perform basic operating system detection.
- To gather information about the target machine before conducting further security assessments.

## 3. Key Features of Nmap

**1. Host Discovery:** Identifies active devices connected to a network.

**2. Port Scanning:** Determines which ports are open, closed, or filtered on a target machine.

**3. Service Version Detection:** Identifies the applications and service versions running on open ports.

**4. Operating System Detection:** Attempts to identify the operating system of a target machine.

**5. Network Mapping:** Helps understand the structure of a network by discovering connected hosts.

**6. Nmap Scripting Engine (NSE):** Provides scripts to automate network discovery, service detection, and security-related checks.

## 4. Commonly Used Nmap Commands

The following commands are useful for performing basic network reconnaissance and scanning.

### 4.1 Basic Host Scan

```bash
nmap <target-ip>
```

Scans the most common TCP ports of the specified target IP address and reports their states.

### 4.2 Scan All TCP Ports

```bash
nmap -p- <target-ip>
```

Scans all 65,535 TCP ports of the target machine.

### 4.3 Service Version Detection

```bash
nmap -sV <target-ip>
```

Identifies the services running on open ports and attempts to determine their version information.

### 4.4 Operating System Detection

```bash
sudo nmap -O <target-ip>
```

Attempts to identify the operating system running on the target machine using network responses.

### 4.5 Aggressive Scan

```bash
nmap -A <target-ip>
```

Enables several advanced detection features, including OS detection, service version detection, default script scanning, and traceroute.

### 4.6 TCP SYN Scan

```bash
sudo nmap -sS <target-ip>
```

Performs a TCP SYN scan to identify open ports without completing the full TCP connection.

### 4.7 Network Discovery Scan

```bash
nmap -sn <network-range>
```

Discovers active hosts within a specified network range without performing a port scan.

### 4.8 Save Scan Results

```bash
nmap -oN scan-results.txt <target-ip>
```

Saves the scan results in a normal text file for future reference and documentation.

## 5. Understanding Nmap Port States

Nmap classifies scanned ports into different states based on the responses received.

| Port State | Description |
|---|---|
| Open | An application is actively accepting connections on the port. |
| Closed | The port is accessible, but no application is listening on it. |
| Filtered | Nmap cannot determine whether the port is open because packet filtering prevents a clear response. |
| Unfiltered | The port is accessible, but Nmap cannot determine whether it is open or closed. |
| Open\|Filtered | Nmap cannot determine whether the port is open or filtered. |
| Closed\|Filtered | Nmap cannot distinguish between a closed port and a filtered port. |

## 6. Practical Usage in the Home Lab

In this project, Nmap is used on Kali Linux to perform reconnaissance against the Metasploitable 2 virtual machine.

The practical workflow includes:

1. Start the Kali Linux and Metasploitable 2 virtual machines in VirtualBox.
2. Ensure both machines are connected to the recommended isolated lab network.
3. Identify the IP address of the Metasploitable 2 machine.
4. Open the terminal in Kali Linux.
5. Perform a basic Nmap scan against the target IP address.
6. Identify open ports and running services.
7. Perform service version detection to gather additional information.
8. Save the scan results for documentation and further analysis.

### Example Command

```bash
nmap -sV <Metasploitable-2-IP>
```

This command helps identify the services and their versions running on the Metasploitable 2 machine.

The collected information can be used in subsequent penetration-testing exercises to understand the target's exposed services and assess potential vulnerabilities.

## 7. Importance of Nmap in Penetration Testing

Nmap is an essential tool in penetration testing because it helps security professionals understand the attack surface of a target system.

It provides valuable information about exposed ports, running services, and network devices. This information helps testers decide which areas require further security assessment.

It is commonly used during the reconnaissance and scanning phases of the penetration-testing process.

## 8. Conclusion

Nmap is a powerful and widely used network scanning tool in cybersecurity. It helps identify active hosts, discover open ports, detect services, and gather important information about target systems.

In this cybersecurity home lab, Nmap provides the foundation for network reconnaissance and helps prepare the Metasploitable 2 machine for further penetration-testing exercises.

**Note:** All scanning activities in this project are performed only against intentionally vulnerable machines within an authorized and isolated virtual lab environment.
