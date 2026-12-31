# Service Enumeration

## 1. Introduction

Service Enumeration is the process of identifying and collecting detailed information about network services running on open ports of a target system.

After completing host discovery and port scanning, the next step is to investigate the services associated with the discovered open ports.

In this practical exercise, Nmap is used to perform service and version detection against the Metasploitable 2 vulnerable virtual machine.

The objective is to identify running services, their software versions, and additional information that can help in understanding the target system's attack surface.

## 2. Objective

The main objectives of service enumeration are:

- Identify services running on open TCP ports.
- Determine the software and application versions.
- Understand the purpose of different network services.
- Identify outdated software that may require further security assessment.
- Collect information for subsequent vulnerability assessment.
- Document the results of service and version detection.

## 3. Tool Used

**Nmap (Network Mapper)**

Nmap is an open-source network scanning tool used for host discovery, port scanning, service detection, version identification, and network security auditing.

Its service detection functionality helps identify the applications and software versions running on discovered open ports.

## 4. Nmap Service and Version Detection

Nmap provides the `-sV` option to perform service and version detection.

### Command

```bash
nmap -sV <TARGET-IP>
```

### Command Explanation

| Parameter | Description |
|---|---|
| `nmap` | Executes the Nmap network scanner. |
| `-sV` | Enables service and version detection. |
| `<TARGET-IP>` | Specifies the IP address of the target machine. |

The `-sV` option sends suitable probes to open ports and examines the responses to identify the running services and their software versions.

### Practical Command Used

```bash
nmap -sV 192.168.56.101
```

**Target:** Metasploitable 2

**Attacking Machine:** Kali Linux

**Tool:** Nmap

**Total Open TCP Ports Identified:** 23

## 5. Service and Version Detection Results

The following results were obtained during the Nmap service and version detection scan of the Metasploitable 2 virtual machine.

| Port | State | Service | Detected Version |
|---|---|---|---|
| 21/tcp | open | FTP | vsftpd 2.3.4 |
| 22/tcp | open | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 23/tcp | open | Telnet | Linux telnetd |
| 25/tcp | open | SMTP | Postfix smtpd |
| 53/tcp | open | DNS | ISC BIND 9.4.2 |
| 80/tcp | open | HTTP | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111/tcp | open | RPCbind | 2 (RPC #100000) |
| 139/tcp | open | NetBIOS-SSN | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 445/tcp | open | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 512/tcp | open | rexec | netkit-rsh rexecd |
| 513/tcp | open | login | OpenBSD or Solaris rlogind |
| 514/tcp | open | shell | Netkit rshd |
| 1099/tcp | open | Java RMI | GNU Classpath grmiregistry |
| 1524/tcp | open | Bindshell | Metasploitable root shell |
| 2049/tcp | open | NFS | 2-4 (RPC #100003) |
| 2121/tcp | open | FTP | ProFTPD 1.3.1 |
| 3306/tcp | open | MySQL | MySQL 5.0.51a-3ubuntu5 |
| 5432/tcp | open | PostgreSQL | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900/tcp | open | VNC | VNC (protocol 3.3) |
| 6000/tcp | open | X11 | Access denied |
| 6667/tcp | open | IRC | UnrealIRCd |
| 8009/tcp | open | AJP13 | Apache Jserv (Protocol v1.3) |
| 8180/tcp | open | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

![Service Version Detection](Screenshots5/service-version.png)

## 6. Understanding Nmap Scan Results

Service and version detection provides information about the applications and services running on open ports.

Important fields in Nmap output include:

| Field | Meaning |
|---|---|
| PORT | Port number and transport protocol. |
| STATE | Current state of the port, such as open, closed, or filtered. |
| SERVICE | Name of the service associated with the port. |
| VERSION | Detected software name and version. |
| PRODUCT | Product name identified by Nmap. |
| EXTRA INFO | Additional information about the detected service, when available. |

### Scan Summary

| Parameter | Observation |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.101 (verify actual IP) |
| Scanning Command | `nmap -sV 192.168.56.101` |
| Total Open TCP Ports | 23 |
| Service Detection | Enabled |
| Version Detection | Enabled |
| Scanning Tool | Nmap |

## 7. Understanding the Discovered Services

The scan identified several categories of network services.

### A. File Transfer Services

- FTP (21): vsftpd 2.3.4
- FTP (2121): ProFTPD 1.3.1

These services provide file transfer functionality between systems. Further enumeration can investigate anonymous access, accessible directories, and server configurations.

### B. Remote Access Services

- SSH (22): OpenSSH 4.7p1
- Telnet (23): Linux telnetd
- rexec (512): netkit-rsh rexecd
- rlogin (513): rlogind
- rsh (514): Netkit rshd
- VNC (5900): VNC protocol 3.3

These services provide remote access or remote administration functionality. Insecure or outdated configurations may expose systems to unauthorized access.

### C. Web Services

- HTTP (80): Apache httpd 2.2.8
- AJP13 (8009): Apache JServ Protocol
- HTTP (8180): Apache Tomcat/Coyote JSP engine

These services provide web hosting and application server functionality. Further enumeration can investigate website technologies, directories, web applications, and server configurations.

### D. File Sharing and Network Resource Services

- SMB (139): Samba
- SMB (445): Samba
- NFS (2049): Network File System
- RPCbind (111): Remote Procedure Call service

These services support network resource sharing and remote procedure communication. Enumeration can reveal shared resources, exports, and service information.

### E. Database Services

- MySQL (3306): MySQL 5.0.51a
- PostgreSQL (5432): PostgreSQL 8.3.0 - 8.3.7

These services provide database management functionality. Further investigation can examine service configuration, authentication, and accessible database information.

### F. Other Services

- SMTP (25): Postfix mail server.
- DNS (53): ISC BIND 9.4.2.
- Java RMI (1099): GNU Classpath registry.
- Bindshell (1524): Metasploitable root shell.
- X11 (6000): X Window System service.
- IRC (6667): UnrealIRCd.

These services provide additional functionality and require individual investigation to understand their security exposure.

## 8. Security Observations

The scan reveals several services running older software versions and multiple remote access and network-sharing services.

Important observations include:

- Several services use older software versions that require further security assessment.
- FTP is available on two separate ports.
- Telnet and older remote shell services are exposed.
- SMB and NFS provide additional network-sharing attack surfaces.
- Multiple web application services are running.
- A service identified as a Metasploitable root shell is exposed on port 1524.
- Database services are accessible through their respective network ports.

The presence of an outdated version does not automatically confirm a vulnerability. Each service must be investigated and its security weaknesses validated separately.
