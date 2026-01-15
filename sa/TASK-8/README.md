OVERVIEW
The packet capture was performed using Wireshark to monitor network traffic between a client machine and external servers. The capture contains multiple protocol layers, including ARP, DNS, TCP, and HTTP, which together represent a typical web communication workflow. Each packet reveals how data moves across the network and how protocols interact with one another.

1. Address Resolution Protocol (ARP) Packets

ARP packets appear at the beginning of the capture. These packets are used to map an IP address to a physical MAC address within the local network.

What was observed:

ARP request packets asking “Who has this IP address?”

ARP reply packets providing the corresponding MAC address

Why this matters:
Before any communication can occur, the device must know the MAC address of the destination. ARP enables local network communication and is often the first step before IP-based traffic begins.

2. Domain Name System (DNS) Packets

DNS packets are visible when the client attempts to resolve a domain name into an IP address.

What was observed:

DNS query packets sent to a DNS server

DNS response packets containing resolved IP addresses

Why this matters:
DNS translates human-readable domain names into IP addresses that computers can understand. Without DNS, users would need to remember numeric IP addresses instead of domain names.

3. Transmission Control Protocol (TCP) Packets

TCP packets form the backbone of the communication. A standard TCP three-way handshake can be observed.

Steps captured:

SYN – Client requests a connection

SYN-ACK – Server acknowledges and responds

ACK – Client confirms the connection

Why this matters:
TCP ensures reliable and ordered data transmission. The handshake confirms that both the client and server are ready to exchange data.

4. Hypertext Transfer Protocol (HTTP) Packets

HTTP packets appear once the TCP connection is established.

What was observed:

HTTP GET requests from the client

HTTP responses from the server (status codes like 200 OK)

Plain-text headers and content

Why this matters:
HTTP traffic is unencrypted, meaning sensitive data such as URLs, parameters, and sometimes credentials can be seen in clear text. This highlights the security risk of using HTTP instead of HTTPS.

5. Packet Details and Fields

Each packet contains multiple layers:

Frame Layer – Capture metadata

Ethernet Layer – Source and destination MAC addresses

IP Layer – Source and destination IP addresses

Transport Layer (TCP/UDP) – Port numbers and flags

Application Layer (HTTP/DNS) – Actual data being transmitted

Analyzing these layers helps understand how data travels from one system to another.

6. Security Observations

Unencrypted HTTP traffic exposes data to interception

DNS requests reveal browsing activity

TCP session details can be analyzed to identify abnormal behavior

ARP traffic can be abused in ARP spoofing attacks if not protected

Conclusion

The captured packets demonstrate the normal sequence of network communication, starting from address resolution (ARP), domain resolution (DNS), connection establishment (TCP), and data transfer (HTTP). Packet analysis using Wireshark provides valuable insight into how networks operate and highlights potential security risks when insecure protocols are used.