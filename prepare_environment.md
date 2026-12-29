[Back to README.md](README.md)

# Prepare Environment - Kali Linux

Preparing a Kali Linux environment involves setting up an isolated, verified, and up-to-date Debian-based workspace for authorized penetration testing, auditing, and security research. Depending on your workflow and hardware needs, you can deploy Kali Linux as a local bare-metal installation, inside a virtual machine, or through Windows Subsystem for Linux (WSL)

---

## A Bare-Metal installation

A bare-metal installation replaces your current operating system with Kali Linux. However, if you are a practitioner who simply wants to learn cybersecurity skills, installing it directly on your primary hardware is generally not recommended

### Guidelines: 

1.  Download the official ISO installation image directly from the Kali Linux website (kali.org/get-kali), selecting the installer that matches your system's CPU architecture (such as 64-bit for standard Intel/AMD systems or Apple Silicon (ARM64))

2. Download a USB flashing utility—such as Rufus (for Windows) or balenaEtcher (for Windows, macOS, and Linux)—to write the Kali Linux ISO onto a USB flash drive and create your bootable installation media

3. Plug the bootable USB drive into your computer and restart the system. During startup, enter the UEFI or BIOS settings (or open the one-time boot menu) and select the USB drive as your primary boot device

4. Follow the on-screen menu instructions to complete the Kali Linux installation on your computer

<mark>**Warning:** A bare-metal installation will completely wipe your existing operating system and all stored data on the target drive. Back up any important files before proceeding</mark>

## Install inside the Virtual Machine (VM)

Installing Kali Linux inside a virtual machine (VM) follows nearly the same installation steps as a bare-metal setup, but runs inside an isolated virtual environment. Because it uses a virtual hard disk rather than your physical drive, it leaves your host operating system and personal files completely untouched—making it the recommended setup for cybersecurity practitioners and learners

### Guidelines:

1. Install a Hypervisor: Set up a virtualization platform on your host machine (such as VirtualBox, VMware Workstation, or Hyper-V)

2. Download Kali Media: Grab either the Installer ISO (to walk through the standard graphical installation menu) or a Pre-Built VM Image from Kali's official downloads page for faster setup

3. Create the Virtual Machine: Allocate virtual resources—typically at least 2 CPU cores, 4 GB RAM (8 GB recommended), and 40–80 GB of dynamically allocated virtual disk space—and attach the downloaded ISO

4. Run the Installer: Boot the VM and follow the same on-screen prompts as a bare-metal installation (language, keyboard layout, hostname, user account, disk partitioning on the virtual drive, and desktop environment selection)

5. Take a Clean Snapshot: Once installation completes and you run initial updates (sudo apt update && sudo apt full-upgrade -y), take a baseline VM snapshot before starting your lab work

## Installing Kali Linux on WSL (Windows Subsystem for Linux)

Running Kali Linux on WSL 2 lets you execute Linux command-line tools directly inside Windows without dual-booting or managing a separate full-screen virtual machine. It starts in seconds, shares seamless file access with your Windows host, and uses minimal system resources

### Guidelines:

1. Enable WSL 2 (If Not Already Installed)
Open PowerShell or Windows Terminal as Administrator and check or install WSL:powershell
```bash
wsl --install --no-distribution
```

2. Set WSL 2 as the Default Version
Ensure new distributions use the WSL 2 architecture:powershell
```bash
wsl --set-default-version 2
```

3. Install Kali Linux
Install the official image directly from the command line:powershell
```bash
wsl --install -d kali-linux
```

4. Launch Kali Linux
```bash
wsl -d kali-linux
```

[Back to README.md](README.md)