# Enumeration

## 1. Introduction

Enumeration is an important phase of the penetration testing process in which detailed information is collected about the services, applications, users, network resources, and configurations running on a target system.

After identifying active hosts and open ports during reconnaissance and network scanning, enumeration helps investigate the discovered services to understand how they work and what information they expose.

In this practical exercise, enumeration is performed against the **Metasploitable 2** vulnerable virtual machine using Kali Linux and various information-gathering tools.

## 2. Objectives

The main objectives of this phase are:

- Identify detailed information about running network services.
- Gather service banners and software version information.
- Investigate FTP, SSH, SMB, HTTP, DNS, and database services.
- Identify accessible network shares and resources.
- Examine service configurations and authentication mechanisms.
- Discover potentially exposed information and security weaknesses.
- Document enumeration results for further vulnerability assessment.

## 3. Difference Between Reconnaissance, Network Scanning and Enumeration

| Phase | Purpose |
|---|---|
| Reconnaissance | Collect preliminary information about the target. |
| Network Scanning | Identify active hosts, open ports, and running services. |
| Enumeration | Investigate identified services to collect detailed information. |

Enumeration provides a deeper understanding of the target system and helps identify areas that require further security assessment.

## 4. Enumeration Methodology

The following methodology is followed during this practical exercise:

1. **Service Identification:** Identify the services running on the open ports discovered during network scanning.
2. **Banner Grabbing:** Collect information about service banners and software versions.
3. **Service Enumeration:** Investigate individual services such as FTP, SSH, SMB, HTTP, DNS, and databases.
4. **Information Gathering:** Identify accessible resources, directories, shares, and service configurations.
5. **NSE Script Enumeration:** Use appropriate Nmap Scripting Engine scripts to gather additional service information.
6. **Documentation:** Record the findings, observations, and potential security concerns.

## 5. Target Environment

Enumeration is performed in a controlled virtual environment consisting of:

| Component | Description |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization Platform | Oracle VirtualBox |
| Network Configuration | Isolated Host-Only Network |
| Primary Tool | Nmap |

During the initial Nmap service and version detection scan, **23 open TCP ports** were identified on the Metasploitable 2 target.

The discovered services include FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, NFS, MySQL, PostgreSQL, VNC, IRC, and other network services.

Further investigation of these services is documented in the individual enumeration files.

## 6. Security Observations

Enumeration helps identify potentially insecure configurations and exposed services that may increase the attack surface of a system.

Some areas investigated during this exercise include:

- Outdated service versions.
- Unnecessary or exposed network services.
- Anonymous or unauthenticated access.
- Insecure remote access protocols.
- Exposed network shares.
- Improper service configurations.
- Sensitive information disclosure.

Identifying these conditions does not automatically confirm a vulnerability. Further assessment is required to validate their security impact.

## 7. Expected Outcome

After completing this enumeration phase, the following information should be available:

- Detailed information about discovered network services.
- Service banners and version information.
- Information about accessible network resources.
- Details about web applications and database services.
- Potential security weaknesses requiring further investigation.
- Documented evidence and practical screenshots.

The collected information will be used in the subsequent vulnerability assessment and exploitation phases of the home lab project.

## 8. Disclaimer

All enumeration activities documented in this repository are performed within an authorized and isolated cybersecurity home lab environment using intentionally vulnerable virtual machines.

These practical exercises are intended for educational purposes and ethical cybersecurity learning only.
