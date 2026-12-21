## 1. Peer-to-Peer (P2P) Architecture

**What it is**: A decentralised network where each device (node) acts as both a client and a server.

**How it works**: Nodes communicate directly with one another to share resources like files or bandwidth, without needing a central server. A central server might be used for coordination (partially centralised), but it doesn't host the shared data.

**Example**: BitTorrent. A user with a complete file (seeder) allows multiple other users to download pieces of the file directly from them and from each other simultaneously.

**Advantages**:
- **Scalability**: The network's capacity grows as more peers join.
- **Resilience**: No single point of failure; the network continues if one node goes offline.
- **Cost Distribution**: Bandwidth and storage costs are shared among all peers.

**Disadvantages**:
- **Management Complexity**: Difficult to enforce security policies or updates centrally.
- **Reliability Issues**: Resources can become unavailable if too many peers leave the network.
- **Security**: Each node is a potential point of attack.
![](Attachments/Pasted%20image%2020261221232604.png)

## 2. Client-Server Architecture

**What it is**: A centralised model where clients (user devices) request resources or services from a server.

**How it works**: A client (e.g., your web browser) sends a request to a server (e.g., a web server). The server processes the request and sends the requested data (e.g., a webpage) back to the client.
**Tiered Models**:
- **Two-Tier**: A client handles the user interface, and a server manages the database.
- **Three-Tier**: An application server is added between the client and database server to handle business logic. This is very common for web applications.
- **N-Tier**: Extends the three-tier model with additional server layers for more complex applications.

**Advantages**:
- **Centralised Control**: Easy to manage, update, and apply security policies.
- **Performance**: Servers can be optimised for specific tasks.

**Disadvantages**:
- **Single Point of Failure**: If the server goes down, the service is unavailable for all clients.
- **High Cost**: Servers are expensive to purchase, operate, and maintain.
- **Network Congestion**: Too many client requests can overload the server and network.
![](Attachments/Pasted%20image%2020261221232616.png)

## 3. Hybrid Architecture

**What it is**: A model that blends Client-Server and P2P architectures.

**How it works**: It uses a central server for tasks like authentication and coordination, but the main data transfer happens directly between peers.

**Example**: Video conferencing apps. A central server logs you in and connects you to the meeting, but the video and audio stream is exchanged directly between your device and other participants' devices (P2P) to reduce lag.

**Advantages**:
- Efficiency: Reduces server workload by offloading data transfer to peers.
- Control: Maintains centralised control for authentication and management.

**Disadvantages**:
- Complexity: Difficult to design and implement.
- Potential Single Point of Failure: The coordinating server can still be a point of failure, preventing peers from finding each other.
![](Attachments/Pasted%20image%2020261221232633.png)

## 4. Cloud Architecture

**What it is**: An architecture where computing resources (servers, storage, apps) are hosted by a third-party provider (e.g., AWS, Azure) and accessed on-demand over the internet. It's a highly virtualised client-server model.

Key Characteristics:
- On-demand self-service: Provision resources automatically.
- Broad network access: Access from any internet-connected device.
- Resource pooling: Provider shares resources among many customers.
- Rapid elasticity: Scale resources up or down quickly.
- Measured service: Pay only for what you use.

**Example**: Google Drive or Dropbox. You use the software without managing any of the underlying server or storage hardware.
    
**Advantages**:
- Scalability: Easily adjust resources as needed.
- Reduced Cost: No need to buy or maintain physical hardware.
- Flexibility: Access services from anywhere.

**Disadvantages**:
- Vendor Lock-in: Difficult to switch between cloud providers.
- Security/Compliance: Relying on a third party for data security can be a concern.
- Connectivity Dependent: Requires a stable internet connection.
![](Attachments/Pasted%20image%2020261221232647.png)

## 5. Software-Defined Networking (SDN)

**What it is**: An architecture that separates the network's control plane (which decides where traffic goes) from the data plane (which forwards the traffic.

**How it works**: A centralised software controller makes all routing decisions and pushes instructions down to the network hardware (switches, routers), which simply execute the forwarding commands. This makes the network programmable and flexible.

**Example**: Used in large datacenters to dynamically manage traffic flows and allocate bandwidth in real-time.

**Advantages**:
- Centralised Control: Simplifies overall network management.
- Programmability: Network policies can be changed and automated through software.
- Efficiency: Optimises traffic flow and resource use.

**Disadvantages**:
- Controller Vulnerability: The central controller is a critical single point of failure.
- Complexity: Requires specialised skills and tools to implement and manage.
![](Attachments/Pasted%20image%2020261221232720.png)