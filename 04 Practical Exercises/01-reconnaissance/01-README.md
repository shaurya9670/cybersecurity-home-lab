# Reconnaissance

## 1. Introduction

Reconnaissance is the initial phase of ethical hacking and penetration testing. It involves gathering information about a target system, network, or organization to understand its infrastructure, identify potential entry points, and prepare for further security assessments.

In this cybersecurity home lab, reconnaissance is performed against **Metasploitable 2**, an intentionally vulnerable Linux virtual machine, using **Kali Linux** as the attacking machine.

The objective is to understand the target machine's network environment, discover active hosts, identify open ports, examine running services, and explore the web applications available on the target system.

This phase establishes the foundation for subsequent practical exercises, including vulnerability assessment, exploitation, and web application security testing.

## 2. Objectives

The main objectives of the reconnaissance phase are:

- Identify the attacking machine and target machine.
- Collect basic network information, including IP and MAC addresses.
- Understand the network configuration and identify the target subnet.
- Discover active hosts within the lab network.
- Identify open ports and their associated protocols.
- Detect running services and their versions.
- Identify the operating system of the target machine.
- Discover web servers and available web applications hosted by Metasploitable 2.
- Gather information required for further vulnerability assessment.

## 3. Types of Reconnaissance

Reconnaissance is broadly classified into two types:

### 3.1 Passive Reconnaissance

Passive reconnaissance involves gathering information about a target without directly interacting with its systems or network infrastructure.

**Examples:**
- Searching publicly available information.
- Examining domain registration details.
- Gathering information from public websites.
- Researching publicly available technical information.

### 3.2 Active Reconnaissance

Active reconnaissance involves directly interacting with the target system or network to collect technical information.

**Examples:**
- Host discovery.
- Network scanning.
- Port scanning.
- Service and version detection.
- Operating system detection.
- Web server and application discovery.

**Note:** The practical exercises in this home lab primarily focus on active reconnaissance because the target is an intentionally vulnerable virtual machine operating in a controlled environment.

## 4. Lab Environment

The reconnaissance activities are performed using the following lab components:

| Component | Description |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization Platform | Oracle VirtualBox |
| Primary Tool | Nmap |
| Supporting Tools | Linux Terminal, Ping, Curl, Web Browser |
| Network Environment | Isolated Virtual Lab |

Kali Linux is used to perform information gathering and network scanning, while Metasploitable 2 acts as the target machine against which the reconnaissance activities are conducted.

## 5. Tools and Technologies Used

The following tools and commands are used throughout this phase:

| Tool / Command | Purpose |
|---|---|
| Nmap | Host discovery, port scanning and service detection |
| ip addr | Identifying network interfaces and IP addresses |
| ip route | Examining routing information |
| ifconfig | Identifying network configuration |
| ping | Checking network connectivity |
| ip neigh | Viewing neighbour and ARP information |
| Curl | Examining HTTP responses and headers |
| Web Browser | Exploring available web applications |

## 6. Practical Exercises

The reconnaissance phase is divided into the following practical exercises:

### 6.1 Target Identification

Collecting basic information about Kali Linux and Metasploitable 2, including their IP addresses, MAC addresses, network interfaces, and hostname.

### 6.2 Network Discovery

Examining the lab network configuration, identifying the network subnet, and understanding the communication environment between the virtual machines.

### 6.3 Host Discovery

Identifying active devices on the lab network and verifying the availability of the Metasploitable 2 target using network discovery techniques.

### 6.4 Port Scanning

Scanning the target machine to identify open, closed, and filtered ports and understanding the services associated with discovered ports.

### 6.5 Service and Version Detection

Identifying services running on open ports and determining their software versions using Nmap service detection.

### 6.6 Operating System Detection

Using OS fingerprinting techniques to identify the operating system running on the target machine.

### 6.7 Web Application Discovery

Exploring the web server hosted by Metasploitable 2 and identifying its intentionally vulnerable web applications, such as DVWA, Mutillidae, and phpMyAdmin.

## 7. Expected Outcomes

After completing the reconnaissance phase, the following information will be collected:

- Basic identification details of the attacking and target machines.
- Network configuration and subnet information.
- Active hosts discovered within the lab network.
- Open ports and associated protocols.
- Running services and their versions.
- Operating system identification results.
- Web server information and available web applications.

The collected information will provide a better understanding of the target machine and help determine areas that require further security assessment.

## 8. Scope and Limitations

All reconnaissance activities are conducted exclusively within the authorized VirtualBox home lab environment.

Metasploitable 2 is used as an intentionally vulnerable target for educational and practical purposes.

The activities in this folder are limited to information gathering, host discovery, network scanning, service identification, operating system detection, and web application discovery.

Actual vulnerability exploitation and web application attacks are documented separately in their respective practical exercise folders.

