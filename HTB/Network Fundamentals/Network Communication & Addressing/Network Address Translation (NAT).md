---
module: Networking Fundamentals
tier: "0"
skill_path: Junior Cybersecurity Analyst
status: Complete
---

## Core Concept

Network Address Translation (NAT) is a method used by routers and firewalls to remap IP addresses. Its primary function is to allow multiple devices on a private network to share a single public IP address for accessing the internet. This process is essential for conserving the limited supply of IPv4 addresses and enhancing network security.

## Private vs. Public IP Addresses

### Public IP Addresses

**Definition**: Globally unique addresses assigned by an Internet Service Provider (ISP).

**Function**: They are routable on the public internet, allowing devices to be directly reachable from anywhere in the world.

**Example**: Google's DNS server at `8.8.8.8`.

### Private IP Addresses

**Definition**: Addresses reserved for use within a local, private network (e.g., home, school, office).

**Function**: They are not routable on the public internet. Internet routers are configured to drop packets destined for these addresses. This isolates the local network.

**RFC 1918 Ranges**:
- `10.0.0.0` to `10.255.255.255` (`10.0.0.0/8`)
- `172.16.0.0` to `172.31.255.255` (`172.16.0.0/12`)
- `192.168.0.0` to `192.168.255.255` (`192.168.0.0/16`)

## How NAT Works

NAT operates on a router or gateway that sits between a private network and the public internet.

- **Outbound Traffic**: When a device on the private network (e.g., a laptop at 192.168.1.10) sends a packet to an internet destination (e.g., a web server), the packet first goes to the NAT router.
- **Translation**: The NAT router modifies the packet's source IP address, replacing the private IP (192.168.1.10) with its own public IP address (e.g., 203.0.113.50). It also typically changes the source port number.
- **State Tracking**: The router records this translation (private IP + port <-> public IP + new port) in a NAT table. This table allows it to keep track of active sessions for multiple internal devices.
- **Inbound Traffic**: When the web server sends a response, it addresses it to the router's public IP (203.0.113.50) and the new port.
- **Reverse Translation**: The router receives the response, consults its NAT table to find the corresponding internal device (192.168.1.10), and translates the destination IP address back to the private IP. It then forwards the packet to the correct device on the local network.
![](Attachments/Pasted%20image%2020261221212659.png)

## Types of NAT

### Static NAT

- **Mapping**: One-to-one.
- **Description**: A single private IP address is permanently mapped to a single public IP address. This is often used to make an internal server (like a web server) accessible from the internet.

### Dynamic NAT

- **Mapping**: Many-to-many (from a pool).
- **Description**: A private IP address is mapped to an available public IP address from a pool of public IPs. The mapping is temporary and only lasts for the duration of the session.

### Port Address Translation (PAT) / NAT Overload

- **Mapping**: Many-to-one.
- **Description**: This is the most common form of NAT. Multiple devices with private IPs are mapped to a single public IP address. The router uses unique source port numbers to differentiate between the connections from various internal devices.

## Benefits and Trade-Offs
### Benefits

- **Conserves IPv4 Addresses**: Allows hundreds or thousands of devices to use just one or a few public IPs.
- **Security**: Acts as a natural firewall by hiding the internal network structure. External hosts cannot initiate connections to internal devices unless explicitly configured (e.g., via port forwarding).
- **Flexibility**: Internal IP addressing can be managed and changed without affecting the public-facing configuration.

### Trade-Offs

- **Breaks End-to-End Connectivity**: NAT violates the principle that every host on the network should be able to communicate directly. This can cause problems for some applications, especially peer-to-peer (P2P) and VoIP services.
- **Complexity**: Can make troubleshooting connectivity issues more difficult. Hosting services requires additional configuration like port forwarding, which maps a port on the router's public IP to a specific internal IP and port.
