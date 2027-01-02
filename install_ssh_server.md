# What is SSH? 

In this guide, I will introduce you to the SSH (Secure Shell) server. Think of it as a background program—usually OpenSSH (sshd) on Linux—that runs on a remote computer and waits for incoming network connections. Once connected, it lets you securely log in, run commands, and transfer files through an encrypted tunnel so your data stays safe

---

# What is a Keypair?

A keypair is a set of two matching digital keys that work together to keep your connections secure and prove who you are without needing a password

You can think of it just like a padlock and a house key:

* Public Key (The Padlock): You can hand this out to anyone or put it on any server you want to access. It is completely safe to share

* Private Key (The House Key): This stays on your computer only. You must keep it secret and never share it with anyone

They work as a pair: whatever gets locked with your public key can only be unlocked by your private key. Even though they match, nobody can look at your public key and figure out how to copy your private key

## Where Do We Use It? 

* Logging into Servers (SSH): Instead of typing a password every time you connect to a remote server, you copy your public key onto that server. When you connect, your computer uses your private key to prove it is really you, letting you log in safely and automatically

* Pushing Code to GitHub or GitLab: When you upload or download code from your terminal, Git platforms check your keypair to verify your account so you do not have to keep typing your username and password

* Sending Secret Messages: If someone wants to send you a private message or file, they can lock (encrypt) it using your public key. Because you are the only one holding the private key, you are the only person who can unlock and read it

* Proving a File is Safe (Digital Signatures): Developers use their private key to "sign" software before releasing it. You can check that signature with their public key to make sure the file really came from them and was not changed by a hacker

* Browsing Safe Websites (HTTPS): Every time you see the little lock icon in your web browser, websites are using keypairs in the background to protect your passwords and credit card details while they travel across the internet

---

## What is a VPN?

Normally, when you use the internet, your data travels across public networks where your Internet Service Provider (ISP), hackers on public Wi-Fi, or websites can see where your traffic is going and where you are located

Think of a VPN like building a private, hidden underground tunnel through a busy city:

* Encryption (The Tunnel Walls): All your data is scrambled before it leaves your device. Even if someone intercepts your traffic on public Wi-Fi, they cannot read what you are sending or receiving

* Virtual Local Network (The Destination): Once connected, your device gets a private IP address on the remote network. To the servers on that network, it looks like your computer is plugged directly into their local router, even if you are miles away

While SSH already encrypts your data, pairing it with a VPN adds an extra layer of network-level protection (known as "defense in depth")

---

## Install the OpenSSH Server

```bash
# 1. Update your package list
sudo apt update

# 2. Install the openssh-server package
sudo apt install openssh-server -y

# Verify the service is running and start automatically on boot
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

## Install a firewall and configure it to allow SSH traffic

```bash
# 1. Update your package list
sudo apt update

# 2. Install the openssh-server package
sudo apt install ufw

# Verify the service is running and start automatically on boot
sudo ufw enable
sudo systemctl status ufw
```

**Configure firewall to allow SSH port and connect remotely using a key pair**

In this section, we will guide you through hardening your SSH environment to improve security

**At the Server configure SSH**
```bash
# If you does not want to remove or edit on the existing config file
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# Open the SSH configuration file
sudo nano /etc/ssh/sshd_config

# Update the configure file
# Disable root login 
PermitRootLogin no

# Disable password authentication
PasswordAuthentication no

# Security Purpose:  Change the default port from 22 to a custom port (e.g., 2222) to cut down on automated bot scans
Port 2222       # Best choice to use Dynamic / Ephemeral Ports (49152–65535)

# Configure firewall
# Add default firewall for incoming and outgoing
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Add IP range and port to fit your network
sudo ufw allow from <IP_Range>/24 to any port 2222 proto tcp

# Refresh the Firewall
sudo ufw reload

# Refresh the SSH
sudo systemctl restart ssh
```

---

**At Local device or host Genrate keypairs**
```bash
# Generate Keypairs at the client/ host (Not the server)
# Verify .ssh directory
ls -la ~/

# Output: Ensure the directory exist
drwx------  4 username groupname  4096 Dec 27 18:49 .ssh

# Hardening the directory permission only the current can open, read, or add files inside
sudo chmod 700 ~/.ssh

# Verify the directory permission
ls -la ~/       # The directoy should show the permission as 'drwx------'

# Navigate to the directory
cd ~/.ssh

# Use ssh-keygen to generate keypair
ssh-keygen -t ed25519 -C "your-comment-or-device-name"

# When you see this option? Give a name to your key
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/laomeow-wsl/.ssh/id_ed25519): 

# Leave blank if you do not have passphrase
# If you want to add passphrase, then generate the pass with this command in another terminal: openssl rand -base64 24
# Copy and paste the key in below and store your passphrase in secure storage
Enter passphrase for "temp_ssh_key" (empty for no passphrase): 

# To cache your unlocked key in memory
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519   # Private key

# Then enter or paste you passphrase 
Enter passphrase for temp_ssh_key: 
Identity added: temp_ssh_key (my-temporay-keys)

# Hardening the Private and Public key permission
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# to verify, use: ls -la or ls -la ~/.ssh
-rw------- 1 username groupname  464 Jan  2 16:44 id_ed25519
-rw-r--r-- 1 username groupname   98 Jan  2 16:44 id_ed25519.pub

# Pass the public key to server with secure method or the administator to paste the key at server
# nano ~/.ssh/known_hosts
```

---

**Test SSH Connection**

At server side
```bash
# sudo sshd -t
```

At Host side
```bash
ssh -i ~/.ssh/private_key -p 2222 username@SSH_Server_IP_or_domain
```