# cybersecurity-home-lab
An isolated penetration testing lab built using Kali Linux, virtual vulnerable targets , and VirtualBox for hands-on practice in network reconnaissance, vulnerability assessment, and ethical hacking.
A hands-on cybersecurity home lab designed for learning, experimenting, and practicing ethical hacking, penetration testing, network security, and vulnerability assessment in a controlled virtual environment.

This project uses **Oracle VirtualBox** to create an isolated environment consisting of Kali Linux as the penetration testing machine and intentionally vulnerable virtual machines as testing targets.

The lab is designed to be continuously expanded with additional vulnerable machines, security tools, and practical cybersecurity exercises.

---

## Objectives

The primary objectives of this project are:

- Build and maintain a virtual cybersecurity testing environment.
- Understand networking concepts and virtual machine communication.
- Practice reconnaissance, network scanning, and service enumeration.
- Learn vulnerability assessment and penetration testing methodologies.
- Gain practical experience with industry-standard cybersecurity tools.
- Analyze network traffic and identify potential security weaknesses.
- Document practical exercises, observations, and findings.
- Expand the lab with additional vulnerable machines and security scenarios.

---

## Lab Architecture

The current lab consists of two virtual machines:

| Virtual Machine | Purpose |
|---|---|
| Kali Linux | Penetration testing and security assessment |
| Metasploitable 2 | Intentionally vulnerable testing target |

**Virtualization Platform:** Oracle VirtualBox

### Current Lab Architecture

```text
Host Machine
|
VirtualBox
|
Isolated Lab Network
|
-------------------
| |
Kali Linux Metasploitable 2
Attacker VM Target VM
| |
-------------------
|
Security Testing
|
Reconnaissance / Scanning
Enumeration / Vulnerability
Assessment / Penetration Testing
```

*Note: Both virtual machines should communicate through an appropriately isolated virtual network. Vulnerable targets should not be exposed to public networks.*

---

## Virtual Machines

### 1. Kali Linux

**Role:** Penetration Testing Machine

Kali Linux is a Debian-based Linux distribution designed for penetration testing, digital forensics, and security auditing.

It serves as the primary machine for conducting security assessments against intentionally vulnerable machines in this lab.

**Tools and Technologies:**
- Nmap – Network scanning and service discovery
- Metasploit Framework – Penetration testing framework
- Wireshark – Network traffic analysis
- Burp Suite – Web application security testing
- Netcat – Network communication and troubleshooting
- Linux CLI – System administration and security operations

### 2. Metasploitable 2

**Role:** Vulnerable Testing Machine

Metasploitable 2 is an intentionally vulnerable Linux virtual machine developed for security training and penetration testing practice.

It provides a controlled environment for understanding common security vulnerabilities, misconfigurations, and exploitation techniques.

**Practical Learning Areas:**
- Network reconnaissance
- Port scanning
- Service enumeration
- Identifying vulnerable services
- Understanding common security misconfigurations
- Vulnerability assessment
- Controlled penetration testing

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Oracle VirtualBox | Virtual machine management |
| Kali Linux | Security testing environment |
| Nmap | Network scanning |
| Metasploit Framework | Penetration testing |
| Wireshark | Network packet analysis |
| Burp Suite | Web application security testing |
| Linux Terminal | Command-line operations |

---

## Practical Exercises

This section documents the practical activities performed within the lab.

| No. | Exercise | Status |
|---|---|---|
| 01 | Virtual lab environment setup | Completed |
| 02 | Virtual machine network configuration | To be documented |
| 03 | Network reconnaissance | Planned |
| 04 | Port scanning using Nmap | Planned |
| 05 | Service and version enumeration | Planned |
| 06 | Vulnerability identification | Planned |
| 07 | Vulnerability assessment using Metasploit | Planned |
| 08 | Network traffic analysis using Wireshark | Planned |
| 09 | Web application security testing | Planned |

*Update the status of each exercise as you complete and document it.*

---

## Documentation and Reports

Detailed documentation of the lab configuration, practical exercises, screenshots, and security findings will be maintained in this repository.

Each practical exercise will include:

- Objective
- Lab environment and requirements
- Tools used
- Methodology
- Commands and procedures
- Observations and results
- Screenshots and evidence
- Security implications
- Mitigation and recommendations

---

## Future Expansion

This project is intended to evolve into a larger cybersecurity practice environment.

Additional vulnerable virtual machines and security testing scenarios will be integrated over time.

**Planned Virtual Machines:**

- [ ] Mr. Robot: 1 – Web application security and Linux privilege escalation practice
- [ ] OWASP Broken Web Applications – Web application security testing
- [ ] OWASP Juice Shop – Modern web application vulnerabilities
- [ ] DVWA – Damn Vulnerable Web Application

**Future Learning Areas:**

- Advanced network enumeration
- Web application penetration testing
- OWASP Top 10 vulnerabilities
- Linux privilege escalation
- Active Directory security
- Network traffic analysis
- Vulnerability assessment and reporting

---

## Safety and Disclaimer

This home lab is developed strictly for educational purposes, cybersecurity learning, and ethical hacking practice.

All security testing is performed against intentionally vulnerable virtual machines within a controlled environment.

The tools and techniques documented in this repository must only be used on systems for which proper authorization has been obtained.

Never expose intentionally vulnerable machines to public networks or test systems without permission.

