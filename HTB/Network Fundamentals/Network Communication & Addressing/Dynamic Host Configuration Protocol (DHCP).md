---
module: Networking Fundamentals
tier: "0"
skill_path: Junior Cybersecurity Analyst
status: Complete
---
#### What is it?

DHCP simplifies the assigning of IP addresses, instead of manually assigning devices an IP address they instead ask DHCP for an IP when joining a network.

#### How it works?

Uses a process known as `DORA` (`Discover`, `Offer`, `Request`, `Accept`) to hand out the IP addresses. DHCP requires a server to hand these out.

| **Role**      | **Description**                                                                                                                                                      |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DHCP Server` | A network device (like a router or dedicated server) that manages IP address allocation. It maintains a pool of available IP addresses and configuration parameters. |
| `DHCP Client` | Any device that connects to the network and requests network configuration parameters from the DHCP server.                                                          |

| **Step**         | **Description**                                                                                                                                                                         |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `1. Discover`    | When a device connects to the network, it broadcasts a **DHCP Discover** message to find available DHCP servers.                                                                        |
| `2. Offer`       | DHCP servers on the network receive the discover message and respond with a **DHCP Offer** message, proposing an IP address lease to the client.                                        |
| `3. Request`     | The client receives the offer and replies with a **DHCP Request** message, indicating that it accepts the offered IP address.                                                           |
| `4. Acknowledge` | The DHCP server sends a **DHCP Acknowledge** message, confirming that the client has been assigned the IP address. The client can now use the IP address to communicate on the network. |