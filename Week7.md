
# Week 7: Cloud Computing and Packet Analysis

## Part 1: Azure Cloud Computing

### Task 1: Introduction to Cloud Computing

Cloud computing allows people to access things like storage, servers, and applications through the internet instead of having to purchase and maintain their own equipment.

Some important cloud computing concepts are:

- Scalability: Being able to increase or decrease resources depending on how much is needed.
- Availability: Making sure resources are available when people need them.
- Virtual Machines: Computers that run virtually instead of being physical computers.
- Cloud Storage: Storing information online instead of directly on a computer.
- Pay-as-you-go: Only paying for the resources that are being used.

There are also three main types of cloud services:

- IaaS: Provides resources such as virtual machines, networks, and storage.
- PaaS: Allows developers to build and manage applications.
- SaaS: Allows people to use software through the internet.

Cloud computing is useful because it can help businesses save money and make their information easier to access.

### Task 3: Exploring Azure Resources

#### Azure Virtual Machines

Something I found interesting about Azure is that you can create a virtual computer without having to purchase an actual computer. You can also choose its operating system and how much storage it has.

#### Azure Virtual Networks

Azure Virtual Networks allow different resources to communicate with each other. They also allow businesses to control who has access to their network.

#### Azure Storage Security

Azure has different security features that help protect stored information. Businesses can control who has access to their files and use encryption to protect sensitive information.

#### Microsoft Applied Skills

Microsoft Applied Skills allows people to earn credentials by completing activities that test their skills. I think this could be helpful for students who want more hands-on experience.

#### Microsoft Learn Student Hub

The Student Hub provides resources for students who want to learn more about technology and prepare for certifications.

#### Azure Fundamentals (AZ-900)

AZ-900 is a certification for people who are just beginning to learn about cloud computing. It covers basic cloud concepts, Azure services, and security.

I think this certification could be helpful for someone who wants to learn more about cloud computing but does not have much experience with it yet.

---

## Part 2: Wireshark Packet Analysis

### Task 1: Analyze Ping Packet Capture

#### A. Inspecting the Packets

The packet capture contains several different protocols, including ARP, ICMP, TCP, and UDP.

For this activity, I mainly focused on ARP and ICMP. ARP helps devices find each other's MAC addresses, while ICMP can be used to check if another device is reachable.

#### B. Network Diagram

The three main devices involved in the ARP and ping activity are:

| Device | IP Address | MAC Address |
|---|---|---|
| Device 1 | 192.168.1.1 | 08:00:27:5e:01:7c |
| Device 2 | 192.168.1.104 | 08:00:27:b8:b7:58 |
| Device 3 | 192.168.1.105 | 08:00:27:2d:f8:5a |

These devices are communicating on the same local network.

![Network Diagram](Week7-Network.png)

[Original Draw.io File](Week7-Network.png)

#### C. Purpose of ARP Packets

ARP stands for Address Resolution Protocol. It is used to find the MAC address that belongs to a specific IP address.

In packet 11, the device with the IP address 192.168.1.1 is trying to find the MAC address of 192.168.1.105.

The request is sent to ff:ff:ff:ff:ff:ff, which is the broadcast address. This means that the request is sent to all devices on the local network.

In packet 22, the device with the IP address 192.168.1.105 is trying to find the MAC address of 192.168.1.1.

In packet 25, 192.168.1.1 is trying to find the MAC address of 192.168.1.104.

Packet 33 shows 192.168.1.104 requesting the MAC address of 192.168.1.1. Packet 35 shows 192.168.1.1 responding with its MAC address.

These packets help devices find the information they need to communicate with each other.

#### D. First ARP Packet Diagram

The first ARP packet is packet 11.

| Packet Information | Details |
|---|---|
| Total Size | 42 bytes |
| Ethernet Header | 14 bytes |
| ARP Message | 28 bytes |
| Source MAC | 08:00:27:5e:01:7c |
| Destination MAC | ff:ff:ff:ff:ff:ff |
| Sender IP | 192.168.1.1 |
| Target IP | 192.168.1.105 |

There is no footer or padding shown in this captured packet.

![ARP Packet Diagram](ARPPacketDiagram.drawio)

[Original Draw.io File](ARPPacketDiagram.drawio)

#### E. First Two ICMP Packets

The first ICMP packet is packet 34. It is an Echo Request sent from 192.168.1.1 to 192.168.1.104.

The purpose of this request is to see if the other device is reachable.

The second ICMP packet is packet 37. It is an Echo Reply sent from 192.168.1.104 back to 192.168.1.1.

Since the device responded, this shows that the ping was successful and that the two devices were able to communicate.

#### F. First ICMP Packet Diagram

The first ICMP packet is packet 34.

| Packet Information | Details |
|---|---|
| Total Size | 62 bytes |
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| ICMP Header | 8 bytes |
| ICMP Data | 20 bytes |
| Source IP | 192.168.1.1 |
| Destination IP | 192.168.1.104 |
| ICMP Type | 8 |
| ICMP Code | 0 |

The Ethernet frame contains the IP packet, which contains the ICMP message and its data.

![ICMP Packet Diagram](ICMPPacketDiagram.drawio)

[Original Draw.io File](ICMPPacketDiagram.drawio)

---

### Task 2: Analyzing HTTP Packet Capture

#### First SYN Packet

**1. What packet number is it?**

Packet 1.

**2. What is the source IP and destination IP?**

- Source IP: 192.168.1.2
- Destination IP: 174.143.213.184

**3. What source and destination ports are used?**

- Source Port: 54841
- Destination Port: 80

**4. What is the sequence number (raw)?**

4129057982

#### SYN-ACK Response

**5. What packet number is it?**

Packet 2.

**6. What flags are set?**

The SYN and ACK flags are set.

**7. What is the server's sequence number (raw) and acknowledgment number (raw)?**

- Sequence Number: 4200111240
- Acknowledgment Number: 4129057983

**8. Why is the acknowledgment number what it is?**

The acknowledgment number is one more than the original sequence number because the SYN uses one sequence number. This shows that the server received the client's request.

4129057982 + 1 = 4129057983

#### Final ACK Response

**9. What packet number is it?**

Packet 3.

**10. What flags are set?**

The ACK flag is set.

**11. What is the acknowledgment number (raw) returned?**

4200111241

This is one more than the server's sequence number.

4200111240 + 1 = 4200111241

#### Data Transfer

**12. Which packet is the first packet containing application data? What flags are set and what do they mean?**

Packet 4 is the first packet that contains application data.

It contains an HTTP GET request for an image from packetlife.net.

The PSH and ACK flags are set.

- PSH: Tells the receiving device to pass the data to the application promptly.
- ACK: Acknowledges that information was received.

At this point, the TCP handshake has been completed and the devices can begin transferring data.

### Reflection

This tutorial helped me better understand how devices communicate with each other. Before this activity, I did not realize how many steps could be involved in something as simple as sending a ping or requesting an image from a website.

I also learned more about the differences between ARP, ICMP, and TCP and how Wireshark can be used to see what is happening on a network.
