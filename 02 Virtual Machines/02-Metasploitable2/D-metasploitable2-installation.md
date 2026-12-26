## 1. Introduction

This document explains the process of downloading, extracting, importing, and configuring Metasploitable 2 as a virtual machine using Oracle VirtualBox.

Metasploitable 2 is an intentionally vulnerable Ubuntu-based Linux virtual machine developed by Rapid7 for penetration testing and cybersecurity training.

Unlike Kali Linux, Metasploitable 2 is distributed as a pre-built virtual machine. Therefore, it does not require a traditional operating system installation using an ISO image.

In this Cybersecurity Home Lab, Metasploitable 2 acts as the target machine against which security testing will be performed using Kali Linux.

## 2. Prerequisites

Before starting the setup, ensure that the following requirements are available:

- Oracle VirtualBox installed on the host system.
- Metasploitable 2 virtual machine archive.
- Sufficient storage space for downloading and extracting the archive.
- At least 512 MB of RAM available for the virtual machine.
- A properly configured isolated virtual network.

### Required Downloads

**Metasploitable 2:**

Download the pre-built virtual machine from:

https://sourceforge.net/projects/metasploitable/

![Metasploitable2 ISO File](Screenshots3/metasploitable-iso.png)

**Oracle VirtualBox:**

https://www.virtualbox.org/wiki/Downloads

## 3. Downloading Metasploitable 2

1. Open the official Metasploitable 2 download page.
2. Navigate to the available download files.
3. Download the Metasploitable 2 compressed archive.
4. Wait for the download to complete.
5. Verify that the downloaded archive is available on your computer.

## 4. Extracting the Downloaded Archive

After downloading Metasploitable 2, extract the compressed archive.

1. Navigate to the folder containing the downloaded ZIP file.
2. Right-click on the archive.
3. Select **Extract All** or use an extraction utility such as 7-Zip.
4. Select the destination folder.
5. Wait for the extraction process to complete.

The extracted directory contains the pre-configured virtual machine files, including the virtual hard disk file (`.vmdk`).

The VMDK file contains the virtual machine's operating system and data.

**Note** - You can use Winrar to extract metasploitable2 iso file for ease.

![Winrar Extraction](Screenshots3/winrar-extraction.png)

## 5. Creating a New Virtual Machine in VirtualBox

1. Open Oracle VirtualBox.
2. Click on the **New** button.
3. Enter the virtual machine name as `Metasploitable 2`.
4. Select the operating system type as **Linux**.
5. Select the version as **Ubuntu (32-bit)**.
6. Allocate approximately 512 MB to 1 GB of RAM.
7. Select the option to use an existing virtual hard disk when prompted.
8. Browse to the extracted Metasploitable 2 folder.
9. Select the `Metasploitable.vmdk` file.
10. Complete the virtual machine creation process.

**Important:** Do not create a new blank virtual hard disk. Use the existing VMDK file supplied with Metasploitable 2.

## 6. Configuring Virtual Machine Settings

After creating the virtual machine, verify its configuration.

Recommended settings:

- **Operating System:** Ubuntu (32-bit).
- **RAM:** 512 MB or 1 GB.
- **Processors:** 1 CPU core.
- **Storage:** Existing Metasploitable 2 VMDK.
- **Network:** Host-Only Adapter.

These settings can be adjusted according to the available host system resources.

## 7. Starting Metasploitable 2

1. Select the Metasploitable 2 virtual machine.
2. Click **Start**.
3. Wait for the operating system to boot.
4. The Metasploitable 2 login prompt will appear.

### Default Login Credentials

The default login credentials are:

- **Username:** `msfadmin`
- **Password:** `msfadmin`

Enter these credentials to access the machine.

## 8. Security Considerations

Metasploitable 2 contains intentionally vulnerable services and configurations. Therefore, certain precautions must be followed:

- Never expose the virtual machine directly to the public internet.
- Avoid using Bridged Adapter networking.
- Prefer Host-Only or Internal Network configurations.
- Do not store personal or sensitive information inside the virtual machine.
- Perform security testing only within the controlled home lab.
- Take a virtual machine snapshot before conducting exploitation experiments.

## 9. Conclusion

Metasploitable 2 was successfully configured as a virtual machine using Oracle VirtualBox.

The machine serves as the intentionally vulnerable target in this Cybersecurity Home Lab and provides an environment for practicing network scanning, service enumeration, vulnerability assessment, and penetration testing.

After configuring network connectivity with Kali Linux, the lab becomes ready for practical cybersecurity exercises.
