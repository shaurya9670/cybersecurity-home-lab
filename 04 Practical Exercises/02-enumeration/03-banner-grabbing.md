# Banner Grabbing

## 1. Introduction

Banner Grabbing is an information-gathering technique used during the enumeration phase of penetration testing to collect information about services running on a target system.

When a client connects to a network service, the server may provide information about itself through a service banner or connection response.

This information can include:

- Service name.
- Software or application name.
- Software version.
- Operating system information.
- Protocol information.
- Additional server details.

Banner grabbing helps penetration testers understand the software running on a target system and identify services that may require further security assessment.

In this practical exercise, banner grabbing is performed against the Metasploitable 2 vulnerable virtual machine using Kali Linux.

## 2. Objectives

The main objectives of banner grabbing are:

- Identify running network services.
- Collect service banners and software information.
- Identify application and software versions.
- Understand how network services respond to client connections.
- Gather information for further enumeration.
- Identify potentially outdated software for vulnerability assessment.

## 3. Tools Used

The following tools are used for banner grabbing:

| Tool        | Purpose                                             |
| ----------- | --------------------------------------------------- |
| Netcat (nc) | Establish connections and retrieve service banners. |
| Nmap        | Perform service and version detection.              |
| Curl        | Retrieve HTTP response headers.                     |
| OpenSSL     | Inspect SSL/TLS service information.                |

## 4. Methods of Banner Grabbing

Banner grabbing can be performed using two main approaches:

### A. Active Banner Grabbing

Active banner grabbing involves directly connecting to a target service and sending requests to obtain information about the running application.

For example, a penetration tester can connect to an FTP server using Netcat and examine its initial response.

### B. Passive Banner Grabbing

Passive banner grabbing involves collecting information without directly sending specially crafted requests to the target service.

Information may be obtained from existing network traffic, service responses already observed, or publicly available information.

Passive techniques generally provide less direct information than active service interaction.

## 5. Banner Grabbing Using Netcat

Netcat is a command-line networking utility that can establish TCP or UDP connections between systems.

It can be used to connect to a specific port and observe the response provided by the running service.

### Basic Syntax

```bash
nc -nv <TARGET-IP> <PORT>
```

### Command Explanation

| Parameter     | Description                        |
| ------------- | ---------------------------------- |
| `nc`          | Executes Netcat.                   |
| `-n`          | Disables DNS name resolution.      |
| `-v`          | Enables verbose output.            |
| `<TARGET-IP>` | IP address of the target machine.  |
| `<PORT>`      | Port number of the target service. |

### Practical 1: FTP Banner Grabbing

The Nmap scan identified the following FTP service:

- Port: 21
- Service: FTP
- Version: vsftpd 2.3.4

Command:

```bash
nc -nv 192.168.56.101 21
```

The FTP server may provides a response :

```text
(192.168.56.101:21) open
220 (vsFTPd 2.3.4)
```

![Banner Grabbing](Screenshots6/banner-ftp.png)

**Observation:**

The response identifies the FTP server as vsftpd 2.3.4.

### Practical 2: SMTP Banner Grabbing

The Nmap scan identified:

- Port: 25
- Service: SMTP
- Software: Postfix smtpd

Command:

```bash
nc -nv 192.168.56.101 25
```

![Banner Grabbing](Screenshots6/banner-smtp.png)

The server returned an SMTP greeting identifying the mail server.

[192.168.56.101] 25 (smtp) open
220 metasploitable.localdomain ESMTP Postfix (Ubuntu)

**Observation:**

The response provides information about the SMTP service and its server identity.

### Practical 3: HTTP Banner Grabbing

The Nmap scan identified:

- Port: 80
- Service: HTTP
- Software: Apache httpd 2.2.8

Command:

```bash
nc -nv 192.168.56.101 80
```

After connecting, send the following HTTP request:

```http
HEAD / HTTP/1.0
Host: 192.168.56.101

```

Press Enter twice after the Host header to complete the request.

The server returned HTTP response headers such as:

```text
HTTP/1.1 200 OK
Date: Thu, 31 Dec 2026 14:20:38 GMT
Server: Apache/2.2.8 (Ubuntu) DAV/2
X-Powered-By: PHP/5.2.4-2ubuntu5.10
Connection: close
Content-Type: text/html

```

![Banner Grabbing](Screenshots6/banner-http.png)

**Observation:**

The HTTP response provides information about the web server and its configuration.

### Practical 4: SSH Banner Grabbing

The Nmap scan identified:

- Port: 22
- Service: SSH
- Version: OpenSSH 4.7p1

Command:

```bash
nc -nv 192.168.56.101 22
```

An SSH server returned a banner similar to:

```text
[192.168.56.101] 22 (ssh) open
SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1

```

![Banner Grabbing](Screenshots6/banner-ssh.png)

**Observation:**

The banner identifies the SSH protocol and server software version.

## 6. Banner Grabbing Using Curl

Curl is a command-line utility used to communicate with servers through protocols such as HTTP and HTTPS.

It can retrieve HTTP response headers without downloading the complete webpage.

### Command

```bash
curl -I http://192.168.56.101
```

### Explanation

- `curl`: Executes the Curl utility.
- `-I`: Requests HTTP response headers.
- The URL specifies the target web server.

The response include:

HTTP/1.1 200 OK
Date: Thu, 31 Dec 2026 14:26:17 GMT
Server: Apache/2.2.8 (Ubuntu) DAV/2
X-Powered-By: PHP/5.2.4-2ubuntu5.10
Content-Type: text/html

## 7. Security Importance of Banner Grabbing

Banner grabbing is useful because exposed service information can help identify potential security weaknesses.

Important security considerations include:

- Outdated software versions may contain known vulnerabilities.
- Unnecessary information disclosure may help an attacker identify the underlying technology.
- Older network services may use insecure communication protocols.
- Exposed service banners can provide information useful for further reconnaissance.

However, identifying an outdated version does not automatically confirm that a vulnerability exists. Further investigation is required.
