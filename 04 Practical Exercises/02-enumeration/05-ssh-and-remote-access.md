# SSH and Remote Access Enumeration

## 1. Introduction

SSH and Remote Access Enumeration is the process of identifying and examining services that allow users to access and control a remote machine over a network.

During enumeration, we collect information about remote-access services, including their service versions, authentication methods, supported protocols, and security configurations.

In this practical, we will examine the remote-access services available on the Metasploitable 2 virtual machine using Kali Linux.

The main objective is to understand how remote-access services work and identify potentially insecure configurations in a controlled lab environment.

## 2. Objectives

- Identify remote-access services running on Metasploitable 2.
- Examine SSH and its version information.
- Understand Telnet and its security limitations.
- Identify legacy remote shell services.
- Perform banner grabbing to collect service information.
- Understand the security risks associated with insecure remote-access protocols.

## 3. Remote Access Services Identified

During the previous Nmap service and version detection scan, the following remote-access services were identified:

| Port | Service | Version / Description |
|---|---|---|
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23/tcp | Telnet | Linux telnetd |
| 512/tcp | rexec | Netkit rexecd |
| 513/tcp | rlogin | OpenBSD or Solaris rlogind |
| 514/tcp | rsh | Netkit rshd |

These services provide different methods of remotely accessing a system.

## 4. Tools Used

The following tools are used for remote-access enumeration:

- **Nmap:** To identify remote-access services and their versions.
- **Netcat:** To connect to service ports and examine banners.
- **SSH Client:** To examine SSH connectivity and server responses.
- **Telnet Client:** To test Telnet connectivity.
- **Searchsploit:** To research publicly documented vulnerabilities associated with identified software versions.

## 5. SSH Enumeration

### 5.1 What is SSH?

SSH (Secure Shell) is a network protocol used to establish a secure connection between two computers over an unsecured network.

It provides encrypted communication and is commonly used for remote administration of Linux servers.

SSH generally operates on TCP port 22.

### 5.2 Identifying the SSH Service

To identify the SSH service and its version, execute:

```bash
nmap -sV -p 22 192.168.56.101
```

**Explanation:**

- `nmap`: Starts the Nmap scanning tool.
- `-sV`: Performs service and version detection.
- `-p 22`: Scans only port 22.
- `192.168.56.101`: IP address of the Metasploitable 2 machine.

**Observation:**

The previous scan identified the following SSH service:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
MAC Address: 08:00:27:A2:39:03 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

This indicates that SSH is running and Nmap identified its software version.

![SSH Service Scan](Screenshots6/ssh-service.png)

### 5.3 SSH Banner Grabbing

To collect the SSH server banner, execute:

```bash
nc -nv 192.168.56.101 22
```

The server may return a response similar to:

```text
[192.168.56.101] 22 (ssh) open
SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1

```

![SSH Banner](Screenshots6/ssh-banner.png)

**Explanation:**

- `nc`: Starts Netcat.
- `-n`: Disables DNS resolution.
- `-v`: Enables verbose output.
- `22`: Connects to the SSH service port.

The banner provides information about the SSH protocol and server software.

## 6. Telnet Enumeration

### 6.1 What is Telnet?

Telnet is a network protocol used to establish remote terminal connections with another computer.

It commonly operates on TCP port 23.

Unlike SSH, Telnet does not encrypt its communication by default. This means that usernames, passwords, and transmitted information may be exposed to network monitoring.

### 6.2 Identifying the Telnet Service

Execute:

```bash
nmap -sV -p 23 192.168.56.101
```

**Observation:**

The previous scan identified:

```text
23/tcp open  telnet  Linux telnetd
MAC Address: 08:00:27:A2:39:03 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

This indicates that a Telnet service is running on the target machine.

![Telnet Service Scan](Screenshots6/telnet-scan.png)

## 7. Legacy Remote Access Services Enumeration

Apart from SSH and Telnet, the previous Nmap scan identified three legacy remote-access services.

These services are part of the older Berkeley r-commands family.

| Port | Service | Description |
|---|---|---|
| 512 | rexec | Remote execution service |
| 513 | rlogin | Remote login service |
| 514 | rsh | Remote shell service |

### 7.1 rexec Enumeration

The rexec service allows users to execute commands on a remote system.

It traditionally uses TCP port 512.

Identify the service using:

```bash
nmap -sV -p 512 192.168.56.101
```

The previous scan identified:

```text
PORT    STATE SERVICE VERSION
512/tcp open  exec    netkit-rsh rexecd
MAC Address: 08:00:27:A2:39:03 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

```

![rexec Enumeration](Screenshots6/rexec-scan.png)

### 7.2 rlogin Enumeration

The rlogin service allows a user to log in to a remote Unix-like system.

It traditionally operates on TCP port 513.

Execute:

```bash
nmap -sV -p 513 192.168.56.101
```

The previous scan identified:

```text
PORT    STATE SERVICE VERSION
513/tcp open  login
MAC Address: 08:00:27:A2:39:03 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
```

![rlogin Enumeration](Screenshots6/rlogin-scan.png)

### 7.3 rsh Enumeration

The rsh service allows remote command execution on another system.

It traditionally operates on TCP port 514.

Execute:

```bash
nmap -sV -p 514 192.168.56.101
```

The previous scan identified:

```text
PORT    STATE SERVICE VERSION
514/tcp open  shell   Netkit rshd
MAC Address: 08:00:27:A2:39:03 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
```

![rsh Enumeration](Screenshots6/rsh-scan.png)

### 7.4 Security Considerations

Legacy remote-access services may have weak security characteristics, including:

- Lack of encryption.
- Insecure authentication mechanisms.
- Dependence on trust-based access configurations.
- Potential exposure of sensitive information.

Their presence should be investigated and documented. An open port alone does not prove that the service is exploitable.

## 8. Security Observations

Based on the previous Nmap scan, the following observations can be made:

1. SSH is available on port 22 and is running an older OpenSSH version.
2. Telnet is available on port 23 and does not provide encryption by default.
3. The target exposes three additional legacy remote-access services: rexec, rlogin, and rsh.
4. Multiple remote-access services increase the system's network attack surface.
5. Legacy protocols may introduce security risks if they are unnecessary or incorrectly configured.

