# Target Identification

## 1. Overview

Target identification is the initial step of the reconnaissance phase in penetration testing. It involves collecting basic information about the attacking machine and the target machine before performing further network discovery and security assessments.

In this practical exercise, Kali Linux is used as the attacking machine, while Metasploitable 2 serves as the intentionally vulnerable target machine. Both virtual machines operate within the configured VirtualBox lab network.

The purpose of this activity is to identify the network-related details of both machines and establish the target information required for subsequent reconnaissance activities.

## 2. Objectives

- Identify the attacking and target machines.
- Determine the IP addresses assigned to both virtual machines.
- Identify their network interfaces.
- Collect MAC address information.
- Obtain the hostname of the target machine.
- Prepare the basic target information for further reconnaissance.

## 3. Lab Environment

| Component | Description |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization Platform | Oracle VirtualBox |
| Primary Tool | Linux Terminal |
| Network Environment | Isolated Virtual Lab |

## 4. Practical Implementation

### 4.1 Identifying the Attacking Machine (Kali Linux)

First, start the Kali Linux virtual machine and open the terminal.

Execute the following command to identify the network interfaces and IP address assigned to Kali Linux.

**Command:**

```bash
ip addr
```

**Explanation:**

The `ip addr` command displays information about the available network interfaces, including their IP addresses, MAC addresses and interface status.

**Information to identify:**

- Network interface name.
- Assigned IP address.
- MAC address.
- Interface operational status.

![Kali Linux IP Address](Screenshots5/kali-ip.png)

### 4.2 Identifying the Target Machine (Metasploitable 2)

Start the Metasploitable 2 virtual machine and log in using the configured credentials.

Execute the following command to identify its network configuration.

**Command:**

```bash
ifconfig
```

**Explanation:**

The `ifconfig` command displays network interface information, including assigned IP addresses, MAC addresses and network statistics.

**Information to identify:**

- Network interface name.
- Target IP address.
- MAC address.
- Network interface status.

![Metasploitable2 IP Address](Screenshots5/metasploitable2-ip.png)

### 4.3 Identifying the Target Hostname

Execute the following command on Metasploitable 2 to identify its hostname.

**Command:**

```bash
hostname
```

**Explanation:**

The `hostname` command displays the system's configured hostname. It helps identify the target machine within the lab environment.

![Metasploitable 2 Hostname](Screenshots5/metasploitable2-host.png)

## 5. Observation and Findings

After executing the above commands, record the collected information in the following table.

| Parameter | Kali Linux | Metasploitable 2 |
|---|---|---|
| Machine Role | Attacking Machine | Target Machine |
| IP Address | 192.168.56.103 | 192.168.56.101 |
| MAC Address | 08:00:27:74:05:d8 | 08:00:27:a2:39:03 |
| Network Interface | Host-only Adapter | Host-only Adapter |
| Hostname | kali-linux | metasploitable |

## 6. Result

The basic network information of both Kali Linux and Metasploitable 2 was successfully identified. Their IP addresses, MAC addresses and network interfaces were recorded.

This information establishes the initial target details required for the next reconnaissance activities, including network discovery, host discovery and port scanning.

## 7. Conclusion

Target identification provides the basic information required to understand the attacking and target machines within the cybersecurity lab environment. The collected information will be used in subsequent practical exercises to discover active hosts, identify open ports and examine the services running on Metasploitable 2.
