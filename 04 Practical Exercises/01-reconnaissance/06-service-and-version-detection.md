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
- `<target-ip>` specifies the target machine.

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

The above entries are illustrative. Record the actual results obtained from your Metasploitable 2 machine.

### Step 3: Perform Service Detection on All TCP Ports

During the previous port scanning exercise, we used `-p-` to scan all TCP ports.

We can combine it with `-sV` to identify services and versions on all discovered open TCP ports.

**Command:**

```bash
nmap -sV -p- <target-ip>
```

**Explanation:**

- `-sV` enables service and version detection.
- `-p-` scans all 65,535 TCP ports.
- Nmap attempts to identify services running on the open ports.

This scan may take longer because it examines the complete TCP port range and performs additional service detection.

### Step 4: Perform Service Detection on Specific Ports

Nmap also allows service and version detection on selected ports.

**Command:**

```bash
nmap -sV -p 21,22,23,80,139,445 <target-ip>
```

**Explanation:**

- `-sV` enables service and version detection.
- `-p` specifies the ports to examine.
- The selected ports are commonly associated with FTP, SSH, Telnet, HTTP, NetBIOS and SMB.

This command helps examine particular services without scanning the entire port range.

### Step 5: Perform Aggressive Version Detection

Nmap provides different levels of version detection. The `--version-intensity` option controls the intensity of service detection probes.

**Command:**

```bash
nmap -sV --version-intensity 7 <target-ip>
```

**Explanation:**

- `-sV` enables service and version detection.
- `--version-intensity 7` sets the probe intensity to level 7.
- Higher intensity generally uses more probes to improve the chances of identifying services and versions.

The intensity range is 0 to 9. Higher values can increase scan time and network traffic.

**Note:** This is an optional step. A normal `-sV` scan is sufficient for the basic practical.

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

### Example of Service Identification

| Port | Common Service | Purpose |
|---|---|---|
| 21 | FTP | File Transfer Protocol |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Remote terminal access |
| 25 | SMTP | Email transmission |
| 80 | HTTP | Web communication |
| 139 | NetBIOS | Network communication and file sharing |
| 445 | SMB | File and printer sharing |

**Important:** A port number only suggests a commonly associated service. It does not guarantee that the expected service is actually running on that port. Service detection helps verify what is responding.

## 7. Observation and Findings

Record the actual results obtained from the service and version detection scans.

### Basic Service and Version Detection

| Parameter | Observation |
|---|---|
| Target IP Address | `<target-ip>` |
| Scanning Command | `nmap -sV <target-ip>` |
| Total Services Identified | `<enter-result>` |
| Software Versions Identified | `<enter-result>` |

### Detailed Service Detection Results

| Port | State | Service | Product | Version |
|---|---|---|---|---|
| `<port>` | `<state>` | `<service>` | `<product>` | `<version>` |
| `<port>` | `<state>` | `<service>` | `<product>` | `<version>` |
| `<port>` | `<state>` | `<service>` | `<product>` | `<version>` |
| `<port>` | `<state>` | `<service>` | `<product>` | `<version>` |

**Note:** Fill this table using the actual Nmap output. If Nmap cannot determine a software version, mention `Unknown` or `Not identified` instead of assuming a version.

## 8. Screenshots

Capture screenshots of the following practical activities.

| Screenshot | Description |
|---|---|
| `basic-service-detection.png` | Output of the basic service and version detection scan. |
| `all-ports-service-detection.png` | Output of service detection across all TCP ports. |
| `selected-ports-service-detection.png` | Output of service detection on selected ports. |
| `version-intensity-scan.png` | Output of the optional version intensity scan. |

Store the screenshots in the following directory:

```text
Screenshots/
└── 05-Service-Detection/
    ├── basic-service-detection.png
    ├── all-ports-service-detection.png
    ├── selected-ports-service-detection.png
    └── version-intensity-scan.png
```

## 9. Result

Successfully performed service and version detection against the Metasploitable 2 virtual machine using Nmap.

The exercise helped identify services running on discovered open ports and determine their associated software versions. Different Nmap options were used to perform basic, full-port and selected-port service detection.

## 10. Conclusion

Service and version detection is an important part of network reconnaissance because it provides information about the software and applications exposed by a target machine.

By using Nmap's `-sV` option, the services running on Metasploitable 2 can be identified along with their detected versions. This information can help security professionals investigate outdated software, known vulnerabilities and potential security weaknesses during further assessment.

All scanning activities were performed within the isolated and authorized cybersecurity home lab environment.
