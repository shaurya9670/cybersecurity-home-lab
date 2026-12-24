## 1. Introduction

Network configuration is an important part of setting up a virtual cybersecurity home lab.

Oracle VirtualBox provides different networking modes that allow virtual machines to communicate with each other, the host operating system, and external networks.

In this Cybersecurity Home Lab, network configuration is used to establish communication between Kali Linux and intentionally vulnerable machines such as Metasploitable 2.

The main objective is to create a controlled and isolated network environment where security testing can be performed safely.

## 2. Purpose of Network Configuration

The network configuration in this lab serves the following purposes:

- Establish communication between Kali Linux and target machines.
- Allow network scanning and host discovery.
- Enable vulnerability assessment and penetration testing.
- Provide a controlled environment for network security experiments.
- Prevent vulnerable machines from being unnecessarily exposed to external networks.
- Allow internet access when required for updates and downloads.

## 3. Types of VirtualBox Network Configurations

Oracle VirtualBox provides several networking modes. Each mode has a different purpose and level of network accessibility.

### A. NAT (Network Address Translation)

NAT allows a virtual machine to access external networks and the internet through the host machine's network connection.

### B. NAT Network

NAT Network allows multiple virtual machines connected to the same NAT Network to communicate with each other while also accessing external networks.

### C. Bridged Adapter

Bridged networking connects a virtual machine directly to the physical network through the host machine's network interface.

The virtual machine receives an IP address from the physical network's DHCP server, if available.

### D. Host-Only Adapter

Host-Only networking creates a private network between the host operating system and virtual machines connected to the same host-only network.

Virtual machines can communicate with each other without requiring access to the external network.

### E. Internal Network

Internal networking allows virtual machines connected to the same named internal network to communicate with each other.

The host operating system cannot directly communicate with these machines through that internal network.

## 4. Recommended Network Configuration for This Home Lab

For this Cybersecurity Home Lab, Host-Only Networking is recommended as the primary network mode.

It allows Kali Linux and Metasploitable 2 to communicate within a private virtual network without exposing the vulnerable target machine directly to the physical LAN.

### Recommended Setup

- **Kali Linux:** Host-Only Adapter.
- **Metasploitable 2:** Host-Only Adapter.

An optional second NAT adapter can be enabled on Kali Linux when internet access is required for downloading updates or tools.

### Why Host-Only Networking?

- Provides communication between attacker and target machines.
- Keeps the vulnerable target separate from the physical LAN.
- Allows safe practice of network scanning and penetration testing.
- Provides communication with the host operating system for management and troubleshooting.

## 5. Configuring Host-Only Networking in VirtualBox

Follow these steps to configure the Host-Only network:

1. Open Oracle VirtualBox.
2. Navigate to **Tools → Network** or the Host Network Manager, depending on your VirtualBox version.
3. Create a Host-Only network if one does not already exist.
4. Check its IPv4 address and DHCP configuration.
5. Open the Kali Linux virtual machine settings.
6. Navigate to **Network → Adapter 1**.
7. Enable Network Adapter.
8. Select **Host-Only Adapter** from the Attached To dropdown.
9. Choose the created host-only network.

![Network Configuration](Screenshots2/network-config.png)


## 6. Important Network Commands

| Command | Purpose |
|---|---|
| `ip addr` | Displays IP addresses and network interfaces |
| `ip route` | Displays routing information |
| `ifconfig` | Displays network interface information |
| `ping` | Tests network connectivity |
| `ip link` | Displays network interface status |
| `nmap -sn` | Performs network host discovery |

## 7. Security Considerations

- Keep intentionally vulnerable machines isolated from the physical network.
- Avoid using Bridged Adapter for vulnerable target machines.
- Use Host-Only or Internal Network for controlled security testing.
- Do not expose vulnerable services to the public internet.
- Use NAT on Kali Linux only when external network access is required.
- Verify network settings before conducting penetration testing.

## 8. Conclusion

Network configuration establishes communication between the virtual machines in the Cybersecurity Home Lab.

Host-Only Networking provides a suitable environment for connecting Kali Linux with Metasploitable 2 while keeping the vulnerable target separate from the physical LAN.

This configuration provides the foundation for practical exercises involving network scanning, service enumeration, vulnerability assessment, and penetration testing.
