## 1. Introduction

Wireshark is an open-source network protocol analyzer used to capture, monitor, and analyze network traffic in real time. It allows users to inspect individual network packets and understand how data is communicated between different devices over a network.

It is widely used by cybersecurity professionals, network administrators, and penetration testers for network troubleshooting, traffic analysis, protocol inspection, and security monitoring.

Wireshark provides detailed information about network packets, including source and destination IP addresses, protocols, ports, packet lengths, and communication details.

In this cybersecurity home lab, Wireshark is used on the Kali Linux virtual machine to capture and analyze network traffic exchanged between Kali Linux and the intentionally vulnerable Metasploitable 2 virtual machine.

![Wireshark](Screenshots4/wireshark-pac.png)

## 2. Purpose of Wireshark in the Home Lab

Wireshark is used to understand the network communication taking place during different penetration-testing activities.

The primary purposes of using Wireshark in this lab are:

- To capture network packets exchanged between Kali Linux and Metasploitable 2.
- To analyze network traffic generated during Nmap scanning.
- To observe TCP connections and communication patterns.
- To inspect HTTP requests and responses.
- To analyze FTP communication and understand the risks of unencrypted protocols.
- To observe network traffic generated during Metasploit exploitation.
- To identify unusual or suspicious network communication.
- To understand how different network protocols operate at the packet level.

## 3. Key Features of Wireshark

### 3.1 Live Packet Capture

Wireshark captures network packets in real time through the selected network interface. This allows users to observe communication between connected machines.

### 3.2 Protocol Analysis

It supports the analysis of numerous network protocols, including TCP, UDP, HTTP, FTP, DNS, ARP, and ICMP.

### 3.3 Packet Filtering

Wireshark provides display filters that allow users to isolate specific packets based on protocols, IP addresses, ports, and other packet fields.

### 3.4 Packet Inspection

Users can examine individual packets to understand their structure, headers, flags, and data.

### 3.5 Follow Network Streams

The Follow Stream feature allows users to reconstruct and examine communication exchanged between two endpoints.

### 3.6 Capture File Management

Wireshark allows captured network traffic to be saved in files for later analysis and documentation.

## 4. Important Components of Wireshark

### 4.1 Packet List Pane

Displays the captured packets in a tabular format, including packet number, time, source, destination, protocol, length, and information.

### 4.2 Packet Details Pane

Displays detailed information about the selected packet, including its different protocol layers and header fields.

### 4.3 Packet Bytes Pane

Displays the raw packet data in hexadecimal and ASCII formats.

### 4.4 Display Filter Bar

Allows users to filter captured packets and display only the traffic relevant to their analysis.

## 5. Commonly Used Wireshark Display Filters

The following display filters are useful for analyzing traffic in the home lab.

### 5.1 Filter Traffic by IP Address

```text
ip.addr == <target-ip>
```

Displays packets where the specified IP address is either the source or destination.

### 5.2 Filter TCP Traffic

```text
tcp
```

Displays only TCP packets.

### 5.3 Filter UDP Traffic

```text
udp
```

Displays only UDP packets.

### 5.4 Filter HTTP Traffic

```text
http
```

Displays HTTP packets captured during communication with web applications.

### 5.5 Filter FTP Traffic

```text
ftp
```

Displays FTP protocol packets and helps analyze FTP communication.

### 5.6 Filter DNS Traffic

```text
dns
```

Displays DNS queries and responses exchanged between devices.

### 5.7 Filter ICMP Traffic

```text
icmp
```

Displays ICMP packets, commonly used during ping operations and network connectivity testing.

### 5.8 Filter TCP SYN Packets

```text
tcp.flags.syn == 1
```

Displays TCP packets with the SYN flag set, which helps analyze connection establishment and scanning activities.

### 5.9 Filter TCP Reset Packets

```text
tcp.flags.reset == 1
```

Displays TCP packets with the RST flag set, which can help investigate rejected or reset connections.

### 5.10 Filter HTTP Requests

```text
http.request
```

Displays HTTP request packets sent by clients to web servers.

## 6. Practical Usage with Metasploitable 2

In this cybersecurity home lab, Wireshark is used to monitor and analyze network communication between Kali Linux and Metasploitable 2.

The following practical activities demonstrate how Wireshark can be integrated into different penetration-testing exercises.

### 6.1 Analyzing Nmap Scanning Traffic

Wireshark can capture the network packets generated when Nmap scans the Metasploitable 2 machine.

Practical workflow:

1. Start Wireshark in Kali Linux.
2. Select the network interface connected to the isolated lab network.
3. Start packet capture.
4. Execute an Nmap scan against the Metasploitable 2 IP address.
5. Apply a TCP display filter.
6. Observe SYN, SYN-ACK, and RST packets exchanged during scanning.

This exercise helps understand how Nmap performs port scanning and how different TCP responses indicate port states.

### 6.2 Analyzing Metasploit Network Traffic

Wireshark can be used to observe network communication generated during controlled exploitation activities using Metasploit Framework.

Practical workflow:

1. Start packet capture in Wireshark.
2. Launch Metasploit Framework in Kali Linux.
3. Perform an authorized penetration-testing exercise against Metasploitable 2.
4. Observe the packets exchanged between the two machines.
5. Analyze the TCP connections and communication patterns.

This exercise helps understand how exploitation attempts generate network traffic and how communication takes place between an attacking machine and a target system.

### 6.3 Analyzing FTP Traffic

Metasploitable 2 contains an FTP service that can be used for understanding file transfer communication.

Practical workflow:

1. Start Wireshark packet capture.
2. Connect to the FTP service running on Metasploitable 2 from Kali Linux.
3. Perform basic FTP operations using test credentials.
4. Apply the FTP display filter.
5. Examine FTP commands and server responses.

This exercise demonstrates how FTP communication works and why unencrypted FTP can expose authentication information.

### 6.4 Analyzing HTTP Traffic

Metasploitable 2 contains intentionally vulnerable web applications that can be accessed from Kali Linux.

Practical workflow:

1. Start Wireshark packet capture.
2. Access a web application hosted on Metasploitable 2.
3. Generate HTTP requests by browsing the application.
4. Apply the HTTP display filter.
5. Examine HTTP requests, response codes, headers, and cookies.

This exercise helps understand client-server communication and the security risks associated with transmitting sensitive information over unencrypted HTTP connections.

### 6.5 Understanding TCP Three-Way Handshake

Wireshark can be used to observe how TCP connections are established between Kali Linux and Metasploitable 2.

The three stages of the TCP handshake are:

1. SYN: The client sends a connection request to the server.
2. SYN-ACK: The server acknowledges the request and responds.
3. ACK: The client acknowledges the server's response, establishing the connection.

This exercise helps understand TCP connection establishment and the role of TCP flags in network communication.

### 6.6 Identifying Suspicious Network Activity

Wireshark can help investigate unusual network communication generated during penetration-testing exercises.

Practical workflow:

1. Capture traffic exchanged between Kali Linux and Metasploitable 2.
2. Examine repeated connection attempts and unexpected communication.
3. Analyze source and destination IP addresses.
4. Inspect unusual TCP connections and packet patterns.
5. Document observations for further security analysis.

This exercise provides basic experience in network monitoring and traffic investigation.

## 7. Important Network Protocols Observed in the Home Lab

| Protocol | Purpose |
|---|---|
| TCP | Provides reliable connection-oriented communication. |
| UDP | Provides connectionless communication. |
| HTTP | Used for communication between web clients and servers. |
| FTP | Used for transferring files over a network. |
| DNS | Translates domain names into IP addresses. |
| ARP | Maps IPv4 addresses to MAC addresses on a local network. |
| ICMP | Used for network diagnostics and error reporting. |

## 8. Importance of Wireshark in Penetration Testing

Wireshark is an important tool in penetration testing because it provides visibility into network communication and allows security professionals to inspect packets exchanged between systems.

It helps identify network protocols, analyze connection behavior, investigate suspicious communication, and understand how different security-testing activities affect network traffic.

Unlike Nmap and Metasploit, which are primarily used for scanning and exploitation, Wireshark focuses on observing and analyzing the network traffic generated during these activities.

## 9. Conclusion

Wireshark is a powerful network protocol analyzer that provides detailed visibility into network communication.

In this cybersecurity home lab, Wireshark is used alongside Nmap and Metasploit Framework to analyze the network traffic exchanged between Kali Linux and Metasploitable 2.

It provides practical experience in packet capture, protocol analysis, TCP communication, and network traffic investigation.

By combining Wireshark with other penetration-testing tools, the home lab provides a better understanding of both the security-testing process and the underlying network communication.

**Note:** All packet captures and traffic analysis activities in this project are performed within an authorized and isolated virtual lab environment. Captured traffic may contain sensitive information, so only test credentials and lab-generated data should be used.
