# FTP Enumeration

## 1. Introduction

FTP (File Transfer Protocol) is a standard network protocol used to transfer files between a client and a server over a network.

FTP typically operates using TCP port 21 for control connections. Depending on its configuration, it can use separate connections for transferring files and directory listings.

FTP Enumeration is the process of gathering detailed information about an FTP service running on a target system.

During this process, a penetration tester investigates the FTP server version, anonymous access, available directories, accessible files, and server configurations.

In this practical exercise, FTP enumeration is performed against the Metasploitable 2 vulnerable virtual machine using Kali Linux.

The Nmap scan identified two FTP services running on different ports:

- vsftpd 2.3.4 on port 21.
- ProFTPD 1.3.1 on port 2121.

## 2. Objectives

The main objectives of FTP enumeration are:

- Identify FTP services running on the target machine.
- Determine FTP server software and version information.
- Check whether anonymous FTP access is enabled.
- Identify accessible directories and files.
- Investigate FTP server permissions and configurations.
- Identify potential security weaknesses.
- Document FTP enumeration findings for further vulnerability assessment.

## 3. FTP Service Identification

During the initial Nmap service and version detection scan, the following FTP services were discovered on Metasploitable 2.

| Port | State | Service | Detected Version |
|---|---|---|---|
| 21/tcp | open | FTP | vsftpd 2.3.4 |
| 2121/tcp | open | FTP | ProFTPD 1.3.1 |

The presence of two FTP services indicates that the target machine is running separate FTP server instances or configurations.

Further investigation is required to understand their individual configurations and security exposure.

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | FTP service and version detection |

## 5. FTP Enumeration Using Nmap

Nmap can be used to identify FTP services and gather information about their software versions.

### A. FTP Service Detection

Command:

```bash
nmap -sV -p 21,2121 192.168.56.101
```

**Explanation:**

- `nmap`: Executes Nmap.
- `-sV`: Enables service and version detection.
- `-p 21,2121`: Scans the two identified FTP ports.
- `192.168.56.101`: Specifies the target machine.

This command helps identify the FTP server software running on both ports.

![FTP Enumeration](Screenshots6/ftp-enumeration.png)

## 6. Security Observations

The FTP services discovered on Metasploitable 2 provide several areas for further security investigation.

### A. Outdated FTP Software

Both discovered FTP services use older software versions.

Outdated software may contain known security weaknesses that require further assessment.

## 7. Conclusion

FTP enumeration was performed against the Metasploitable 2 vulnerable virtual machine to investigate its exposed FTP services.

The initial Nmap scan identified two FTP services:

- vsftpd 2.3.4 running on port 21.
- ProFTPD 1.3.1 running on port 2121.
