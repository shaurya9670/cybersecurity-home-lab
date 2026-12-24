## 1. Introduction

Kali Linux is a Debian-based Linux distribution specifically designed for cybersecurity professionals, penetration testers, ethical hackers, and security researchers.

It comes with a wide range of pre-installed security tools that are used for penetration testing, vulnerability assessment, network analysis, digital forensics, and security auditing.

In this Cybersecurity Home Lab, Kali Linux acts as the **Attacker Machine**, which is used to perform security testing and interact with intentionally vulnerable target machines in a controlled virtual environment.

## 2. Purpose in the Home Lab

Kali Linux serves as the primary testing machine in this virtual cybersecurity lab.

Its main purposes include:

- Performing network scanning and host discovery.
- Identifying open ports and running services.
- Conducting vulnerability assessments.
- Practicing penetration testing techniques.
- Analyzing network traffic.
- Testing web application security.
- Learning reconnaissance and enumeration.
- Generating and analyzing security testing reports.

## 3. Virtual Machine Configuration

The following configuration is used for the Kali Linux virtual machine:

| Component               | Configuration                |
| ----------------------- | ---------------------------- |
| Operating System        | Kali Linux                   |
| Distribution            | Debian-based Linux           |
| Virtualization Platform | Oracle VirtualBox            |
| Machine Role            | Attacker Machine             |
| Architecture            | 64-bit                       |
| Network Configuration   | Host-only / Internal Network |
| RAM                     | As allocated in VirtualBox   |
| Processor               | As allocated in VirtualBox   |
| Storage                 | Virtual Disk                 |

## 4. Important Pre-installed Security Tools

Kali Linux provides several tools that help perform different cybersecurity tasks.

Some important tools used in this lab include:

| Tool                 | Purpose                              |
| -------------------- | ------------------------------------ |
| Nmap                 | Network scanning and host discovery  |
| Metasploit Framework | Exploitation and penetration testing |
| Wireshark            | Network traffic analysis             |
| Burp Suite           | Web application security testing     |

## 5. Role in Practical Testing

Kali Linux is used to interact with vulnerable target machines such as Metasploitable 2.

The practical workflow generally involves:

1. Identifying active machines on the lab network.
2. Scanning target machines using Nmap.
3. Enumerating open ports and running services.
4. Identifying potential vulnerabilities.
5. Performing authorized security testing.
6. Analyzing the results and documenting findings.

All testing activities are performed within the isolated home lab environment.

The following screenshots document the Kali Linux virtual machine setup and configuration.

![Virtual Machine Settings](Screenshots2/virtual-machine-settings.png)

![System Information](Screenshots2/system-information.png)

![Kali Linux desktop](Screenshots2/kali-desktop.png) 

## 6. Conclusion

Kali Linux is the primary security testing machine in this Cybersecurity Home Lab. It provides the necessary tools and environment to practice network reconnaissance, vulnerability assessment, penetration testing, and web application security testing.

It works alongside intentionally vulnerable target machines to provide practical, hands-on cybersecurity experience in a controlled environment.

