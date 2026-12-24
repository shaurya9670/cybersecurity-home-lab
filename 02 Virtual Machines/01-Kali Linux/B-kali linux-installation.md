## 1. Introduction

This document explains the step-by-step process of installing Kali Linux as a virtual machine using Oracle VirtualBox.

Kali Linux is a Debian-based Linux distribution widely used for penetration testing, ethical hacking, vulnerability assessment, and cybersecurity research.

In this Cybersecurity Home Lab, Kali Linux is installed as the primary attacker machine, which will be used to perform security testing against intentionally vulnerable virtual machines.

## 2. Prerequisites

Before starting the installation, the following requirements are needed:

- Oracle VirtualBox installed on the host system.
- Kali Linux ISO image downloaded from the official website.
- Sufficient RAM and storage space.
- A 64-bit processor with virtualization support enabled.
- A stable internet connection (recommended).

### Required Downloads

**Kali Linux ISO:**

Download the official Kali Linux installer ISO from:

[https://www.kali.org/get-kali/](https://www.kali.org/get-kali/)

![Required Platform of Linux](Screenshots2/iso-image.png)

**Oracle VirtualBox:**

Download VirtualBox from:

[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

## 3. Creating a New Virtual Machine

1. Open Oracle VirtualBox.
2. Click on the **New** button.
3. Enter the virtual machine name as `Kali Linux`.
4. Select the downloaded Kali Linux ISO file.
5. Choose the appropriate Linux operating system type and Debian 64-bit version.
6. Allocate the required RAM and processor resources.
7. Create a virtual hard disk for installation.

## 4. Virtual Machine Resource Allocation

The virtual machine requires hardware resources from the host computer.

The following resources should be allocated according to the available system specifications:

- **RAM:** 4 GB recommended for a basic setup.
- **Processors:** 2 CPU cores recommended.
- **Storage:** 40 GB or more recommended.
- **Architecture:** 64-bit.

Resource allocation should be balanced so that the host operating system continues to function smoothly.

## 5. Starting the Installation

1. Select the newly created Kali Linux virtual machine.
2. Click **Start**.
3. The Kali Linux boot menu will appear.
4. Select **Graphical Install** to begin the installation process.

## 6. Installation Configuration

Follow the installation wizard and configure the following settings:

### Language Selection

Choose the preferred language for the operating system.

### Location Selection

Select your country and region.

### Keyboard Configuration

Choose the appropriate keyboard layout.

### Network Configuration

Allow the installer to configure the network automatically using DHCP, if available.

### Hostname Configuration

Enter a hostname for the virtual machine, such as `kali`.

### User Account Configuration

Create a username and password for the Kali Linux user account.

### Disk Partitioning

Select the guided partitioning option for a beginner-friendly installation.

Choose the virtual hard disk created earlier and follow the partitioning instructions.

### Software Selection

Select the desired desktop environment and essential system utilities.

### GRUB Bootloader Installation

Install the GRUB bootloader on the virtual hard disk when prompted.

## 7. Completing the Installation

1. Wait for the installation process to finish.
2. Select the option to reboot the virtual machine.
3. Remove or detach the installation ISO if it remains mounted.
4. Allow the virtual machine to boot from its virtual hard disk.
5. Log in using the credentials created during installation.

Kali Linux should now be successfully installed and ready for initial configuration.

## 8. Post-Installation Verification

After logging in, perform the following checks:

### Check Operating System Information

Open the terminal and execute:

```bash
cat /etc/os-release
```

This displays the installed operating system information.

### Check Kernel Information

```bash
uname -r
```

This displays the Linux kernel version.

### Update Package Lists

```bash
sudo apt update
```

This refreshes the package information from the configured repositories.

### Upgrade Installed Packages

```bash
sudo apt full-upgrade
```

This upgrades installed packages to their available versions. Review the proposed changes before confirming.

## 9. Conclusion

Kali Linux was installed successfully as a virtual machine using Oracle VirtualBox.

This virtual machine serves as the primary attacker machine in the Cybersecurity Home Lab and provides an environment for learning and practicing network reconnaissance, vulnerability assessment, penetration testing, and other cybersecurity activities.

The installation establishes the foundation for future practical security testing within the isolated virtual lab environment.

