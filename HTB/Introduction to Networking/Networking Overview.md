- **Network Segmentation:** The core security principle of dividing a large, "flat" network into smaller, isolated subnets. This creates layers of defense, slows down attackers, and makes it easier to detect suspicious activity (e.g., a printer trying to access a web server).
- **Communication Flow:** When you access a website, your request goes from your computer to your **router**, then to your **Internet Service Provider (ISP)**. The ISP uses the **Domain Name Service (DNS)** to find the server's **IP address** from its name (**FQDN**), allowing your data to be sent to the correct destination.
- **FQDN vs. URL:** A **Fully Qualified Domain Name (FQDN)** is the server's address (like `www.hackthebox.eu`), while a **Uniform Resource Locator (URL)** is more specific, pointing to a particular resource on that server (like `.../example?floor=2`).

## **Practical Application:**  
A secure network design isolates different types of devices. For instance:

- **Web Servers** go in a **DMZ** (Demilitarized Zone) as they are internet-facing.
- **Workstations**, **IP Phones**, and **Printers** should each be on their own separate networks to prevent attacks like eavesdropping, credential theft, and unauthorized pivoting.

## **Watch Out For:**

- **Incorrect Subnet Assumptions:** Never assume a standard subnet mask like `/24` (255.255.255.0). As the "Pentesters Oversight" story shows, a misconfigured subnet mask can cause you to miss high-value targets that are on a different logical network segment.
- **Dangers of Flat Networks:** On a flat network, a single compromised device (like a printer) can give an attacker easy access to critical systems like domain controllers. Proper segmentation is crucial to prevent this.