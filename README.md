This project documents the successful setup and configuration of a dedicated cybersecurity laboratory using Oracle VirtualBox, Windows 10 and FLARE-VM. The lab is designed to provide a controlled virtualized environment for malware analysis, reverse engineering, digital forensics and threat intelligence research.

The project covers virtual machine configuration, FLARE-VM deployment, network configuration, security considerations, technical challenges encountered and their respective resolutions.

## **Project Objectives**

- Establish a controlled environment for malware analysis and cybersecurity research.
- Install and configure FLARE-VM for malware analysis and reverse engineering.
- Develop practical skills in virtualization and Windows system administration.
- Implement network isolation and virtual machine recovery mechanisms.
- Troubleshoot installation, configuration and software dependency issues.
- Build a foundation for advanced threat intelligence investigations.

## **Technologies and Tools Used**

| Technology                 | Purpose                                       |
| -------------------------- | --------------------------------------------- |
| Oracle VirtualBox          | Virtualization and virtual machine management |
| Windows 10                 | Guest operating system                        |
| FLARE-VM                   | Malware analysis and reverse engineering      |
| PowerShell                 | Installation and system administration        |
| Chocolatey                 | Software package and dependency management    |
| Group Policy Editor        | Windows configuration management              |
| VirtualBox Guest Additions | Virtual machine usability and integration     |
| VirtualBox Snapshots       | System recovery and restoration               |

## **Virtual Machine Specifications**

| Component                   | Configuration       |
| --------------------------- | ------------------- |
| Operating System            | Windows 10 (64-bit) |
| RAM                         | 4 GB                |
| CPU                         | 2 cores             |
| Storage                     | 60 GB               |
| Hypervisor                  | Oracle VirtualBox   |
| Final Network Configuration | Host-Only Adapter   |

## **Lab Setup and Implementation**

### **1. Virtual Machine Configuration**

A Windows 10 virtual machine was created using Oracle VirtualBox. The virtual machine was configured with the necessary computing resources to support FLARE-VM installation and cybersecurity research activities.

An initial snapshot was created to provide a recovery point before making significant system changes.

### **2. Windows Environment Preparation**

The Windows operating system was prepared to accommodate the requirements of FLARE-VM. System configurations were adjusted within the dedicated laboratory environment to address installation compatibility issues.

Hidden files, folders and file extensions were made visible to improve file inspection during future malware analysis activities.

### **3. VirtualBox Guest Additions**

VirtualBox Guest Additions was installed to improve interaction between the host and guest operating systems.

Clipboard sharing, full-screen functionality and shared folders were configured during the setup process.

### **4. FLARE-VM Installation**

FLARE-VM, an open-source Windows-based collection of software tools developed for reverse engineering and malware analysis, was installed in the virtual machine.

The installation involved:

- Verifying PowerShell compatibility.
- Obtaining the installation script from the official FLARE-VM GitHub repository.
- Addressing installation restrictions and dependency issues.
- Installing missing Chocolatey packages.
- Verifying successful installation by launching FLARE-VM tools.

### **5. Network Configuration and Snapshot Management**

Following the successful installation of FLARE-VM, the virtual machine's network configuration was changed to Host-Only mode to reduce external network exposure.

A final snapshot was created to preserve the configured laboratory environment and support recovery during future investigations.

## **Challenges and Resolutions**

| Challenge                                      | Resolution                                                                      |
| ---------------------------------------------- | ------------------------------------------------------------------------------- |
| Windows Updates interfering with installation  | Adjusted update configurations within the dedicated lab environment.            |
| PowerShell execution policy restrictions       | Addressed script execution restrictions during installation.                    |
| Missing FLARE-VM dependencies                  | Manually installed missing Chocolatey packages.                                 |
| Windows Defender interfering with installation | Addressed security software compatibility within the dedicated virtual machine. |
| VirtualBox shared folder inaccessible          | Reinstalled Guest Additions and corrected folder permissions.                   |

## **Security Considerations**

Malware analysis requires appropriate containment measures to prevent unintended exposure to production systems and networks.

Before conducting live malware analysis, the following precautions should be observed:

- Use a dedicated virtual machine.
- Disable shared folders and clipboard sharing during live malware analysis.
- Ensure appropriate network isolation from the host and production environments.
- Maintain clean virtual machine snapshots.
- Avoid storing sensitive information or personal credentials within the laboratory.
- Conduct research strictly within authorized environments.

Host-Only networking reduces external network exposure but does not completely isolate the virtual machine from its host.

## **Technical Skills Demonstrated**

- Virtualization and virtual machine management
- Windows system administration
- PowerShell fundamentals
- Malware analysis environment configuration
- Cybersecurity laboratory deployment
- Network isolation and configuration
- Software dependency management
- Technical troubleshooting
- System recovery and snapshot management
- Technical documentation

## **Project Outcome**

The Advanced Cybersecurity Operations & Threat Intelligence Lab was successfully configured, with FLARE-VM installed and its tools verified.

The completed laboratory provides a practical foundation for developing hands-on skills in malware analysis, reverse engineering, digital forensics and cyber threat intelligence.

## **Future Improvements**

Future activities planned for the laboratory include:

- Static and dynamic malware analysis.
- Windows executable analysis.
- Malware behavior monitoring.
- Indicators of Compromise (IOC) extraction.
- Network traffic analysis.
- YARA rule development.
- MITRE ATT&CK technique mapping.
- Threat intelligence research and reporting.
- Digital forensic investigations.

## **References**

- [Oracle VirtualBox](https://www.virtualbox.org/?utm_source=chatgpt.com)
- [Microsoft Windows 10](https://www.microsoft.com/en-us/software-download/windows10?utm_source=chatgpt.com)
- [FLARE-VM Official GitHub Repository](https://github.com/mandiant/flare-vm?utm_source=chatgpt.com)
- [Chocolatey](https://chocolatey.org/?utm_source=chatgpt.com)

## **Author**

**Hauwa Muhammad Bukar**

International Cybersecurity and Digital Forensics Academy (ICDFA)

**Course:** ACO801 – Advanced Threat Intelligence

**Project Completion Date:** February 8, 2025

## **Disclaimer**

This project is strictly intended for educational purposes, defensive cybersecurity research and authorized malware analysis. All activities should be conducted within appropriately controlled laboratory environments and in compliance with applicable laws and ethical cybersecurity practices.
