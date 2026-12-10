
# Tutorial 10: Cyber Security Controls

## Task 1: Essential Eight Mitigation Strategies

For my fitness center project, I chose four of the Essential Eight mitigation strategies that I believe would be the most helpful in protecting the fitness center's network and member information.

### 1. Patch Applications

**Group:** Prevent Malware Delivery and Execution

I would make sure that the applications on both reception computers are regularly updated. This includes web browsers and the software used to manage memberships and class bookings. If these applications are not updated, hackers could take advantage of weaknesses in the software and potentially gain access to private information.

### 2. Restrict Administrative Privileges

**Group:** Limit the Extent of Cyber Security Incidents

Not every employee at the fitness center needs access to everything on the network. For example, receptionists should be able to update memberships and book classes, but they should not be able to change network settings or install unauthorized software. I would limit administrative access to the people responsible for managing the network.

### 3. Multi-Factor Authentication (MFA)

**Group:** Limit the Extent of Cyber Security Incidents

I would use multi-factor authentication for employees logging into the membership system and cloud payment service. Instead of only entering a password, employees would also have to verify their identity through an authentication app. This would make it harder for someone to access these systems if they were able to steal an employee's password.

### 4. Regular Backups

**Group:** Recover Data and System Availability

Since the fitness center stores member information on a local server, I would make sure that the information is backed up daily. This would include member names, contact information, membership records, and class bookings. I would also store the backups separately from the main server so that the information could still be recovered if something happened to the server.

### Reasons for Selecting These Strategies

I chose these four strategies because I felt they were the most important for the type of information and equipment used in my fitness center. Losing member information or having someone gain unauthorized access to the network could cause a lot of problems for both the business and its members.

I did not prioritize application control because restricting administrative privileges would already help prevent employees from installing unauthorized applications. Configuring Microsoft Office macro settings was also less of a priority because my project mainly focuses on membership management and payments rather than Office documents. Patching operating systems and user application hardening are still important, but I wanted to focus on protecting member information, preventing unauthorized access, and making sure information could be recovered first.

## Task 2: Explore and Select NIST Controls

After looking through the NIST SP 800-53 Control Catalog, I selected eight controls that I thought were relevant to my fitness center project.

### 1. AC-6: Least Privilege

**Family:** Access Control (AC)

I chose this control because employees should only have access to what they need to do their jobs. At the fitness center, receptionists would be able to access membership records and class bookings, while only authorized IT personnel would be able to make changes to the network and server. This would help prevent employees from accidentally or intentionally making changes they are not supposed to make.

### 2. AC-18: Wireless Access

**Family:** Access Control (AC)

This control is important because the fitness center has both staff and guest Wi-Fi. I would separate these two networks and make sure the staff network requires secure authentication. Members using the guest Wi-Fi would only be able to access the internet and would not be able to connect to the reception computers or membership server.

### 3. IA-2: Identification and Authentication (Organizational Users)

**Family:** Identification and Authentication (IA)

I would give each employee their own username and password instead of having everyone share the same account. I would also use multi-factor authentication for systems that contain sensitive information, where supported. Having separate accounts would make it easier to keep track of who is accessing the systems and prevent unauthorized users from logging in.

### 4. CP-9: System Backup

**Family:** Contingency Planning (CP)

If the fitness center's local server stopped working or experienced a cyberattack, important member information could be lost. To prevent this, I would back up the server every day and store encrypted copies of the information in a separate location. I would also occasionally test the backups to make sure the information could actually be recovered.

### 5. SC-7: Boundary Protection

**Family:** System and Communications Protection (SC)

I chose this control because the fitness center has several different devices connected to its network. I would use a firewall and VLANs to separate the reception computers, staff Wi-Fi, guest Wi-Fi, and security devices. The firewall would help control which devices are allowed to communicate with each other. For example, someone using the guest Wi-Fi should not be able to access the membership server.

### 6. SI-2: Flaw Remediation

**Family:** System and Information Integrity (SI)

Outdated software can make it easier for hackers to gain access to a system. I would regularly check for updates on the reception computers, local server, router, firewall, and security cameras. Keeping these devices updated would help fix security weaknesses and reduce the chances of a cyberattack.

### 7. PE-3: Physical Access Control

**Family:** Physical and Environmental Protection (PE)

I think physical security is just as important as protecting the network. The fitness center would use its keycard system to control who can enter the building. I would also keep the local server, network switch, and network video recorder in a locked area that only authorized employees could access. If someone lost their keycard, it would be deactivated so that another person could not use it.

### 8. AT-2: Literacy Training and Awareness

**Family:** Awareness and Training (AT)

Even if the fitness center has good security measures, employees could still accidentally put the network at risk. I would provide cybersecurity training to employees when they are first hired and throughout the year. This would teach them how to recognize phishing emails, avoid suspicious links, protect member information, and report anything unusual.

## Conclusion

After completing this tutorial, I realized that protecting a network involves more than just having a firewall and strong passwords. There are several other things to consider, such as employee training, physical security, software updates, and backups. Applying these strategies and controls to my fitness center project would help protect member information and reduce the chances of a cyberattack. It would also help the fitness center continue its daily operations if a security incident were to happen.

## References

- Australian Cyber Security Centre (ACSC) - Essential Eight Mitigation Strategies
- NIST SP 800-53 Revision 5 - Security and Privacy Controls for Information Systems and Organizations
- NIST SP 800-53 Control Catalog provided in Moodle
