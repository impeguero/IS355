
# Tutorial 9: Cyber Security Management

## Task 1: Select Security Objectives

For my fitness center project, I chose four security objectives from the NIST Cybersecurity Framework. I selected two from the Protect function and two from the Detect function based on what I thought would be most useful for protecting the fitness center.

### Objective 1

- **Function:** Protect (PR)
- **Category:** Identity Management, Authentication, and Access Control (PR.AA)
- **Sub-category:** PR.AA-03 — Users, services, and hardware are authenticated.

**Why is this important?**

Since the fitness center stores members' personal information, it is important to make sure that only certain employees can access it. Employees should have their own login information, and members should not be able to access the staff's systems.

**Attack or vulnerability it may mitigate:**

This could help prevent someone from hacking into an employee's account or gaining access to private membership information. Using strong passwords and multifactor authentication could help prevent this.

### Objective 2

- **Function:** Protect (PR)
- **Category:** Data Security (PR.DS)
- **Sub-category:** PR.DS-11 — Backups of data are created, protected, maintained, and tested.

**Why is this important?**

The fitness center relies on its membership records and class bookings to operate. If something happened to the server and all the information was lost, it would be difficult for employees to continue their daily tasks. Having backups would allow them to recover the information.

**Attack or vulnerability it may mitigate:**

Having backups would be helpful if the fitness center experienced a ransomware attack, accidentally deleted information, or had issues with its server.

### Objective 3

- **Function:** Detect (DE)
- **Category:** Continuous Monitoring (DE.CM)
- **Sub-category:** DE.CM-01 — Networks and network services are monitored to find potentially adverse events.

**Why is this important?**

The fitness center has both guest and staff Wi-Fi, meaning that many different people will be connecting to its network. Monitoring the network would help the fitness center notice if someone was doing something suspicious or trying to access the staff network.

**Attack or vulnerability it may mitigate:**

This could help detect unauthorized access, unusual network activity, and denial-of-service attacks.

### Objective 4

- **Function:** Detect (DE)
- **Category:** Adverse Event Analysis (DE.AE)
- **Sub-category:** DE.AE-02 — Potentially adverse events are analyzed to better understand associated activities.

**Why is this important?**

I think it is important to not only notice suspicious activity but also understand why it is happening. For example, if there are several failed login attempts on an employee's account, the fitness center should look into whether someone is trying to access the account without permission.

**Attack or vulnerability it may mitigate:**

This would help the fitness center identify possible password attacks, malware, or suspicious employee activity before the situation gets worse.

### Source

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

## Task 2: Create Asset Inventory

In Tutorial 8, I identified some of the most important assets in my fitness center. For this task, I expanded my list and separated the assets into six different categories.

Since this is a proposed network, I made up identification numbers and serial numbers for the equipment and other assets.

### 1. Data Assets

| Asset ID | Asset | Storage Location | Classification | CIA Protection |
|---|---|---|---|---|
| A1 | Member personal information | Local server | Confidential | C, I, A |
| A2 | Membership records | Local server | Confidential | C, I, A |
| A3 | Class bookings | Local server | Internal | C, I, A |
| A4 | Payment records | Cloud payment system | Restricted | C, I, A |
| A5 | Security camera footage | Network video recorder | Confidential | C, I, A |
| A6 | Keycard access records | Keycard system | Confidential | C, I, A |
| A7 | Backup files | Backup storage | Confidential | C, I, A |

#### Data Classification

- **Public:** Information that anyone can access.
- **Internal:** Information that is mainly used by employees.
- **Confidential:** Private information that should only be accessed by authorized individuals.
- **Restricted:** Sensitive information that needs extra protection, such as financial information.

#### CIA Protections

- **C (Confidentiality):** Keeping information private.
- **I (Integrity):** Making sure information is accurate and has not been changed without permission.
- **A (Availability):** Making sure information and systems are accessible when needed.

I classified most of the fitness center's data as confidential because it contains private information about members. Payment records are classified as restricted because they may contain sensitive financial information.

### 2. Hardware Assets

| Asset ID | Asset | Serial Number | Location |
|---|---|---|---|
| A8 | Reception computer 1 | PC-001 | Reception desk |
| A9 | Reception computer 2 | PC-002 | Reception desk |
| A10 | Local membership server | SRV-001 | Server room |
| A11 | Router and firewall | RTR-001 | Server room |
| A12 | Network switch | SW-001 | Server room |
| A13 | Staff wireless access point | AP-001 | Staff area |
| A14 | Guest wireless access point | AP-002 | Gym area |
| A15 | Security cameras | CAM-001 series | Throughout the gym |
| A16 | Network video recorder | NVR-001 | Server room |
| A17 | Keycard entry system | KC-001 | Main entrance |
| A18 | Backup storage | BK-001 | Server room |

These are the physical devices that the fitness center needs to operate. If one of these devices stops working, it could affect employees, members, or the security of the building.

### 3. Software Assets

| Asset ID | Software | Identifier | Purpose |
|---|---|---|---|
| A19 | Windows operating system | SW-OS-001 | Runs the reception computers |
| A20 | Membership management software | SW-MEM-001 | Manages memberships and class bookings |
| A21 | Antivirus software | SW-AV-001 | Protects computers from malware |
| A22 | Cloud payment software | SW-PAY-001 | Processes payments |
| A23 | Camera management software | SW-CAM-001 | Manages security cameras |
| A24 | Keycard management software | SW-KC-001 | Manages access to the gym |
| A25 | Backup software | SW-BK-001 | Backs up and restores information |

The fitness center needs different types of software to complete its daily tasks. It is important to keep the software updated because older versions may have security vulnerabilities.

### 4. Network Assets

| Asset ID | Network | Identifier | Purpose |
|---|---|---|---|
| A26 | Staff network | VLAN 10 | Connects employee devices |
| A27 | Guest network | VLAN 20 | Provides Wi-Fi to members |
| A28 | Security camera network | VLAN 30 | Connects cameras and the NVR |
| A29 | Keycard network | VLAN 40 | Connects the keycard system |
| A30 | Server network | VLAN 50 | Connects the server and backup storage |
| A31 | Internet connection | WAN-001 | Provides internet access |

I separated the network into different VLANs because not everyone using the fitness center needs access to the same information. For example, someone using the guest Wi-Fi should not be able to access the membership server or security cameras.

### 5. People Assets

| Asset ID | Person or Group | Identifier | Responsibility |
|---|---|---|---|
| A32 | Fitness center manager | EMP-001 | Manages the fitness center |
| A33 | Reception employees | EMP-002 | Checks in members and manages memberships |
| A34 | IT administrator | IT-001 | Maintains the network |
| A35 | Fitness instructors | EMP-003 | Manages fitness classes |
| A36 | Gym members | MEM-001 | Uses the fitness center |
| A37 | Payment service provider | EXT-001 | Processes customer payments |

People are also important assets because they are responsible for using and managing the different systems. Employees should receive basic cybersecurity training so they know how to recognize suspicious emails, protect passwords, and handle members' information.

### 6. Process Assets

| Asset ID | Process | Identifier | Purpose |
|---|---|---|---|
| A38 | Membership registration | PROC-001 | Registers new members |
| A39 | Member check-in | PROC-002 | Checks whether memberships are active |
| A40 | Payment processing | PROC-003 | Collects membership payments |
| A41 | Class booking | PROC-004 | Allows members to reserve classes |
| A42 | Data backup and recovery | PROC-005 | Backs up and recovers information |
| A43 | Security monitoring | PROC-006 | Looks for suspicious activity |
| A44 | Employee account management | PROC-007 | Creates and removes employee accounts |
| A45 | Software updates | PROC-008 | Fixes software issues and vulnerabilities |

These processes are important because they help the fitness center operate on a daily basis. If one of these processes is interrupted, it could affect both employees and members.

### Reflection

Before completing this task, I mainly thought of assets as physical equipment, such as computers, servers, and routers. I now understand that information, software, people, and daily business activities are also assets that need to be protected.

I also realized how much the different assets depend on each other. For example, if the membership server stops working, employees may have trouble checking in members or accessing class bookings. This is why it is important to consider all types of assets when designing a secure network.

## Task 4: Conduct a Risk Analysis

I completed the risk assessment spreadsheet for my
fitness center project by identifying assets, threats,
and vulnerabilities. I also ranked the vulnerabilities
based on their likelihood and impact.

The completed spreadsheet will be included in my
final project submission.
