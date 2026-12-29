# Prepare Environment - Kali Linux

Preparing a Kali Linux environment involves setting up an isolated, verified, and up-to-date Debian-based workspace for authorized penetration testing, auditing, and security research. Depending on your workflow and hardware needs, you can deploy Kali Linux as a local bare-metal installation, inside a virtual machine, or through Windows Subsystem for Linux (WSL)

---

## Metal installation

A bare-metal installation replaces your current operating system with Kali Linux. However, if you are a practitioner who simply wants to learn cybersecurity skills, installing it directly on your primary hardware is generally not recommended

### Simple guidelines: 

1.  Download the official ISO installation image directly from the Kali Linux website (kali.org/get-kali), selecting the installer that matches your system's CPU architecture (such as 64-bit for standard Intel/AMD systems or Apple Silicon (ARM64))

2. Download a USB flashing utility—such as Rufus (for Windows) or balenaEtcher (for Windows, macOS, and Linux)—to write the Kali Linux ISO onto a USB flash drive and create your bootable installation media

3. Plug the bootable USB drive into your computer and restart the system. During startup, enter the UEFI or BIOS settings (or open the one-time boot menu) and select the USB drive as your primary boot device

4. Follow the on-screen menu instructions to complete the Kali Linux installation on your computer

<mark>**Warning:** A bare-metal installation will completely wipe your existing operating system and all stored data on the target drive. Back up any important files before proceeding</mark>