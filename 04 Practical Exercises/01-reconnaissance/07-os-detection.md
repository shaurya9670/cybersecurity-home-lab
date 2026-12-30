# Operating System Detection

## 1. Introduction

Operating System (OS) Detection is the process of identifying the operating system running on a target machine, such as Linux, Windows, or macOS.

It is an important part of reconnaissance because different operating systems have different configurations, network behaviors, services, and security vulnerabilities.

In penetration testing, identifying the target operating system helps security professionals understand the target environment and select appropriate tools and testing techniques.

In this home lab project, OS detection is performed using **Nmap** from Kali Linux against the intentionally vulnerable **Metasploitable 2** virtual machine.

## 2. Objectives

- Identify the operating system running on a target machine.
- Understand how Nmap performs OS fingerprinting.
- Learn the different methods of OS detection.
- Analyze network responses to identify operating system characteristics.
- Perform practical OS detection in a controlled virtual environment.

## 3. Types of OS Detection

### 3.1 Active OS Detection

Active OS detection involves sending specially crafted network packets to a target machine and analyzing its responses.

Nmap uses different TCP, UDP, and ICMP probes to identify characteristics of the target's networking stack.

Different operating systems respond differently to these probes, allowing Nmap to estimate the operating system.

**Example:**

```bash
sudo nmap -O <target-ip>
```

### 3.2 Passive OS Detection

Passive OS detection identifies the operating system by observing existing network traffic without actively sending probes to the target.

It analyzes characteristics such as:

- TCP Initial Window Size
- IP Time To Live (TTL)
- TCP options and their ordering
- Packet structure
- TCP timestamp behavior

Passive OS fingerprinting is commonly used in network monitoring and traffic analysis.

## 4. Tools Required

| Tool | Purpose |
|---|---|
| Kali Linux | Machine used to perform OS detection |
| Nmap | Operating system fingerprinting |
| Metasploitable 2 | Intentionally vulnerable target |
| VirtualBox | Virtual lab environment |

## 5. Practical Implementation

### Perform OS Detection Using Nmap

Execute the following command:

```bash
sudo nmap -O 192.168.56.101
```

**Command Explanation:**

- `sudo`: Runs Nmap with administrative privileges.
- `nmap`: Starts the Nmap scanning tool.
- `-O`: Enables operating system detection.
- `<target-ip>`: Specifies the target machine.

Nmap sends multiple probes to the target and compares the responses against its OS fingerprint database.

## 6. Understanding OS Detection Results

After executing the OS detection command, Nmap displayed the following output:

```text
OS details: Linux 2.6.X
Network Distance: 1 hop
```

![Operating System Detection](Screenshots5/os-detection.png)

| Parameter | Description |
|---|---|
| Running | Identified operating system family |
| OS Details | Estimated operating system and version |
| OS CPE | Common Platform Enumeration identifier |
| Network Distance | Estimated number of network hops |
| OS Accuracy | Confidence percentage when displayed |

**Important:** OS detection provides an estimate rather than absolute confirmation. Firewalls, packet filtering, virtualization, and network configurations may affect its accuracy.

## 7. Understanding OS Fingerprinting

OS fingerprinting is the technique used to identify an operating system by analyzing its network communication behavior.

Nmap examines several characteristics:

### 7.1 TTL (Time To Live)

TTL determines how many network hops a packet can travel before being discarded.

Different operating systems often use different initial TTL values.

### 7.2 TCP Window Size

The TCP window size indicates how much data a system is willing to receive before requiring acknowledgment.

Different operating systems may use different default window sizes.

### 7.3 TCP Options

TCP options provide additional information during TCP communication.

The types, values, and ordering of TCP options can help distinguish operating systems.

### 7.4 IP Identification (IP ID)

The IP ID field is used to identify IP packets during fragmentation and reassembly.

Its behavior can provide additional information for OS fingerprinting.

### 7.5 TCP Flags

TCP flags control different aspects of TCP communication.

Nmap analyzes how the target responds to specially crafted packets to identify differences in networking stack implementations.

## 8. Practical Observation

During this practical, Kali Linux is used to perform OS detection against the Metasploitable 2 virtual machine.

Record the actual results obtained from your scan:

| Parameter | Observation |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.101 |
| Tool Used | Nmap |
| Command Used | ` nmap -O 192.168.56.101` |
| Detected Operating System | Linux 2.6.9 - 2.6.33 |

## 9. Importance of OS Detection in Cybersecurity

OS detection plays an important role in reconnaissance and penetration testing.

Its major applications include:

1. **Vulnerability Assessment:** Helps identify potential vulnerabilities associated with specific operating systems and versions.
2. **Penetration Testing:** Helps testers select appropriate testing tools and techniques.
3. **Security Auditing:** Helps identify outdated or unsupported operating systems.
4. **Network Inventory:** Helps administrators identify operating systems running across a network.
5. **Security Monitoring:** Helps identify unexpected devices and operating systems within an environment.

## 10. Precautions

- Perform OS detection only on systems for which you have permission.
- Use an isolated virtual network for home lab exercises.
- Verify the target IP address before scanning.
- Understand that OS detection results may not always be accurate.
- Avoid scanning public or third-party systems without authorization.

## 11. Conclusion

OS Detection is an important reconnaissance technique used to identify the operating system of a target machine.

In this practical, Nmap's `-O` option is used from Kali Linux to identify the operating system running on Metasploitable 2.

This exercise provides practical knowledge of OS fingerprinting, network responses, and the importance of operating system identification in penetration testing and vulnerability assessment.
