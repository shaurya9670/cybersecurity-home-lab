# Service and Version Detection

## 1. Overview

Service and version detection is an important phase of network reconnaissance that helps identify the applications and services running on the open ports of a target machine.

After performing port scanning, the next step is to determine which services are associated with the discovered open ports. This information helps security professionals understand the technologies exposed by a target system and identify potentially outdated or vulnerable software.

In this practical exercise, Nmap is used from Kali Linux to identify the services and their software versions running on the Metasploitable 2 virtual machine.

Metasploitable 2 is an intentionally vulnerable machine that provides several services for security testing and learning purposes.

## 2. Objectives

- Understand service and version detection.
- Identify services running on open ports.
- Determine the software versions associated with discovered services.
- Understand the purpose of Nmap's `-sV` option.
- Examine the relationship between open ports and their services.
- Document the discovered services for further security assessment.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Attacking and scanning machine |
| Metasploitable 2 | Intentionally vulnerable target machine |
| Nmap | Service and version detection |
| Terminal | Executing scanning commands |

## 4. Target Information

Before starting the scan, ensure that both virtual machines are running and connected through the isolated lab network.

| Parameter | Details |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Target IP Address | `192.168.56.101` |
| Scanning Tool | Nmap |
| Scanning Technique | Service and Version Detection |

## 5. Practical Implementation

### Step 1: Verify Previously Discovered Open Ports

Before performing service detection, refer to the results obtained during the port scanning exercise.

**Command:**

```bash
nmap <192.168.56.101>
```

**Explanation:**

This command performs a basic Nmap scan and displays commonly discovered TCP ports.

The open ports identified during this scan will be used as the basis for service detection.

### Step 2: Perform Service and Version Detection

Use the `-sV` option to identify the services and their versions running on the target machine.

**Command:**

```bash
nmap -sV <192.168.56.101>
```

**Explanation:**

- `nmap` starts the Nmap scanning utility.
- `-sV` enables service and version detection.
- `<192.168.56.101>` specifies the target machine.

Nmap sends probes to the discovered open ports and analyzes the responses to identify the services and their possible software versions.

![Service Version Detection](Screenshots5/service-version.png)

**Observation:**

The scan output generally contains the following information:

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | open | ftp | vsftpd 2.3.4 |
| 22/tcp | open | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 23/tcp | open | telnet | Linux telnetd |
| 25/tcp | open | smtp | Postfix smtpd |
| 53/tcp | open | domain | ISC BIND 9.4.2 |
| 80/tcp | open | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111/tcp | open | rpcbind | 2 (RPC #100000) |
| 139/tcp | open | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 445/tcp | open | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 512/tcp | open | exec | netkit-rsh rexecd |
| 513/tcp | open | login | OpenBSD or Solaris rlogind |
| 514/tcp | open | shell | Netkit rshd |
| 1099/tcp | open | java-rmi | GNU Classpath grmiregistry |
| 1524/tcp | open | bindshell | Metasploitable root shell |
| 2049/tcp | open | nfs | 2-4 (RPC #100003) |
| 2121/tcp | open | ftp | ProFTPD 1.3.1 |
| 3306/tcp | open | mysql | MySQL 5.0.51a-3ubuntu5 |
| 5432/tcp | open | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900/tcp | open | vnc | VNC (protocol 3.3) |
| 6000/tcp | open | X11 | (access denied) |
| 6667/tcp | open | irc | UnrealIRCd |
| 8009/tcp | open | ajp13 | Apache Jserv (Protocol v1.3) |
| 8180/tcp | open | http | Apache Tomcat/Coyote JSP engine 1.1 |

## 6. Understanding Nmap Scan Results

Service and version detection provides information about the applications running on open ports.

Important fields in the output include:

| Field | Meaning |
|---|---|
| PORT | Port number and transport protocol |
| STATE | Current state of the port |
| SERVICE | Name of the service associated with the port |
| VERSION | Detected software name and version |
| PRODUCT | Product name identified by Nmap |
| EXTRA INFO | Additional information about the detected service, when available |

### Basic Service and Version Detection

| Parameter | Observation |
|---|---|
| Target IP Address | `198.168.56.101` |
| Scanning Command | `nmap -sV 192.168.56.101` |
| Total Services Identified | `23` |
| Software Versions Identified | `23` |

## 9. Result

Successfully performed service and version detection against the Metasploitable 2 virtual machine using Nmap.

The exercise helped identify services running on discovered open ports and determine their associated software versions. Different Nmap options were used to perform basic, full-port and selected-port service detection.

## 10. Conclusion

Service and version detection is an important part of network reconnaissance because it provides information about the software and applications exposed by a target machine.

By using Nmap's `-sV` option, the services running on Metasploitable 2 can be identified along with their detected versions. This information can help security professionals investigate outdated software, known vulnerabilities and potential security weaknesses during further assessment.

All scanning activities were performed within the isolated and authorized cybersecurity home lab environment.
