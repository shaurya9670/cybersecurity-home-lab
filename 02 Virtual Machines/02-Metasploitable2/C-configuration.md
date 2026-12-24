## 1. Introduction

Metasploitable 2 is an intentionally vulnerable virtual machine used as a target for penetration testing and vulnerability assessment. It must be configured carefully to prevent accidental exposure to external networks.

In this home lab, Metasploitable 2 is configured to communicate with Kali Linux through an isolated network.

## 2. Recommended Network Configuration

The recommended configuration for Metasploitable 2 is **Host-only Adapter**.

This allows Kali Linux and Metasploitable 2 to communicate with each other while keeping the vulnerable machine isolated from the external network.

![Metasploitable2 Network Configuration](Screenshots3/metasploitable2-network-config.png)

### Configuration Details

| Setting | Recommended Value |
|---|---|
| Network Adapter | Adapter 1 |
| Attached To | Host-only Adapter |
| Adapter Name | Same Host-only network used by Kali Linux |
| Cable Connected | Enabled |
| Promiscuous Mode | Deny |
| MAC Address | Automatically generated |

**Important:** The Host-only adapter selected for Metasploitable 2 must be the same one selected for Kali Linux.

## 3. Steps to Configure the Network

1. Open Oracle VirtualBox.
2. Select the Metasploitable 2 virtual machine.
3. Open **Settings → Network**.
4. Under Adapter 1, enable **Enable Network Adapter**.
5. Select **Host-only Adapter** under Attached To.
6. Choose the same Host-only network used by Kali Linux.
7. Ensure that **Cable Connected** is enabled.
8. Click **OK** to save the settings.
9. Start the Metasploitable 2 virtual machine.

## 4. Verify Network Configuration

After starting Metasploitable 2, log in using its default credentials:

- **Username:** `msfadmin`
- **Password:** `msfadmin`

Open the terminal and execute:

```bash
ifconfig
```

This command displays the network interfaces and their assigned IP addresses.

Identify the IP address assigned to the active network interface.

To check the network configuration from Kali Linux, execute:

```bash
ip addr
```

Both virtual machines should have IP addresses belonging to the same Host-only subnet.

## 5. Test Connectivity with Kali Linux

To verify communication between Kali Linux and Metasploitable 2, open the Kali Linux terminal and execute:

```bash
ping <Metasploitable-IP>
```

Replace `<Metasploitable-IP>` with the actual IP address of Metasploitable 2.

For example:

```bash
ping 192.168.56.101
```

If connectivity is working, Kali Linux should receive replies from Metasploitable 2. If there are no replies, check the adapter settings, IP addresses, and subnet configuration.

## 6. Network Configuration for the Home Lab

The following configuration is recommended for this lab:

| Virtual Machine | Network Configuration | Purpose |
|---|---|---|
| Kali Linux | Host-only Adapter | Attacker machine |
| Metasploitable 2 | Host-only Adapter | Vulnerable target |

Both machines should use the same Host-only network to communicate with each other.

## 7. Security Recommendations

- Keep Metasploitable 2 isolated from public and external networks.
- Do not use a Bridged Adapter for the vulnerable machine.
- Avoid storing personal or sensitive information inside the vulnerable VM.
- Take a VirtualBox snapshot before performing penetration testing.
- Perform scanning and exploitation only within this authorized lab environment.
- Do not expose vulnerable services to the internet.
