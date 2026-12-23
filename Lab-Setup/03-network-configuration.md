# VirtualBox Network Configuration

## 1. Introduction

Network configuration is an important part of setting up a cybersecurity home lab. It allows virtual machines to communicate with each other and, depending on the configuration, access the host system or external networks.

Oracle VirtualBox provides different networking modes that control how virtual machines communicate with other virtual machines, the host operating system, and external networks.

In this home lab, network configuration is required to establish communication between Kali Linux and Metasploitable 2 so that network scanning, service enumeration, vulnerability assessment, and penetration testing exercises can be performed.

## 2. Types of Network Configurations in VirtualBox

VirtualBox provides several networking modes. Each mode has a different purpose depending on the connectivity and isolation requirements.

### A. NAT (Network Address Translation)

**Description:**

NAT is the default networking mode in VirtualBox. It allows a virtual machine to access external networks and the internet through the host system's network connection.

The virtual machine uses VirtualBox's NAT engine to communicate with external networks.

**Uses:**

- Accessing the internet from a virtual machine.
- Downloading software and updates.
- Browsing websites.
- Performing basic online activities.

**Advantages:**

- Easy to configure.
- Provides internet access without complex network settings.
- Incoming connections are blocked by default unless port forwarding is configured.

**Limitations:**

- Virtual machines using separate NAT adapters cannot communicate directly with each other by default.
- Incoming connections require port forwarding.

### B. NAT Network

**Description:**

NAT Network allows multiple virtual machines connected to the same NAT Network to communicate with each other while also accessing external networks through NAT.

Unlike individual NAT mode, NAT Network provides a shared virtual network for multiple virtual machines.

**Uses:**

- Connecting multiple virtual machines.
- Providing internet access to multiple VMs.
- Creating a virtual network for testing client-server applications.

**Advantages:**

- Allows communication between connected virtual machines.
- Provides external network access.
- Supports DHCP for automatic IP address assignment.

**Limitations:**

- Requires creating and configuring a NAT Network.
- External incoming connections may require port forwarding.

### C. Bridged Adapter

**Description:**

Bridged Adapter connects a virtual machine directly to the physical network through the host computer's network interface.

The virtual machine behaves like a separate physical device on the same network as the host system.

**Uses:**

- Network simulation.
- Testing network services.
- Running virtual servers accessible from the physical LAN.
- Testing communication between physical and virtual devices.

**Advantages:**

- Allows virtual machines to receive IP addresses from the physical network.
- Supports communication with other devices on the LAN.
- Allows external devices to access services running on the VM, subject to network and firewall rules.

**Limitations:**

- Exposes the virtual machine to the physical network.
- Requires additional care when using vulnerable machines.
- Network connectivity may depend on the physical network and its security policies.

### D. Host-Only Adapter

**Description:**

Host-Only Adapter creates a private virtual network that allows communication between the host operating system and connected virtual machines.

Virtual machines connected to the same host-only network can communicate with each other.

However, this network does not provide direct internet access by default.

**Uses:**

- Creating isolated cybersecurity labs.
- Performing penetration testing in a controlled environment.
- Communicating between attacker and target machines.
- Testing network services without exposing vulnerable machines to the physical LAN.

**Advantages:**

- Provides communication between the host and virtual machines.
- Allows communication between connected virtual machines.
- Does not require a physical network connection.
- Provides a suitable environment for security testing.

**Limitations:**

- Does not provide direct internet access by default.
- Requires a properly configured host-only network.

### E. Internal Network

**Description:**

Internal Network allows communication only between virtual machines connected to the same named internal network.

Unlike Host-Only networking, the host operating system cannot directly communicate with virtual machines through this network.

It provides an isolated environment for communication between selected virtual machines.

**Uses:**

- Creating isolated penetration testing environments.
- Simulating private networks.
- Testing communication between multiple virtual machines.
- Practicing network attacks and defensive techniques in a controlled lab.

**Advantages:**

- Provides strong network isolation from the host and external networks.
- Allows communication between connected virtual machines.
- Useful for security experiments.

**Limitations:**

- The host operating system cannot directly access the internal network.
- Does not provide internet access by default.
- Requires matching internal network names on connected VMs.

### F. Not Attached

**Description:**

In this mode, VirtualBox recognizes that a virtual network adapter exists, but the adapter is not connected to any network.

It behaves similarly to an Ethernet cable being unplugged.

**Uses:**

- Testing network disconnection scenarios.
- Troubleshooting network connectivity.
- Practicing offline system operations.

**Limitations:**

- No network communication is possible through that adapter.

## 3. Ideal Network Configuration for This Cybersecurity Lab

For this home lab, **Host-Only Adapter** is a recommended configuration because the primary requirement is communication between Kali Linux and Metasploitable 2 without exposing the vulnerable target machine to the physical LAN.

The network setup is intended to work as follows:

- Kali Linux acts as the attacker machine.
- Metasploitable 2 acts as the vulnerable target machine.
- Both virtual machines are connected to the same Host-Only network.
- Both machines receive IP addresses from the same subnet.
- Kali Linux can communicate with Metasploitable 2 for authorized security testing.
- The host operating system can also communicate with both virtual machines.

An alternative is Internal Network if communication between the host and the virtual machines is not required.

## 4. Steps to Configure Host-Only Networking

Follow these steps to configure a Host-Only network in Oracle VirtualBox.

### Step 1: Open VirtualBox Manager

Launch Oracle VirtualBox on the host Windows system.

Select the virtual machine you want to configure.

### Step 2: Open Network Settings

1. Select Kali Linux.
2. Click Settings.
3. Navigate to the Network section.
4. Select Adapter 1.
5. Enable Network Adapter.

### Step 3: Select Host-Only Adapter

1. Under Attached to, select Host-Only Adapter.
2. Select the available Host-Only network interface.
3. Keep the other settings at their defaults unless your lab requires changes.
4. Click OK to save the configuration.

![Kali Linux Network Configuration](Screenshots/kali-network-config.png)

### Step 4: Configure Metasploitable 2

Repeat the same configuration for Metasploitable 2.

Make sure both virtual machines are connected to the same Host-Only network.

![Metasploitable2 Network Configuration](Screenshots/metasploitable2-network-config.png)

### Step 5: Start Both Virtual Machines

Start Kali Linux and Metasploitable 2.

Allow both operating systems to initialize their network interfaces.

## 5. Verifying Network Connectivity

After configuring the network, connectivity should be verified before performing any security testing.

### A. Check IP Address in Kali Linux

Open the Kali Linux terminal and execute:

```bash
ip addr
```

This command displays the network interfaces and their assigned IP addresses.

### B. Check IP Address in Metasploitable 2

Open the Metasploitable 2 terminal and execute:

```bash
ifconfig
```

This displays the network interface configuration and assigned IP address.

![Metasploitable2 IP Address](Screenshots/metasploitable2-ip-address.png)

### C. Test Connectivity Using Ping

From Kali Linux, execute:

```bash
ping <Metasploitable-IP>
```

Replace `<Metasploitable-IP>` with the actual IP address assigned to Metasploitable 2.

![Ping Successful](Screenshots/ping-success.png)

A successful ping response indicates that the two virtual machines can communicate over the configured network.

To stop the ping command, press `Ctrl + C`.

## 6. Network Configuration Used in This Lab

| Component                 | Configuration                                                   |
| ------------------------- | --------------------------------------------------------------- |
| Virtualization Platform   | Oracle VirtualBox                                               |
| Attacker Machine          | Kali Linux                                                      |
| Target Machine            | Metasploitable 2                                                |
| Network Mode              | Host-Only Adapter                                               |
| Network Communication     | Between connected virtual machines                              |
| Connectivity Verification | Ping                                                            |
| Network Isolation         | Separate from the physical LAN and external networks by default |

## 7. Safety and Security Considerations

- Keep intentionally vulnerable machines isolated from public and untrusted networks.
- Avoid using Bridged Adapter for Metasploitable 2 during vulnerability testing.
- Verify the network configuration before conducting penetration testing.
- Do not expose vulnerable services to the internet.
- Perform security testing only on systems owned by you or for which you have permission.

## 8. Conclusion

VirtualBox provides multiple networking modes that allow users to create different types of virtual network environments.

For this Cybersecurity Home Lab, Host-Only networking provides a suitable balance between connectivity and isolation by allowing communication between Kali Linux, Metasploitable 2, and the host system.

Proper network configuration establishes the foundation for further practical activities, including network reconnaissance, port scanning, service enumeration, vulnerability assessment, and penetration testing.
