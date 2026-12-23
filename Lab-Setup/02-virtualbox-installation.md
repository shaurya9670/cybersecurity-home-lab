# Oracle VirtualBox – Installation and Setup

## 1. Introduction

Oracle VirtualBox is a free and open-source virtualization software that allows users to create and run multiple virtual machines on a single physical computer.

In this Cybersecurity Home Lab, VirtualBox is used as the primary virtualization platform to create an isolated environment for running Kali Linux and Metasploitable 2.

It allows both operating systems to run independently while sharing the hardware resources of the host machine.

## 2. System Requirements

The following are the basic requirements for setting up this lab:

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Software | Oracle VirtualBox |
| Processor | 64-bit processor with virtualization support |
| RAM | Minimum  8 GB (recommend) |
| Storage | Sufficient free disk space for virtual machines |
| Virtual Machines | Kali Linux and Metasploitable 2 |

*Note: Actual resource requirements depend on the configuration of individual virtual machines.*

## 3. Downloading Oracle VirtualBox

Oracle VirtualBox can be downloaded from its official website.

**Official Download Link:**

https://www.virtualbox.org/wiki/Downloads

Steps:

1. Visit the official Oracle VirtualBox download page.
2. Select the Windows hosts package.
3. Download the latest stable version available.
4. Wait for the installer to finish downloading.

## 4. Installation Process

Follow these steps to install VirtualBox on the host system:

1. Locate the downloaded VirtualBox installer.
2. Double-click the installer to start the installation.
3. Click Next to proceed.
4. Review the installation components and select the required features.
5. Choose the installation directory or keep the default location.
6. Proceed with the installation.
7. Accept any required network interface installation prompts.
8. Click Install and wait for the installation to complete.
9. Click Finish to launch Oracle VirtualBox.

## 5. Verifying the Installation

After installation:

1. Open Oracle VirtualBox.
2. Verify that the VirtualBox Manager interface appears correctly.
3. Check that the application opens without installation errors.
4. Confirm that the software is ready for creating and managing virtual machines.

Successful installation prepares the host system for deploying the virtual machines required for the cybersecurity lab.

![VirtualBox Installed](Screenshots/virtualbox-installed.png)

## 6. Initial VirtualBox Configuration

Before creating virtual machines, the following configurations should be considered:

- **Default Machine Folder:** Select a suitable storage location for virtual machine files.
- **Virtual Machine Resources:** Allocate appropriate RAM and CPU resources based on the host system.
- **Virtual Networking:** Prepare a suitable virtual network for communication between Kali Linux and Metasploitable 2.
- **Storage Management:** Ensure sufficient disk space is available for virtual machine disks and snapshots.

The network configuration will be documented separately in the Network Configuration section.

## 7. Installation Verification

The installation is considered successful when:

- Oracle VirtualBox launches without errors.
- The VirtualBox Manager interface is accessible.
- New virtual machines can be created.
- Virtual machine settings and resources can be configured.

