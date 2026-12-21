---
module: Networking Fundamentals
tier: "0"
skill_path: Junior Cybersecurity Analyst
status: Complete
---

## DNS: The Internet's Phonebook

The Domain Name System (DNS) is a fundamental internet service that translates human-friendly domain names (like www.hackthebox.com) into machine-readable IP addresses (like 104.22.58.122). Without DNS, you would need to memorize a long string of numbers for every website you want to visit.

| Address Type  | Desciprion                                                                 | Example          |
| ------------- | -------------------------------------------------------------------------- | ---------------- |
| `Domain Name` | A readable name that is easy for humans to remember                        | `www.google.com` |
| `IP Address`  | A numerical address used by computers to identify each other on a network. | `91.184.216.34`  |

## The DNS Hierarchy

DNS is organized in a hierarchical, tree-like structure. This allows for a distributed and scalable system for managing domain names globally.

![](Attachments/Pasted%20image%2020261221213043.png)
- **Root Servers**: At the very top of the hierarchy. They don't know the IP address for every domain, but they know where to find the servers that do.
- **Top-Level Domains (TLDs)**: These are the extensions at the end of a domain, such as .com, .org, .net, or country-specific codes like .uk and .de.
- **Second-Level Domains**: This is the unique part of the domain name, like hackthebox in hackthebox.com.
- **Subdomains (or Hostnames)**: These are prefixes added to a domain, such as www in www.hackthebox.com or academy in academy.hackthebox.com.

## How DNS Works: The Resolution Process

When you type a domain name into your browser, a process called DNS resolution (or domain translation) occurs to find the corresponding IP address.

![](Attachments/Pasted%20image%2020261221213106.png)

Here is a step-by-step breakdown:

- User Request: You type www.example.com into your browser.
- Local Cache Check: Your computer first checks its own local DNS cache to see if it has recently looked up this domain. If the IP address is found here, the process stops, and your computer connects directly.
- Recursive DNS Server Query: If the IP is not in the local cache, your computer sends a query to a Recursive DNS Server. This is usually operated by your Internet Service Provider (ISP) or a third-party service like Google (8.8.8.8) or Cloudflare (1.1.1.1).
- Root Server Query: The recursive server, if it doesn't have the IP cached, asks a Root Server, "Where can I find information for .com domains?" The root server responds with the address of the TLD name server for .com.
- TLD Name Server Query: The recursive server then asks the .com TLD Name Server, "Where can I find the server responsible for example.com?" The TLD server responds with the address of the authoritative name server for that domain.
- Authoritative Name Server Query: Finally, the recursive server asks the Authoritative Name Server for example.com, "What is the IP address for the subdomain www?" This server holds the actual DNS record and responds with the correct IP address (e.g., 93.184.216.34).
- Response to User: The recursive server saves this IP address in its cache for future requests and sends it back to your computer. Your computer can now establish a direct connection to the web server at that IP address.

This entire sequence happens automatically in milliseconds, making web browsing seamless.
