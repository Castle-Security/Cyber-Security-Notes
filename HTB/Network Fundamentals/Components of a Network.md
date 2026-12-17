---
module: Networking Fundamentals
tier: "0"
skill_path: Junior Cybersecurity Analyst
status: Complete
---
# Components of a Network

#### End Devices (Hosts)

These are the devices at the "edge" of the network that you interact with.

- **Definition:** Any device that sends or receives data on the network.
- **Primary Role:** To act as the interface for users to access network resources (e.g., browsing the web, sending an email). They are the source and destination of network communication.
- **Examples:**
    - Personal Computers (Desktops, Laptops)
    - Smartphones & Tablets
    - Smart TVs & IoT Devices (e.g., smart thermostat)

---

#### Intermediary Devices

These devices work "in between" the end devices to direct and manage data traffic.

- **Primary Role:** To connect end devices, connect different networks, and ensure data flows efficiently and securely.

##### Key Intermediary Devices:

- **Router:**
    
    - **Function:** Forwards data packets **between different networks**. This is its most important job.
    - **OSI Layer:** Operates at Layer 3 (Network Layer).
    - **How it Works:** Reads the destination **IP address** in a packet and uses a routing table to determine the best path to send it.
    - **Use Case:** A home router connects your local network (LAN) to the internet (WAN) provided by your ISP.
- **Switch:**
    
    - **Function:** Connects multiple devices **within the same local network (LAN)**.
    - **OSI Layer:** Operates at Layer 2 (Data Link Layer).
    - **How it Works:** Reads the destination **MAC address** of a frame and forwards it only to the specific port connected to that device. This is intelligent and efficient.
    - **Use Case:** An office switch connects all the computers, printers, and servers in one department, allowing them to communicate directly.
- **Hub:**
    
    - **Function:** An older, less intelligent device for connecting devices in a LAN.
    - **OSI Layer:** Operates at Layer 1 (Physical Layer).
    - **How it Works:** When it receives data, it broadcasts it to **all connected ports**, regardless of the intended recipient. This is inefficient and creates network congestion ("collisions").
    - **Modern Status:** Largely replaced by switches.
- **Network Interface Card (NIC):**
    
    - **Function:** A hardware component inside an end device that provides the physical connection to the network.
    - **Key Feature:** Each NIC has a unique, permanent **MAC (Media Access Control) address** burned into it, which is used for Layer 2 identification.
    - **Types:** Wired (Ethernet port) and Wireless (Wi-Fi adapter).

---

#### Network Media and Software Components

The physical pathways and the rules that make communication possible.

- **Cabling and Connectors:** The physical infrastructure.
    
    - **Media:** Ethernet cables, fiber-optic cables, wireless radio waves (Wi-Fi).
    - **Connectors:** `RJ-45` plugs for Ethernet cables.
- **Network Protocols:**
    
    - **Definition:** The set of rules that govern how data is formatted, addressed, transmitted, and received. They ensure all devices speak the same language.
    - **Examples:**
        - `TCP/IP`: The fundamental protocol suite for the internet.
        - `HTTP/HTTPS`: For viewing websites.
        - `FTP`: For transferring files.
        - `SMTP`: For sending emails.
- **Software Firewalls:**
    
    - **Definition:** A security application installed on an **individual end device (host-based)**.
    - **Function:** Monitors and controls incoming/outgoing traffic for that specific device, acting as a last line of defense.
    - **Example:** Windows Defender Firewall or Linux `iptables`.

---

#### Servers

Powerful computers that provide shared resources and services to other devices (clients).

- **Definition:** A centralized computer that manages access to resources and provides services over a network.
- **Operating Model:** Follows the **Client-Server Model**, where the server listens for requests from clients and provides responses.
- **Roles:**
    - **Web Server:** Hosts websites.
    - **File Server:** Stores and shares files.
    - **Mail Server:** Manages email.
    - **Authentication Server:** Manages user logins and permissions.

### **Crucial Distinction: Hub vs. Switch vs. Router**

|Device|OSI Layer|Function|Forwards Data Based On|
|---|---|---|---|
|**Hub**|Layer 1|Connects devices in a LAN (broadcasts)|N/A (sends to all ports)|
|**Switch**|Layer 2|Connects devices in a LAN (intelligently)|MAC Address|
|**Router**|Layer 3|Connects **different** networks|IP Address|