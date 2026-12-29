[Back to README.md](README.md)

# Computer Networking

Computer Networking is simply how devices talk to each other. Whether you’re loading a website, sending a message, or streaming a movie, your phone or laptop isn’t working alone—it’s having a constant back-and-forth conversation with other computers around the world

You can think of it like sending mail. Every device needs a home address so information knows where to go, a translator (like a contacts list) to turn website names into actual addresses, and rules to make sure messages arrive in the right order—without getting lost or read by the wrong person along the way

---

# Topics

* [Mental Models & Framing](#mental-models--framing)

---

## Mental Models & Framing

Before memorizing commands, it helps to know how to think about the problem. A mental model is just a simple picture in your head of how something works—like imagining a network as a map of roads. Framing is how you look at a problem so you know what to focus on first. Together, they keep you from guessing and help you figure out what to do next

### OSI vs. TCP/IP layers

* **OSI Model** = The Company SOP (Standard Operating Procedure): It is the detailed, step-by-step rulebook that breaks every single task into 7 strict checkpoints. Even if you don't follow the book literally in daily work, you use it to train staff and audit where things went wrong when a mistake happens

* **TCP/IP Model** = The Actual Execution Plan: It is the streamlined, 4-step workflow the team actually uses on the floor to get the job done fast. It combines a few of the SOP's steps together so the real-world internet runs smoothly without unnecessary overhead


![OSI & TCPIP](/media/osi_tcpip.png)

### End-to-End Example: Loading [https://example.com](https://example.com)

| **OSI Layer** | **TCP/IP Layer** | **What Happens in This Request** | **Concrete Example** |
| --- | --- | --- | --- |
| 7. Application | Application | Browser builds the HTTP request (and first resolves the domain via DNS) | GET / HTTP/1.1 with Host: example.com |
| 6. Presentation | Application	| Negotiates TLS, verifies the server certificate, and encrypts the HTTP payload | TLS 1.3 record wrapping the encrypted GET |
| 5. Session | Application | Keeps the connection open for reuse (keep-alive) and tracks stream state | Reused TLS/HTTP session ticket |
| 4. Transport | Transport | Opens a TCP connection using ephemeral client port 51824 to server port 443 | TCP SYN → SYN-ACK → ACK, then segments |
| 3. Network | Internet | Wraps the segment in an IP packet from your IP to example.com's IP (via your router/NAT) | src=192.168.1.10, dst=93.184.216.34, TTL=64 |
| Data Link | Network Access | Frames the packet for the immediate next hop (your Wi-Fi AP/router), not the final server | Ethernet/Wi-Fi frame using your MAC → router's MAC |
| Physical | Network Access | Sends the frame as radio waves (Wi-Fi) or light/electrical pulses (fiber/Ethernet) | RF symbols on 5 GHz channel / bits on NIC |
| | |

[Back to README.md](README.md)