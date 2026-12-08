
# Week 5: Cookies, DNS Root Servers, and IP Network Design

## Task 1: View Your Cookies

### Website Selected: YouTube

For this activity, I selected YouTube because it is a website that I regularly visit. I opened Google Chrome Developer Tools, selected the Application tab, and located Cookies under the Storage section.

I observed several cookies associated with both YouTube and Google.

### Types of Cookies Found

| Cookie Name | Likely Purpose |
|---|---|
| __Secure-1PAPISID | User identification and personalization |
| __Secure-1PSID | Account authentication and login sessions |
| __Secure-1PSIDCC | Account and session security |
| __Secure-1PSIDTS | Session verification |
| __Secure-3PAPISID | Personalization and advertising |
| __Secure-3PSID | User identification and personalization |
| __Secure-3PSIDCC | Account protection and security |
| __Secure-3PSIDTS | Session verification and security |

### Information Stored in Cookies

Based on my observations, the cookies appear to store information related to:

- User identification
- Account authentication
- Login sessions
- Personalized content
- Advertising preferences
- Account security

I also noticed that several cookies had expiration dates in 2027 and 2028, meaning that some cookies can remain stored in the browser for an extended period of time.

All of the displayed cookies had the Secure property enabled, and several had the HttpOnly property enabled. These properties help protect cookie information from unauthorized access.

### Reflection

This activity helped me understand how websites use cookies to recognize users, maintain login sessions, and personalize their browsing experience. I also learned that cookies can raise privacy concerns because they may be used to recognize users across different websites.

For privacy and security reasons, I have not included the actual cookie values in my journal.

---

## Task 2: Root Servers

### Role of the DNS Root Server

The Domain Name System (DNS) translates domain names into IP addresses so that computers can locate websites on the Internet.

DNS root servers are located at the highest level of the DNS hierarchy. Their main responsibility is to direct DNS resolvers to the appropriate Top-Level Domain (TLD) servers.

When a user enters www.lmu.edu into a web browser, the root server helps the DNS resolver locate the servers responsible for the .edu domain. The root server does not directly provide the final IP address of the website. Instead, it directs the resolver to the next level of the DNS hierarchy.

### DNS Lookup Process

Assuming the requested information is not already cached:

1. The user enters www.lmu.edu into a web browser.
2. The user's computer sends a request to the DNS resolver.
3. The DNS resolver checks its cache for the requested information.
4. If the information is not available, the resolver contacts a DNS root server.
5. The root server directs the resolver to the .edu TLD server.
6. The .edu TLD server directs the resolver to the authoritative DNS server for lmu.edu.
7. The authoritative DNS server provides the requested DNS record.
8. The resolver identifies an alias associated with terminalfour.net.
9. Additional DNS lookups are performed as needed to obtain the IP addresses.
10. The DNS resolver returns the IP addresses to the user's computer.
11. The browser can use one of the returned IP addresses to connect to the website.

### DNS Lookup Command

I used Windows PowerShell to identify the IP addresses associated with www.lmu.edu.

```powershell
nslookup www.lmu.edu
```

### DNS Lookup Results

| Information | Result |
|---|---|
| Domain Name | www.lmu.edu |
| DNS Resolver | 172.16.0.4 |
| Server Name | Unknown |
| Canonical Hostname | lmuedu-lb02-production.terminalfour.net |
| Answer Type | Non-authoritative |
| IPv4 Address 1 | 100.21.254.247 |
| IPv4 Address 2 | 52.39.240.154 |
| IPv4 Address 3 | 52.13.20.236 |
| IPv4 Address 4 | 32.184.251.157 |

### DNS Resolution Diagram

![DNS Resolution Diagram](images/Tut5task4.webp)

The diagram above illustrates the DNS resolution process when a user enters www.lmu.edu into a web browser.

The white arrows represent DNS requests, while the green arrows represent responses. The DNS resolver communicates with the root server, .edu TLD server, and authoritative DNS server to locate the requested website.

An additional DNS lookup is included because www.lmu.edu points to a hostname associated with terminalfour.net.

The diagram represents the expected lookup process when the requested information is not already cached.

### Observations

After running the nslookup command, I noticed that www.lmu.edu returned four different IPv4 addresses instead of just one. Having multiple IP addresses can help distribute network traffic and improve website availability.

I also noticed that the results displayed a non-authoritative answer. This means that the response came from my DNS resolver rather than directly from the authoritative DNS server.

### Reflection

This activity helped me understand how different DNS servers work together to translate domain names into IP addresses. I also learned that a single website can be associated with multiple IP addresses.

### Source

[DNS Root Servers](https://root-servers.org/)

---

## Task 3: IP Network Design

### Network Overview

For this activity, I designed a small test network that is physically separated from the employer's existing network.

The network consists of two switched Ethernet LANs connected through a 1 Gb/s Ethernet point-to-point WAN link.

The purpose of this network is to allow the employer to test the performance and security of Internet applications and protocols without interfering with the company's existing network.

### Equipment Used

- 2 eight-port Gigabit Ethernet switches
- 2 two-port routers
- 5 personal computers
- Ethernet LAN cables
- 1 Gigabit Ethernet point-to-point WAN connection

### A. IPv4 Network Addresses

I selected three private IPv4 networks. Each network uses a /24 subnet mask, which is equivalent to 255.255.255.0.

| Network | Network Address | Subnet Mask | Broadcast Address |
|---|---|---|---|
| LAN 1 | 192.168.1.0/24 | 255.255.255.0 | 192.168.1.255 |
| LAN 2 | 192.168.2.0/24 | 255.255.255.0 | 192.168.2.255 |
| WAN | 192.168.3.0/24 | 255.255.255.0 | 192.168.3.255 |

I selected private IP addresses because the network is intended for internal testing and is physically separated from the employer's existing network.

### Device and Interface IP Address Assignments

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC 1 | Ethernet | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC 2 | Ethernet | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC 3 | Ethernet | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |
| Switch 1 | Management | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| Router 1 | G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router 1 | G0/1 | 192.168.3.1 | 255.255.255.0 | N/A |
| Router 2 | G0/1 | 192.168.3.2 | 255.255.255.0 | N/A |
| Router 2 | G0/0 | 192.168.2.1 | 255.255.255.0 | N/A |
| Switch 2 | Management | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC 4 | Ethernet | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC 5 | Ethernet | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

The switches are assumed to be managed switches. Their management IP addresses are used for configuration and monitoring. Individual Layer 2 switch ports do not require IP addresses.

### B. Network Diagram

```mermaid
flowchart TD

    subgraph LAN1["LAN 1 - 192.168.1.0/24"]
        PC1["PC 1 - 192.168.1.10"]
        PC2["PC 2 - 192.168.1.11"]
        PC3["PC 3 - 192.168.1.12"]
        S1["Switch 1 - 192.168.1.2"]

        PC1 --- S1
        PC2 --- S1
        PC3 --- S1
    end

    R1["Router 1<br/>G0/0: 192.168.1.1<br/>G0/1: 192.168.3.1"]

    R2["Router 2<br/>G0/1: 192.168.3.2<br/>G0/0: 192.168.2.1"]

    subgraph LAN2["LAN 2 - 192.168.2.0/24"]
        S2["Switch 2 - 192.168.2.2"]
        PC4["PC 4 - 192.168.2.10"]
        PC5["PC 5 - 192.168.2.11"]

        S2 --- PC4
        S2 --- PC5
    end

    S1 --- R1
    R1 ---|"1 Gb/s Ethernet WAN<br/>192.168.3.0/24"| R2
    R2 --- S2
```

LAN 1 contains three computers connected to Switch 1. Switch 1 connects to Router 1.

LAN 2 contains two computers connected to Switch 2. Switch 2 connects to Router 2.

The two routers are connected through a 1 Gb/s Ethernet WAN link, allowing devices on both LANs to communicate with each other.

### C. Routing Tables

The following simplified routing tables show how each device determines where to send network traffic.

#### PC 1 Routing Table

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.1.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 192.168.1.1 | Ethernet |

#### PC 2 Routing Table

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.1.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 192.168.1.1 | Ethernet |

#### PC 3 Routing Table

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.1.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 192.168.1.1 | Ethernet |

#### PC 4 Routing Table

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.2.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 192.168.2.1 | Ethernet |

#### PC 5 Routing Table

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.2.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 192.168.2.1 | Ethernet |

#### Router 1 Routing Table

| Destination Network | Next Hop | Interface | Route Type |
|---|---|---|---|
| 192.168.1.0/24 | Directly connected | G0/0 | Connected |
| 192.168.3.0/24 | Directly connected | G0/1 | Connected |
| 192.168.2.0/24 | 192.168.3.2 | G0/1 | Static |

#### Router 2 Routing Table

| Destination Network | Next Hop | Interface | Route Type |
|---|---|---|---|
| 192.168.2.0/24 | Directly connected | G0/0 | Connected |
| 192.168.3.0/24 | Directly connected | G0/1 | Connected |
| 192.168.1.0/24 | 192.168.3.1 | G0/1 | Static |

#### Switch 1 Management Routes

| Destination Network | Next Hop |
|---|---|
| 192.168.1.0/24 | Directly connected |
| 0.0.0.0/0 | 192.168.1.1 |

#### Switch 2 Management Routes

| Destination Network | Next Hop |
|---|---|
| 192.168.2.0/24 | Directly connected |
| 0.0.0.0/0 | 192.168.2.1 |

The switches operate at Layer 2 and use MAC address tables to forward Ethernet frames. The management routes listed above only apply to traffic generated by the switches themselves.

### Example of Network Communication

If PC 1 wants to communicate with PC 5:

1. PC 1 determines that PC 5 is located on a different IP network.
2. PC 1 sends the packet through Switch 1 to its default gateway, Router 1.
3. Router 1 checks its routing table.
4. Router 1 forwards the packet to Router 2 through the WAN connection.
5. Router 2 determines that PC 5 is located on its directly connected LAN.
6. Router 2 forwards the packet through Switch 2.
7. PC 5 receives the packet.

### Reflection

This activity helped me understand how IP addresses, subnet masks, default gateways, switches, and routers work together.

I learned that switches allow devices within the same LAN to communicate, while routers allow communication between different IP networks.

I also learned how routing tables determine the path that network traffic takes to reach its destination.

---

## Weekly Reflection

This week helped me develop a better understanding of how information is stored, located, and transferred across networks.

Through examining YouTube cookies, I learned how websites recognize users and maintain login sessions. The DNS activity helped me understand how domain names are translated into IP addresses.

Finally, designing a test network allowed me to apply what I learned about IPv4 addressing, subnet masks, default gateways, and routing tables.

These activities helped me connect the networking concepts discussed in class to real-world applications.

