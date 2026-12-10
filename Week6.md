
# Tutorial 6: Wireless Networks

## Task 1: View Wi-Fi Details

### Attempt 1: Using PowerShell

I initially attempted to use Windows PowerShell through
Loyola's virtual desktop to collect information about
wireless networks using the WiFiTools module.

The commands provided in the tutorial were:

```powershell
Install-Module WiFiTools
Show-WiFiState
Scan-WiFiAPs
Show-WiFiInterface
Get-WiFiLog | Select-Object -First 10
```

However, I accidentally entered all of the commands on
the same line instead of running them individually.

PowerShell returned the following error:

"A positional parameter cannot be found that accepts
argument 'Show-WiFiState'."

![PowerShell Command Error](images/Tut6Task1CommandError.png)

This error occurred because PowerShell interpreted the
additional commands as arguments for Install-Module
instead of recognizing them as separate commands.

### Attempt 2: Installing WiFiTools

I then attempted to install the WiFiTools module
separately using the following command:

```powershell
Install-Module WiFiTools
```

However, I received another error stating that
administrator rights were required to install the module.

![PowerShell Administrator Error](images/Tut6Task1Error2.png)

Since I was using Loyola's virtual desktop, I did not
have the administrator permissions required to install
the module in the default location.

### Attempt 3: Installing WiFiTools as Current User

I attempted to resolve the administrator permissions
issue by using the following command:

```powershell
Install-Module WiFiTools -Scope CurrentUser
```

PowerShell then displayed a warning about installing
the module from an untrusted repository called PSGallery.

![PowerShell Repository Warning](images/Tut6Task1Install.png)

After experiencing these difficulties, I decided to
use the alternative Mac method provided in the tutorial
to collect information about wireless access points.

### Mac Wi-Fi Details

I held down the Option key and clicked the Wi-Fi icon
on my Mac to view information about my wireless
connection.

I was connected to Loyola's HoundNet_Guest network.

![Mac Wi-Fi Details](images/Tut6Task1Mac.png)

### Access Point Information

| Setting | Information |
|---|---|
| SSID | HoundNet_Guest |
| BSSID | 1c:30:03:be:dc:62 |
| Frequency Band | 5 GHz |
| Channel | 36 |
| Channel Width | 40 MHz |
| Data Rate (Tx Rate) | 270 Mbps |
| Security | None |
| PHY Mode | 802.11n |
| RSSI | -64 dBm |
| Noise | -94 dBm |

The wireless network was using the 5 GHz frequency
band with a transmission rate of 270 Mbps. This
represents the wireless connection rate rather than
the actual Internet download speed.

I also noticed that HoundNet_Guest did not have
wireless encryption enabled.

### Nearby Wireless Access Points

I used the Wireless Diagnostics Scan feature on my
Mac to identify additional wireless access points
nearby.

![Wireless Access Point Scan](images/Tut6Task1Scan.png)

The scan detected a total of 72 wireless network entries.

| Frequency Band | Number Detected |
|---|---:|
| 2.4 GHz | 29 |
| 5 GHz | 43 |
| 6 GHz | 0 |
| Total | 72 |

The scan recommended channel 11 for the 2.4 GHz
frequency band and channels 165 and 144 for the
5 GHz frequency band.

I noticed that more wireless network entries were
using the 5 GHz frequency band than the 2.4 GHz
frequency band. No entries were detected using
the 6 GHz frequency band.

### Comparison of Access Points

| Setting | AP 1 | AP 2 | AP 3 |
|---|---|---|---|
| SSID | HoundNet_Guest | eduroam | HoundNet |
| BSSID | 1c:30:03:be:dc:62 | 1c:30:03:be:dc:61 | 1c:30:03:be:d7:e0 |
| Frequency Band | 5 GHz | 5 GHz | 5 GHz |
| Channel | 36 | 36 | 153 |
| Channel Width | 40 MHz | 40 MHz | 40 MHz |
| Security | None | WPA2 Enterprise | WPA2 Enterprise |
| Protocol | 802.11n | 802.11a/n | 802.11a/n |
| RSSI | -64 dBm | -61 dBm | -46 dBm |
| Data Rate | 270 Mbps | Not measured | Not measured |

Out of the three selected access points, HoundNet
had the strongest signal because its RSSI value
was closest to zero.

I also noticed that eduroam and HoundNet used WPA2
Enterprise security, while HoundNet_Guest did not
have wireless encryption enabled.

I was only able to collect the transmission rate
for HoundNet_Guest because that was the network
my Mac was connected to.

### Task 1 Reflection

Although I experienced several difficulties using
PowerShell, I was still able to complete the task
using my Mac. I learned that PowerShell commands
need to be entered separately and that certain
installations require additional permissions.

This task helped me understand the differences
between SSIDs, BSSIDs, frequency bands, channels,
data rates, and signal strength.

I found it interesting that multiple access points
could have the same network name but different
BSSIDs and channels. This allows Loyola to provide
wireless coverage throughout campus.

I also gained a better understanding of how wireless
security and channel selection can affect the
performance and reliability of a network.

---

## Task 2: Use Wi-Fi Access Point

For this task, I used the TP-Link Archer C6 router
emulator to explore the different settings available
when configuring a wireless network.

I reviewed the router status, wireless settings,
guest network settings, and security settings.

Emulator used:
https://www.tp-link.com/au/support/emulator/

### Router Status

![Router Status](images/Tut6Task2Status.png)

The router supports both 2.4 GHz and 5 GHz frequency
bands. Its local IP address is 192.168.0.1, and DHCP
is enabled.

DHCP allows devices to automatically receive IP
addresses when they connect to the network instead
of requiring each device to be configured manually.

| Setting | Current Configuration |
|---|---|
| Internet IP Address | 192.168.66.117 |
| Internet Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.66.25 |
| Primary DNS | 192.168.66.25 |
| Secondary DNS | 192.168.66.1 |
| LAN IP Address | 192.168.0.1 |
| LAN Subnet Mask | 255.255.255.0 |
| Connection Type | Dynamic IP |
| DHCP | Enabled |
| Wireless Radio | Enabled |
| Current 2.4 GHz Channel | 6 |

### Wireless Settings

![Wireless Settings](images/Tut6Task2Wireless.png)

The wireless network was configured with the SSID
TP-Link_593D, automatic channel selection, automatic
channel width, and high transmit power.

I also noticed that the wireless network did not
have security enabled.

| Setting | Current Configuration |
|---|---|
| SSID | TP-Link_593D |
| Frequency Band Displayed | 2.4 GHz |
| Wireless Security | No Security |
| Wireless Mode | 802.11b/g/n mixed |
| Channel Width | Auto |
| Channel | Auto |
| Transmit Power | High |
| Hide SSID | Disabled |
| Wireless Radio | Enabled |

### Recommended Wireless Settings

**Network Name (SSID)**

I would change the network name to something that
allows authorized users to easily identify the network.
For example, for my fitness center project, I would
use Fitness_Staff and Fitness_Guest.

**Wireless Security**

I would enable WPA2-Personal with AES encryption
or WPA3 if the equipment supports it. Leaving the
network unsecured could allow unauthorized users
to connect to the network.

**Password**

I would create a strong and unique password to
reduce the risk of unauthorized access. I would
also use different passwords for the staff and
guest networks.

**Frequency Band**

I would use both the 2.4 GHz and 5 GHz frequency
bands. The 2.4 GHz band generally provides better
coverage over longer distances, while the 5 GHz
band can provide higher speeds and less interference.

**Channel Selection**

For the 2.4 GHz frequency band, I would select
the least congested channel from channels 1, 6,
and 11. This would help reduce interference from
nearby wireless networks.

**Channel Width**

I would use a channel width of 20 MHz for the
2.4 GHz frequency band to reduce overlapping
channels and interference.

**Transmit Power**

I would adjust the transmit power based on the
size of the building and the coverage needed.
Using the highest transmit power is not always
necessary and can contribute to interference
between access points.

### Guest Network Settings

![Guest Network Settings](images/Tut6Task2Guest.png)

The guest network settings allow the administrator
to create a separate wireless network for visitors.

The guest network was disabled and had no security
selected. The detailed guest network settings page
also showed that guests were allowed to see each
other, while access to the local network was disabled.

| Setting | Current Configuration |
|---|---|
| Guest Network | Disabled |
| Guest SSID | wire_2g_12 |
| Frequency Band Displayed | 2.4 GHz |
| Security | No Security |
| Hide SSID | Enabled |
| Allow Guests to See Each Other | Enabled on settings page |
| Allow Guests to Access Local Network | Disabled |

The router status page showed a different value
for whether guests could see each other. I used
the detailed guest network settings page when
evaluating this setting.

I would enable the guest network if the business
needed to provide Internet access to visitors.

I would also enable wireless security, use a separate
guest password, and prevent guests from communicating
with each other.

I would make the guest SSID visible so visitors
could easily locate the network.

Most importantly, I would keep guest access to the
local network disabled. This would help prevent
visitors from accessing private business information
and internal devices.

### Security Settings

![Security Settings](images/Tut6Task2Security.png)

The security section included several settings
designed to protect the network against unwanted
or excessive network traffic.

The available settings included:

- DoS Protection
- ICMP-FLOOD Attack Filtering
- UDP-FLOOD Attack Filtering
- TCP-SYN-FLOOD Attack Filtering
- Ignore Ping Packet From WAN Port
- Forbid Ping Packet From LAN Port
- Blocked DoS Host List

DoS protection helps protect a network from certain
attacks that attempt to overwhelm network resources
with excessive traffic.

The emulator showed that DoS protection and traffic
statistics must be enabled at the same time.

I would consider enabling these settings and selecting
appropriate filtering levels to help protect the
network without blocking legitimate traffic.

I would also review the firewall settings and monitor
blocked devices for suspicious activity.

I would not automatically block all internal ping
requests because they can be useful when testing
and troubleshooting the network.

### Important Wi-Fi Settings and Recommendations

| Setting | Recommended Configuration | Reason |
|---|---|---|
| SSID | Recognizable network name | Makes the network easier to identify |
| Wireless Security | WPA2-AES or WPA3 if supported | Protects wireless communications |
| Password | Strong and unique password | Prevents unauthorized access |
| Frequency Band | 2.4 GHz and 5 GHz | Provides coverage and performance |
| Channel | Least congested channel | Reduces interference |
| Channel Width | 20 MHz for 2.4 GHz | Reduces overlapping channels |
| Transmit Power | Based on coverage requirements | Reduces unnecessary interference |
| Guest Network | Enable a separate guest network | Separates visitors from employees |
| Guest Security | WPA2 or WPA3 if supported | Protects guest connections |
| Hide SSID | Disabled | Makes the network easier to locate |
| Guest Isolation | Enabled | Prevents guests from accessing each other |
| Local Network Access | Disabled for guests | Protects internal resources |
| DoS Protection | Enable if supported | Helps protect against excessive malicious traffic |
| DHCP | Enabled | Automatically assigns IP addresses |
| WPS | Disabled if not needed | Reduces unnecessary security risks |
| Firmware | Keep updated | Addresses security vulnerabilities |

### Task 2 Reflection

After exploring the TP-Link router emulator, I
realized how many different settings need to be
considered when designing a wireless network.

Security is especially important because an unsecured
network could allow unauthorized users to connect.

I also learned that creating a guest network can
help businesses provide Internet access to customers
without giving them access to private business
resources.

Another important consideration is selecting the
appropriate frequency bands and channels to reduce
interference and provide reliable wireless coverage.

The emulator allowed me to explore these settings
without making changes to an actual router.

---

## Task 3: Continue Your Project

### Fitness Center Network Design

For my project, I continued working on the network
design for a fitness center.

The fitness center requires a network that supports
daily business operations while protecting sensitive
membership information and providing Internet access
to gym members.

The proposed network includes:

- Two reception computers
- Local membership server
- Backup storage
- Router and firewall
- Network switch
- Staff wireless access
- Guest wireless access
- Security cameras
- Network video recorder (NVR)
- Keycard entry system
- Cloud payment services

### Current Network Design

![Fitness Center Network Design](images/FitnessNetwork.png)

### Applying This Week's Tutorial

After exploring the Wi-Fi settings on my Mac and
the TP-Link Archer C6 router emulator, I gained a
better understanding of how wireless networks can
be configured for performance and security.

For my fitness center project, I would create two
separate wireless networks.

**Fitness_Staff**

This network would be used by employees to access
authorized business resources, including membership
records, class bookings, and cloud payment services.

The staff network would be password protected and
would only be available to authorized employees.

**Fitness_Guest**

This network would be used by gym members and visitors
who need access to the Internet.

Guests would not be allowed to access the membership
server, reception computers, security cameras, or
keycard entry system.

Guest isolation would also be enabled to prevent
visitors from communicating with other guest devices.

### Proposed Wireless Network Settings

| Setting | Staff Wi-Fi | Guest Wi-Fi |
|---|---|---|
| SSID | Fitness_Staff | Fitness_Guest |
| Security | WPA2 or WPA3 | WPA2 or WPA3 |
| Frequency Band | 2.4 GHz and 5 GHz | 2.4 GHz and 5 GHz |
| Password | Restricted to employees | Separate guest password |
| Internet Access | Enabled | Enabled |
| Internal Network Access | Authorized access | Disabled |
| Client Isolation | Based on staff needs | Enabled |
| DHCP | Enabled | Enabled |
| VLAN | VLAN 10 | VLAN 20 |

### Proposed VLAN Organization

I would use VLANs to separate different types of
devices and network traffic within the fitness center.

| VLAN | Network | Purpose |
|---|---|---|
| VLAN 10 | Staff Network | Reception computers and staff Wi-Fi |
| VLAN 20 | Guest Network | Internet access for gym members |
| VLAN 30 | Server Network | Membership server and backup storage |
| VLAN 40 | Security Network | Security cameras and NVR |
| VLAN 50 | Access Control Network | Keycard entry system |

Separating the devices into different VLANs would
help improve security and reduce unnecessary traffic
between different areas of the network.

Firewall rules would also be needed to control which
VLANs are allowed to communicate with each other.

For example, the guest VLAN would only be allowed
to access the Internet and necessary network services,
while authorized reception computers would be allowed
to communicate with the membership server.

The security cameras would communicate with the
network video recorder, while the keycard entry
system would have restricted access to other
areas of the network.

### Network Security Improvements

Based on this week's tutorial, I would consider
the following improvements to my network design:

- Separate staff and guest Wi-Fi using VLANs.
- Use strong passwords and wireless encryption.
- Prevent guests from accessing internal devices.
- Enable guest client isolation.
- Use firewall rules to control network traffic.
- Select wireless channels that reduce interference.
- Position access points to provide adequate coverage.
- Keep router and access point firmware updated.
- Restrict access to membership records.
- Regularly back up important business information.
- Separate security cameras and access control devices
  from the guest and staff networks.

### Wireless Coverage and Performance

Since the fitness center may have different areas,
such as the reception desk, workout areas, and
fitness classrooms, I would consider where wireless
access points should be located.

I would use both the 2.4 GHz and 5 GHz frequency
bands to provide a balance between coverage and
performance.

I would also consider the number of gym members
using the guest network at the same time.

If necessary, I would use Quality of Service (QoS)
or bandwidth limits to prevent guest traffic from
negatively affecting important business operations,
such as cloud payment processing.

### Areas for Professor Feedback

Before completing my final network design, I would
like to receive feedback on the following areas:

- Whether my VLANs are organized correctly.
- Whether my wireless access points are connected
  correctly.
- Whether the security cameras and keycard entry
  system should have separate VLANs.
- Whether my firewall rules provide enough protection
  for the membership server.
- Whether additional access points are necessary
  for the fitness center.
- Whether my network design includes all necessary
  equipment.

### Next Steps

My next steps are to review my network diagram,
confirm the connections between devices, finalize
the VLAN organization, and make any necessary
changes based on feedback from my professor.

I also plan to review the IP addressing and firewall
rules to ensure that the different networks can
communicate only when necessary.

### Task 3 Reflection

This week's tutorial helped me understand that
designing a wireless network involves more than
simply allowing devices to connect to the Internet.

It also requires considering security, interference,
network coverage, and the different needs of users.

For my fitness center project, separating the staff
and guest networks is especially important because
the business stores sensitive membership information.

I plan to apply what I learned this week to improve
the security and reliability of my final network
design.

---

## Overall Weekly Reflection

This week's tutorial helped me better understand
wireless networks by allowing me to explore both
an actual wireless connection and a simulated router.

Although I initially experienced difficulties with
PowerShell, I was able to use my Mac to successfully
collect information about wireless access points.

I learned how to identify access points, compare
frequency bands, interpret signal strength, and
evaluate wireless security settings.

Exploring the TP-Link router emulator also helped
me understand the importance of wireless encryption,
guest network isolation, channel selection, and
other security settings.

I gained a better understanding of how these concepts
can be applied to a real business network.

For my fitness center project, I can use this
information to design separate wireless networks
for employees and visitors while protecting sensitive
business information and providing reliable
Internet access.
