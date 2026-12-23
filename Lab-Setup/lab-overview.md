## 1. Introduction

This cybersecurity home lab is a virtualized environment developed for learning, practicing, and understanding various cybersecurity concepts, including ethical hacking, penetration testing, vulnerability assessment, and network security.

The lab is built using Oracle VirtualBox and consists of Kali Linux as the penetration testing machine and Metasploitable 2 as the intentionally vulnerable target machine.

The primary objective of this lab is to gain practical experience with cybersecurity tools, understand how vulnerabilities can be identified and exploited, and learn how security weaknesses can be analyzed and mitigated in a controlled environment.

## 2. Lab Objectives

The major objectives of this home lab are:

- To understand the fundamentals of virtualization and virtual networking.
- To establish an isolated environment for cybersecurity experiments.
- To learn Linux commands and basic system administration.
- To perform network discovery and port scanning.
- To identify services and potential vulnerabilities running on target machines.
- To understand vulnerability assessment and penetration testing methodologies.
- To gain hands-on experience with tools such as Nmap, Metasploit, and Wireshark.
- To understand common security vulnerabilities and their possible impact.
- To develop practical cybersecurity skills through hands-on exercises.

## 3. Lab Architecture

The lab consists of two primary virtual machines operating within Oracle VirtualBox.

### A. Kali Linux – Attacker Machine

Kali Linux is a Debian-based Linux distribution designed for penetration testing and security auditing.

It serves as the primary testing machine in this lab and provides access to various cybersecurity tools used for:

- Network reconnaissance and scanning.
- Service and port enumeration.
- Vulnerability assessment.
- Exploitation testing.
- Network traffic analysis.

### B. Metasploitable 2 – Target Machine

Metasploitable 2 is an intentionally vulnerable Linux virtual machine developed by Rapid7 for security training and penetration testing practice.

It acts as the target system in this lab and provides a safe environment to understand:

- Common system vulnerabilities.
- Misconfigured services.
- Open ports and running services.
- Exploitation techniques.
- Security weaknesses and their remediation.

## 4. Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| Oracle VirtualBox | Virtual machine management and virtualization |
| Kali Linux | Penetration testing environment |
| Metasploitable 2 | Intentionally vulnerable target machine |
| Nmap | Network discovery and port scanning |
| Metasploit Framework | Exploitation and vulnerability testing |
| Wireshark | Network traffic capture and analysis |
| Linux Terminal | Command execution and system interaction |

## 5. Network Environment

Both virtual machines are configured within a controlled virtual networking environment.

The network configuration allows Kali Linux to communicate with Metasploitable 2 for authorized security testing and practical exercises.

The lab is intended to remain isolated from external networks during vulnerable-machine testing to prevent unintended exposure.

Network connectivity is verified before performing scanning or testing activities.

## 6. Practical Activities

The following activities are planned or performed as part of this home lab:

1. Installation and configuration of Kali Linux.
2. Deployment of Metasploitable 2.
3. Virtual network configuration.
4. Connectivity testing between virtual machines.
5. Network discovery using Nmap.
6. Port scanning and service enumeration.
7. Identification of potential vulnerabilities.
8. Practical exploitation exercises using Metasploit.
9. Network traffic monitoring and analysis using Wireshark.
10. Documentation of findings and security observations.

## 7. Learning Outcomes

Through this lab, I aim to develop practical knowledge and experience in:

- Linux operating system fundamentals.
- Computer networking and TCP/IP.
- Network reconnaissance and enumeration.
- Vulnerability identification and assessment.
- Basic penetration testing methodologies.
- Understanding exploitation techniques.
- Network traffic analysis.
- Cybersecurity documentation and reporting.

## 8. Safety and Ethical Considerations

This lab is designed strictly for educational purposes and authorized security testing.

Metasploitable 2 contains intentionally vulnerable services and should never be exposed to public networks or unauthorized users.

All experiments are conducted within a controlled virtual environment. Testing is restricted to systems owned by me or systems for which explicit authorization has been obtained.

## 9. Conclusion

This home lab provides a practical foundation for exploring cybersecurity concepts and developing hands-on skills in ethical hacking, penetration testing, and network security.

It will continue to evolve as additional tools, vulnerable machines, practical exercises, and security experiments are incorporated into the environment.
:::
