

# Week 4: Internetworking

## Task 1: View Routing Table

For this activity, I used Windows PowerShell to identify
my primary network adapter and view its routing table.

### Commands Used

- `Get-NetAdapter -Physical`
- `Get-NetRoute -InterfaceIndex 7`

### Network Adapter Information

- Name: Ethernet 3
- Interface Description: Amazon Elastic Network Adapter
- Interface Index: 7
- Status: Up

### Screenshot

![Routing Table](images/Tut4task1.png)

### Description of Each Row

| Destination Prefix | Next Hop | Description |
|---|---|---|
| 255.255.255.255/32 | 0.0.0.0 | Sends broadcast traffic to the local network. |
| 224.0.0.0/4 | 0.0.0.0 | Sends multicast traffic to a group of devices. |
| 172.16.147.255/32 | 0.0.0.0 | Represents the broadcast address of the local subnet. |
| 172.16.146.213/32 | 0.0.0.0 | Represents the computer's private IPv4 address. |
| 172.16.144.0/22 | 0.0.0.0 | Allows direct communication within the local subnet. |
| 169.254.169.254/32 | 172.16.144.1 | Routes traffic to the AWS metadata service. |
| 169.254.169.253/32 | 172.16.144.1 | Routes traffic to the AWS DNS service. |
| 169.254.169.251/32 | 172.16.144.1 | Routes traffic to a specific link-local address through the gateway. |
| 169.254.169.250/32 | 172.16.144.1 | Routes traffic to a specific link-local address through the gateway. |
| 169.254.169.249/32 | 172.16.144.1 | Routes traffic to a specific link-local address through the gateway. |
| 169.254.169.123/32 | 172.16.144.1 | Routes traffic to the AWS time synchronization service. |
| 0.0.0.0/0 | 172.16.144.1 | Default route for traffic without a more specific IPv4 route. |
| ff00::/8 | :: | Used for IPv6 multicast communication. |
| fe80::9342:28b8:2e45:db9b/128 | :: | Represents the computer's IPv6 link-local address. |
| fe80::/64 | :: | Allows IPv6 communication within the local link. |

### Observations

The routing table showed that the computer's private
IPv4 address was 172.16.146.213 and its default gateway
was 172.16.144.1. I noticed that some destinations
could be reached directly, while others required
traffic to be sent through the gateway.

The routing table contained 12 IPv4 routes and
3 IPv6 routes. The Amazon Elastic Network Adapter
also suggests that the Windows environment is
hosted in the cloud.

## Task 2: Trace Path Through the Internet

For this activity, I used the tracert command in
Windows PowerShell to examine how network traffic
travels to different university websites. I selected
five universities located in different parts of
the world to compare their results.

### Harvard University - United States

Command: `tracert www.harvard.edu`

- Destination IP Address: 192.0.66.20
- Number of Hops: 8
- Average Round-Trip Delay: 2 ms
- Network Provider: Automattic / WordPress VIP
- Possible Router Location: Washington, DC area

The trace successfully reached its destination in
eight hops. Although some requests timed out, the
final destination responded with a delay of 2 ms.

### Stanford University - United States

Command: `tracert www.stanford.edu`

- Destination IP Address: 3.33.186.135
- Number of Hops: 8
- Average Round-Trip Delay: 3 ms
- Network Providers: Netlify and Amazon Web Services

The trace reached its destination in eight hops.
Several intermediate routers did not respond, but
the final destination responded successfully.

The relatively low delay suggests that the request
was handled by a nearby network endpoint rather than
necessarily traveling all the way to California.

### Harvard and Stanford Screenshot

![Harvard and Stanford](images/Tut4task2.1.png)

### University of Oxford - United Kingdom

Command: `tracert www.ox.ac.uk`

![Oxford Traceroute](images/Tut4task2.3.png)

- Destination IP Address: 172.66.169.161
- Number of Hops: 8
- Average Round-Trip Delay: 2.33 ms
- Network Provider: Cloudflare

Although the University of Oxford is located in the
United Kingdom, the response time was very low.
The results showed that the website uses Cloudflare,
which can deliver website content through servers
located closer to the user.

This suggests that my request did not necessarily
travel directly to the United Kingdom.

### University of Tokyo - Japan

Command: `tracert www.u-tokyo.ac.jp`

![Tokyo Traceroute](images/Tut4task2.4.png)

- Destination IP Address: 54.230.79.7
- Number of Hops: 8
- Average Round-Trip Delay: 15.33 ms
- Network Provider: Amazon CloudFront
- Possible Router Location: Atlanta, Georgia

The trace reached its destination in eight hops.
The hostname contained "atl59," which suggests
that the responding server may be located in
the Atlanta area.

Although the university is located in Japan,
Amazon CloudFront may have allowed my request
to reach a server located closer to the source.

### University of Cape Town - South Africa

Command: `tracert www.uct.ac.za`

![Cape Town Additional Screenshot](images/Tut4task2.5.png)

- Destination IP Address: 137.158.159.192
- Maximum Hops Attempted: 30
- Last Responding Hop: 7
- Average Delay at Last Responding Hop: 211.33 ms
- Identifiable Network: AMPATH / FL-IX
- Possible Router Location: Miami, Florida
- Destination Reached: No response received

The University of Cape Town had the highest
observed response time out of the five universities.

At hop 4, the response times were between 23 and
26 ms. The hostname suggested that the traffic
passed through a network exchange in Miami.

At hop 6, the response times increased to
approximately 211 ms. This significant increase
suggests that the traffic may have traveled a
much greater distance.

After hop 7, the remaining requests timed out.
The trace attempted 30 hops without receiving
a response from the final destination. Therefore,
I could not determine the exact number of hops
or the total round-trip delay to the university.

### Comparison of Results

| University | Country | Hops | Average Round-Trip Delay |
|---|---|---|---|
| Harvard | United States | 8 | 2 ms |
| Stanford | United States | 8 | 3 ms |
| Oxford | United Kingdom | 8 | 2.33 ms |
| Tokyo | Japan | 8 | 15.33 ms |
| Cape Town | South Africa | Unknown | 211.33 ms at hop 7 |

### International Destination Discussion

I found the University of Cape Town results the
most interesting because there was a significant
difference in response time compared to the
other universities.

The trace showed that traffic traveled through
different networks, including what appeared to
be a network exchange in Miami. The increase
in delay suggests that the traffic may have
traveled internationally, although the exact
physical route could not be confirmed.

I also learned that the location of a university
does not necessarily determine the location of
its website server. Oxford and Tokyo both use
content delivery networks that can provide
access to their websites through closer servers.

Several factors can affect Internet delay:

- Physical distance between devices.
- Number of routers that traffic passes through.
- Network congestion.
- Routing decisions.
- Location of website servers.
- Processing and transmission delays.

Communication within a local network is generally
faster because devices are closer together and
traffic usually passes through fewer routers.

I also learned that a request timing out does not
necessarily mean that the network is disconnected.
Some routers may be configured not to respond
to traceroute requests.

## Task 3: IP Address Lookup

For this activity, I used WhatIsMyIPAddress.com
to determine how accurately an IP address can
identify my network and geographical location.

Website: https://whatismyipaddress.com/

### Network 1: Loyola University Maryland

![Campus IP Lookup](images/Tut4task3.png)

### IP Address Lookup Results

| Information | Result |
|---|---|
| Public IP Address | 144.126.30.187 |
| Hostname | 144.126.30.187 |
| ASN | 36413 |
| ISP | Loyola University Maryland |
| Services | None detected |
| Country | United States |
| State | Maryland |
| City | Baltimore |
| Latitude | 39.2904 |
| Longitude | -76.6122 |

### Accuracy of the IP Address Lookup

The website accurately identified my university
as the Internet service provider. It also
correctly identified Baltimore, Maryland,
as my approximate geographical location.

However, the website did not identify my exact
building, room, or personal identity. The
coordinates represent an estimated location
associated with the network rather than my
exact physical location.

The IP address displayed was a public IP
address associated with Loyola's network.
It was not necessarily the private IP address
assigned directly to my personal computer.

Multiple devices connected to the same network
may share a public IP address.


### IP Geolocation Database

**Database:** DB-IP Country Lite (December 2026)

**Source:** https://db-ip.com/db/download/ip-to-country-lite

I downloaded the free DB-IP Country Lite database
and opened it using Apple Numbers to explore how
IP addresses are associated with different countries.

![IP Geolocation Database](images/Tut4task3.1.png)
![IP Geolocation Database](images/Tut4task3.2.png)


The database organizes information into three columns:

| Column | Description |
|---|---|
| Column A | Starting IP address of a range. |
| Column B | Ending IP address of a range. |
| Column C | Country code associated with the IP address range. |

### Observations

The database groups IP addresses into ranges rather
than listing every individual IP address separately.
Each range is associated with a country code, such
as US for the United States.

This helps explain how IP lookup websites can
estimate the geographical location of a network.

However, this country-level database cannot identify
a person's exact location, street address, or identity.

### Reflection

This activity helped me understand how IP geolocation
works and why an IP address can provide information
about a network without revealing someone's exact
physical location.


## Task 4: Project Plan

### Project Overview

Our project focuses on designing a secure and
reliable network for a fitness center.

The fitness center requires a network that
supports reception computers, a local membership
server, staff Wi-Fi, guest Wi-Fi, security cameras,
a network video recorder, a keycard entry system,
and cloud-based payment services.

### Project Objectives

- Create a functional network design.
- Protect sensitive membership information.
- Separate guest devices from internal systems.
- Organize network devices using VLANs.
- Provide reliable communication between devices.
- Identify potential network security risks.

### Project Progress

- Identified the fitness center's requirements.
- Identified the necessary network equipment.
- Created a draft network diagram.
- Began organizing devices into separate VLANs.
- Organized project documentation using GitHub.

### Proposed Communication Plan

Our group plans to communicate through group
messages and meet at least once a week to
discuss our progress, divide responsibilities,
and address any challenges.

GitHub will be used to document our progress
and organize project files.

### Proposed Project Schedule

| Stage | Activity |
|---|---|
| Stage 1 | Identify network requirements and equipment. |
| Stage 2 | Create the draft network diagram. |
| Stage 3 | Organize VLANs and assign IP addresses. |
| Stage 4 | Identify security risks and solutions. |
| Stage 5 | Review and finalize the network design. |
| Stage 6 | Complete project documentation and submission. |


## Overall Reflection

This tutorial helped me better understand how
devices communicate within local networks and
across the Internet.

I found the traceroute activity particularly
interesting because I expected international
websites to always have longer response times.
However, my results showed that content delivery
networks can allow users to access international
websites through servers located closer to them.

I also learned that IP addresses can provide
useful information about a network without
necessarily revealing someone's exact location.

These concepts will be useful for our fitness
center project because understanding routing,
IP addressing, and network communication will
help us create a more organized and secure
network design.

