---
module: Networking Fundamentals
tier: "0"
skill_path: Junior Cybersecurity Analyst
status: Complete
---
#### MAC Addresses (Layer 2)

- **What it is:** A `Media Access Control (MAC) address` is a unique, permanent hardware address assigned to a device's Network Interface Card (NIC).
- **OSI Layer:** Operates at the **Data Link Layer (Layer 2)**.
- **Purpose:** Used for communication **within a local network (LAN)**. It identifies the specific physical device on the network segment.
- **Format:**
    - 48 bits long.
    - Represented as six pairs of hexadecimal digits (e.g., `00:1A:2B:3C:4D:5E`).
    - The first 24 bits are the `Organizationally Unique Identifier (OUI)`, which identifies the manufacturer. The last 24 bits are unique to the device.
- **How it's used:**
    - When sending data on a LAN, a data frame is created containing the destination device's MAC address.
    - Network switches use this MAC address to forward the frame to the correct physical port.
    - The **Address Resolution Protocol (ARP)** is used to find a device's MAC address when you only know its IP address. It essentially asks, "Who has this IP address?" and the corresponding device replies with its MAC address.

---

#### IP Addresses (Layer 3)

- **What it is:** An `Internet Protocol (IP) address` is a logical, numerical label assigned to a device on a network.
- **OSI Layer:** Operates at the **Network Layer (Layer 3)**.
- **Purpose:** Used for communication **across different networks** (e.g., the internet). It allows routers to find the correct destination network for a data packet.
- **Key Characteristics:**
    - Unlike a MAC address, an IP address is logical and can change depending on the network the device is connected to.
    - There are two versions:
        - **IPv4:** 32-bit, written as four decimal numbers (e.g., `192.168.1.1`).
        - **IPv6:** 128-bit, written as eight groups of hexadecimal digits (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
- **How it's used:** Routers inspect the destination IP address in a packet to determine the best path to forward it toward its final destination.

---

#### Ports (Layer 4)

- **What it is:** A `port` is a number from 0 to 65535 assigned to a specific application or service running on a device.
- **OSI Layer:** Operates at the **Transport Layer (Layer 4)**, working with protocols like TCP and UDP.
- **Purpose:** To differentiate between multiple network services running on the same device (with the same IP address). It ensures traffic gets to the correct application (e.g., web browser vs. email client).
- **Port Ranges:**
    - **Well-Known Ports (0-1023):** Reserved for standard, universal services.
        - `Port 80`: HTTP (web traffic)
        - `Port 443`: HTTPS (secure web traffic)
        - `Port 21`: FTP (file transfer)
    - **Registered Ports (1024-49151):** Assigned by IANA for specific applications, like database services (e.g., MS SQL Server on port `1433`).
    - **Dynamic/Private Ports (49152-65535):** Used for temporary, outgoing connections from a client application (like your web browser). The port is chosen randomly for the session.

---

#### Example: How They Work Together (Browsing a Website)

Let's trace a request from your computer to `example.com`.

1. **DNS Lookup:** Your computer first finds the **IP address** for `example.com` (e.g., `93.184.216.34`).
2. **Packet Creation (Client Side):**
    - Your browser creates an HTTP request.
    - This request is wrapped in a TCP segment, specifying the destination **port** `80` (for HTTP) or `443` (for HTTPS) and a temporary source **port** from the dynamic range.
    - This is then placed in an IP packet with the destination **IP address** `93.184.216.34`.
3. **Local Transmission:**
    - To send the packet to the internet, your computer needs to send it to the local router (default gateway).
    - It uses ARP to find the router's **MAC address**.
    - The packet is put into a frame with the router's **MAC address** as the destination and sent over the LAN.
4. **Routing:**
    - The router receives the frame, removes the MAC address information, and inspects the destination **IP address**.
    - It forwards the packet to the next router on the path to `93.184.216.34`. This process repeats across the internet.
5. **Server Processing:**
    - The destination server receives the packet. Its operating system looks at the destination **port** (`443`) and sends the data to the web server application listening on that port.
6. **Response:** The server sends a response back, following the same path in reverse, addressed to your computer's **IP address** and the temporary source **port** your browser used.