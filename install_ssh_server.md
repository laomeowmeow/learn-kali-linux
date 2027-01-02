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