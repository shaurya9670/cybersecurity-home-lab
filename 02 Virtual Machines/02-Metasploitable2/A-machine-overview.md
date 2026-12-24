## 1. Introduction

Metasploitable 2 is an intentionally vulnerable Linux virtual machine developed by Rapid7 for security testing, penetration testing, and cybersecurity education.

It contains multiple vulnerable services, outdated software, misconfigured applications, and security weaknesses that allow learners to understand how vulnerabilities can be identified and tested.

In this Cybersecurity Home Lab, Metasploitable 2 acts as the **Target Machine**, which is used to practice vulnerability assessment, network scanning, service enumeration, and penetration testing using Kali Linux.

## 2. Purpose in the Home Lab

Metasploitable 2 provides a controlled environment for learning and practicing different cybersecurity techniques.

Its main purposes include:

- Practicing network scanning and host discovery.
- Identifying open ports and running services.
- Performing service enumeration.
- Understanding common security vulnerabilities.
- Practicing authorized exploitation techniques.
- Learning about insecure configurations and outdated services.
- Understanding the impact of security weaknesses.
- Practicing vulnerability assessment and penetration testing.

## 3. Virtual Machine Configuration

The following configuration describes the Metasploitable 2 virtual machine used in this lab.

| Component | Configuration |
|---|---|
| Operating System | Metasploitable 2 |
| Base Distribution | Ubuntu Linux |
| Developer | Rapid7 |
| Virtualization Platform | Oracle VirtualBox |
| Machine Role | Vulnerable Target Machine |
| Architecture | 32-bit |
| Network Configuration | Host-Only Adapter |
| RAM | As allocated in VirtualBox |
| Processor | As allocated in VirtualBox |
| Storage | Virtual Disk |

## 4. Key Characteristics

Metasploitable 2 is designed to contain multiple security weaknesses for educational purposes.

Some of its important characteristics include:

- Intentionally vulnerable network services.
- Outdated software and applications.
- Insecure service configurations.
- Weak authentication mechanisms.
- Vulnerable web applications.
- Multiple opportunities for vulnerability assessment and exploitation.

These characteristics make it suitable for practicing penetration testing in a controlled environment.

## 5. Important Vulnerable Services

Metasploitable 2 contains several services that can be examined during security testing.

Some examples include:

| Service | Default Port | Purpose |
|---|---:|---|
| FTP | 21 | File Transfer Protocol |
| SSH | 22 | Secure Remote Login |
| Telnet | 23 | Remote Terminal Access |
| SMTP | 25 | Email Transmission |
| HTTP | 80 | Web Services |
| SMB | 139/445 | File and Printer Sharing |
| MySQL | 3306 | Database Service |
| PostgreSQL | 5432 | Database Service |

## 6. Role in Practical Testing

Metasploitable 2 works alongside Kali Linux to provide a practical penetration testing environment.

The general testing workflow includes:

1. Identifying Metasploitable 2 on the virtual network.
2. Discovering its IP address.
3. Performing network scanning using Nmap.
4. Identifying open ports and running services.
5. Enumerating available services.
6. Identifying potential vulnerabilities.
7. Performing authorized exploitation in the isolated lab.
8. Documenting findings and understanding possible security impacts.

All testing activities are restricted to the intentionally vulnerable virtual machine within the home lab.

## 7. Network Connectivity

Metasploitable 2 is connected to the virtual network so that Kali Linux can communicate with it.

For this home lab, Host-Only Networking is used to keep the vulnerable target separate from the physical LAN while allowing communication between the attacker and target machines.

This configuration helps create a controlled environment for penetration testing.

Refer to the **Configuration** documentation for further details about VirtualBox networking modes and the configuration used in this lab.

## 8. Screenshots

The following screenshots document the Metasploitable 2 virtual machine setup and configuration.

### Metasploitable 2 Virtual Machine in VirtualBox

![Metasploitable 2 VirtualBox](Screenshots3/metasploitable-vm.png)

### Metasploitable 2 Login Screen

![Metasploitable 2 Login](Screenshots3/metasploitable-login.png)

### Metasploitable 2 Terminal

![Metasploitable 2 Terminal](Screenshots3/metasploitable-terminal.png)

## 9. Security Considerations

Metasploitable 2 is intentionally vulnerable and should only be used in a controlled testing environment.

Important precautions include:

- Avoid connecting Metasploitable 2 directly to a public or untrusted network.
- Do not use Bridged Adapter for the vulnerable machine.
- Prefer Host-Only or Internal Network configurations.
- Do not use real or sensitive information inside the machine.
- Restrict testing to systems for which authorization has been granted.

## 10. Conclusion

Metasploitable 2 serves as the vulnerable target machine in this Cybersecurity Home Lab.

It provides a practical environment for understanding network vulnerabilities, service enumeration, vulnerability assessment, and penetration testing.

When combined with Kali Linux, it creates a controlled environment where cybersecurity concepts can be learned through hands-on experimentation.
