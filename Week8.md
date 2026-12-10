
# Tutorial 8: Attacks and Vulnerabilities

## Task 1: CIA Protections

For my project, I am designing a network for a fitness center. The fitness center uses several devices and systems to manage memberships, process payments, provide internet access, and maintain the security of the facility. The CIA Triad consists of confidentiality, integrity, and availability. Each of these protections is important for keeping the fitness center's network secure and operational.

### Asset 1: Local Membership Server

- **Confidentiality:** Members' personal information, including names, contact information, and membership records, should only be accessible to authorized employees.
- **Integrity:** Membership information and class bookings should not be changed or deleted without authorization.
- **Availability:** Employees need access to the server during business hours to manage memberships and class reservations.

### Asset 2: Reception Computers

- **Confidentiality:** Unauthorized individuals should not be able to access employee accounts or customer information.
- **Integrity:** Information entered by reception employees should remain accurate and protected from unauthorized changes.
- **Availability:** The computers need to be operational so employees can check in members, register new customers, and manage memberships.

### Asset 3: Security Cameras

- **Confidentiality:** Only authorized employees should be able to view security camera footage to protect the privacy of members.
- **Integrity:** Security footage should not be altered or deleted because it may be needed as evidence.
- **Availability:** Cameras should remain operational to monitor the fitness center and record suspicious activity.

### Asset 4: Network Video Recorder (NVR)

- **Confidentiality:** Stored video recordings should only be accessible to authorized personnel.
- **Integrity:** Recordings should remain accurate and protected from unauthorized modifications.
- **Availability:** Employees should be able to retrieve recordings when investigating an incident.

### Asset 5: Keycard Entry System

- **Confidentiality:** Members' keycard information should be protected from unauthorized access.
- **Integrity:** Membership access permissions should not be changed without authorization.
- **Availability:** The keycard system must remain operational so authorized members can enter the fitness center.

### Asset 6: Staff Wi-Fi

- **Confidentiality:** Information transmitted through the staff network should be protected from guests and unauthorized individuals.
- **Integrity:** Network settings should not be modified by unauthorized users.
- **Availability:** Employees need a reliable internet connection to complete their daily responsibilities.

### Asset 7: Guest Wi-Fi

- **Confidentiality:** Guest network traffic should be separated from the private staff network to protect sensitive business information.
- **Integrity:** Guests should not be able to modify network settings.
- **Availability:** Members should have access to a reliable internet connection while using the fitness center.

### Asset 8: Cloud Payment System

- **Confidentiality:** Customers' payment and financial information should be protected.
- **Integrity:** Payment amounts and transaction records should remain accurate to prevent fraud and incorrect charges.
- **Availability:** Employees need access to the payment system to process membership fees and other purchases.

### Asset 9: Router and Firewall

- **Confidentiality:** Administrative passwords and network configurations should only be accessible to authorized personnel.
- **Integrity:** Firewall rules and router settings should not be changed without permission.
- **Availability:** The router and firewall must remain operational to provide network connectivity and protection.

### Asset 10: Network Switch

- **Confidentiality:** Administrative access to the switch should be restricted.
- **Integrity:** VLAN configurations should be protected to prevent unauthorized access between different sections of the network.
- **Availability:** The switch must remain operational because it connects multiple devices throughout the fitness center.

### Asset 11: Backup Storage

- **Confidentiality:** Backup copies of membership records and other sensitive information should be protected.
- **Integrity:** Backup files should remain accurate and free from unauthorized changes.
- **Availability:** Backups should be accessible if the original data is lost, damaged, or affected by a cyberattack.

---

## Task 2: Threat Sources and Motivation

The fitness center could be targeted by several types of attackers. Each attacker may have a different motivation depending on the information or resources they want to access.

### Threat Source 1: Cybercriminal

- **Motivation:** To steal customers' personal or financial information for financial gain. A cybercriminal may also use ransomware to demand money from the fitness center.

### Threat Source 2: Disgruntled Employee

- **Motivation:** To seek revenge against the fitness center by deleting membership records, changing employee information, or disrupting business operations.

### Threat Source 3: Unauthorized Gym Member

- **Motivation:** To gain access to the fitness center without paying membership fees or to access services that are not included in their membership.

### Threat Source 4: Neighbor or Nearby Individual

- **Motivation:** To gain free internet access by connecting to the fitness center's wireless network without permission.

### Threat Source 5: Competitor

- **Motivation:** To obtain confidential business information, such as membership records, pricing information, or customer contact information, to gain a competitive advantage.

### Threat Source 6: Inexperienced Hacker

- **Motivation:** To practice hacking skills, experiment with network vulnerabilities, or gain recognition without necessarily having a financial motivation.

### Threat Source 7: Former Employee

- **Motivation:** To access confidential information or disrupt business operations using an account that was not properly disabled after leaving the company.

### Threat Source 8: Physical Intruder

- **Motivation:** To steal equipment, gain unauthorized access to restricted areas, or interfere with the security cameras and keycard entry system.

---

## Task 3: Explore Vulnerabilities

The National Vulnerability Database (NVD) provides information about publicly disclosed cybersecurity vulnerabilities. Each vulnerability is assigned a Common Vulnerabilities and Exposures (CVE) identification number. The Common Vulnerability Scoring System (CVSS) measures the severity of a vulnerability, while the Common Weakness Enumeration (CWE) identifies the type of weakness responsible for the vulnerability.

The following three vulnerabilities were published within the past 12 months.

### Vulnerability 1: Critical Severity

- **CVE ID:** CVE-2026-76486
- **Date Published:** October 7, 2026
- **CVSS Version 3.1 Score:** 9.8
- **Severity:** Critical
- **Company:** Cisco Systems, Inc.
- **Affected Product:** Cisco NX-OS Software
- **CWE ID:** CWE-121
- **CWE Name:** Stack-based Buffer Overflow

#### CVE Description

A vulnerability in a network monitoring feature of Cisco NX-OS could allow an unauthorized remote attacker to run code with administrative privileges or interrupt the operation of an affected network device.

#### Impact on the CIA Triad

| Protection | Impact |
|---|---|
| Confidentiality | High |
| Integrity | High |
| Availability | High |

#### Product Description

Cisco NX-OS is an operating system used on Cisco networking equipment. It helps organizations manage network switches, network traffic, and communication between devices.

#### Simple Explanation

This vulnerability occurs because the software does not properly check certain incoming network data. This can cause problems with how the device handles memory. An attacker could potentially gain control of the affected device or cause it to stop functioning.

This type of vulnerability is concerning for my fitness center because network switches are responsible for connecting several important devices. If a switch stopped working, employees could lose access to the membership server and other network resources.

#### Detection and Mitigation Techniques

- Install security updates provided by Cisco.
- Review installed software versions to determine whether devices are affected.
- Monitor network devices for unexpected crashes or restarts.
- Restrict unnecessary access to network infrastructure.
- Disable unnecessary network features when appropriate.

#### Sources

- [NIST NVD - CVE-2026-76486](https://nvd.nist.gov/vuln/detail/CVE-2026-76486)
- [CWE-121](https://cwe.mitre.org/data/definitions/121.html)
- [Cisco Security Advisory](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-ngoam-rce-LWKQ4BU)

---

### Vulnerability 2: High Severity

- **CVE ID:** CVE-2026-13425
- **Date Published:** July 29, 2026
- **CVSS Version 3.1 Score:** 7.2
- **Severity:** High
- **Developer:** code4life
- **Affected Product:** Database for CF7 WordPress Plugin
- **Affected Versions:** 1.2.6 and earlier
- **CWE ID:** CWE-79
- **CWE Name:** Improper Neutralization of Input During Web Page Generation (Cross-site Scripting)

#### CVE Description

The Database for CF7 plugin contains a stored cross-site scripting vulnerability caused by inadequate validation and handling of information submitted through website forms.

#### Impact on the CIA Triad

| Protection | Impact |
|---|---|
| Confidentiality | Low |
| Integrity | Low |
| Availability | None |

#### Product Description

Database for CF7 is a WordPress plugin that stores information submitted through Contact Form 7. Businesses can use it to keep records of customer inquiries and other information submitted through online forms.

#### Simple Explanation

The plugin does not properly check certain information entered into website forms. As a result, harmful scripts could be stored by the website and run when someone views the affected content.

For my fitness center, this type of vulnerability could become a concern if the business used a WordPress website to collect membership inquiries or customer contact information.

#### Detection and Mitigation Techniques

- Check whether the website uses an affected version of the plugin.
- Install a corrected version when available.
- Remove or disable the plugin if a security update is unavailable.
- Monitor website form submissions for suspicious content.
- Properly validate user input and safely display stored information.

#### Sources

- [NIST NVD - CVE-2026-13425](https://nvd.nist.gov/vuln/detail/CVE-2026-13425)
- [CWE-79](https://cwe.mitre.org/data/definitions/79.html)
- [Wordfence Vulnerability Advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/07fda92e-a085-42c7-a16d-1eace1dee195)

---

### Vulnerability 3: Medium Severity

- **CVE ID:** CVE-2026-56045
- **Date Published:** June 26, 2026
- **CVSS Version 3.1 Score:** 7.1
- **Severity:** High

The above vulnerability does not meet the Medium severity requirement, so the following vulnerability is selected instead.

- **CVE ID:** CVE-2026-104313
- **Date Published:** October 3, 2026
- **CVSS Version 3.1 Score:** 6.1
- **Severity:** Medium
- **Company:** WPClever
- **Affected Product:** WPC Estimated Delivery Date for WooCommerce
- **Affected Versions:** 4.0.1 and earlier
- **CWE ID:** CWE-79
- **CWE Name:** Improper Neutralization of Input During Web Page Generation (Cross-site Scripting)

#### CVE Description

The plugin contains a reflected cross-site scripting vulnerability because certain user inputs are not properly validated or safely displayed.

#### Impact on the CIA Triad

| Protection | Impact |
|---|---|
| Confidentiality | Low |
| Integrity | Low |
| Availability | None |

#### Product Description

WPC Estimated Delivery Date is a WordPress plugin used with WooCommerce to provide customers with estimated delivery dates when purchasing products online.

#### Simple Explanation

The plugin does not properly handle certain information provided by users. An attacker could take advantage of this weakness by tricking a user into interacting with harmful website content. This could allow unauthorized scripts to run in the user's browser.

If the fitness center decided to sell merchandise or fitness equipment through an online store, this type of vulnerability could put customers and employees at risk.

#### Detection and Mitigation Techniques

- Review the installed plugin version.
- Update to a corrected version when available.
- Disable the plugin if no security update is available.
- Monitor website activity for suspicious behavior.
- Educate employees about the risks of suspicious links.
- Implement proper input validation and output escaping.

#### Sources

- [NIST NVD - CVE-2026-104313](https://nvd.nist.gov/vuln/detail/CVE-2026-104313)
- [CWE-79](https://cwe.mitre.org/data/definitions/79.html)

### Vulnerability Comparison

| CVE ID | Company or Developer | CVSS Score | Severity | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|---|
| CVE-2026-76486 | Cisco | 9.8 | Critical | High | High | High |
| CVE-2026-13425 | code4life | 7.2 | High | Low | Low | None |
| CVE-2026-104313 | WPClever | 6.1 | Medium | Low | Low | None |

These vulnerabilities demonstrate that different weaknesses can have different impacts on confidentiality, integrity, and availability. The critical vulnerability would be my highest priority because it could affect all three areas of the CIA Triad. However, medium and high severity vulnerabilities should not be ignored because they can still expose sensitive information and create security risks.

---

## Task 4: Vulnerability Disclosures

### Why might a vendor take time before making a vulnerability public?

I believe vendors may take time before publicly disclosing a vulnerability because they need an opportunity to investigate the issue and develop a solution. If a vulnerability is announced before a security update is available, attackers may take advantage of it before customers have a way to protect themselves. Vendors also need time to test their updates to make sure that fixing one problem does not create another.

### What is a reasonable amount of time?

In my opinion, a reasonable amount of time would generally be between 30 and 90 days, depending on the severity and complexity of the vulnerability. Critical vulnerabilities should be addressed more quickly because they could cause significant damage to organizations and their customers. Less severe vulnerabilities may allow vendors more time to develop and test a solution.

### Should a researcher publicly disclose a vulnerability without the vendor's permission?

I believe security researchers should first attempt to communicate privately with the vendor and provide a reasonable amount of time to address the vulnerability. However, if the vendor ignores the issue or refuses to take action, I think the researcher should consider coordinated public disclosure.

The researcher should notify the vendor before releasing the information and consider working with a trusted cybersecurity organization. Public disclosure should focus on informing users about the risk and how they can protect themselves rather than providing unnecessary details that could help attackers.

### Responsible and Coordinated Vulnerability Disclosure

Responsible vulnerability disclosure involves security researchers privately reporting vulnerabilities to vendors and working with them to address the issue before making the information public.

Coordinated vulnerability disclosure is important because it allows researchers, vendors, and other organizations to communicate and work together to reduce security risks.

I believe this approach benefits both businesses and customers because it gives vendors an opportunity to fix vulnerabilities while also ensuring that customers are eventually informed about potential risks.

### Bug Bounty Programs

Bug bounty programs encourage security researchers to identify and responsibly report vulnerabilities in an organization's systems. Researchers may receive financial rewards or recognition for discovering valid security weaknesses while following the organization's testing rules.

I think bug bounty programs are beneficial because they encourage ethical hacking and give organizations an opportunity to identify vulnerabilities before malicious attackers discover them. They can also help businesses improve their security without relying entirely on their internal security teams.

### Overall Viewpoint

Overall, I believe vulnerability disclosure should focus on protecting users rather than protecting a company's reputation. Vendors should take responsibility for addressing security weaknesses, and researchers should follow ethical practices when reporting them. Communication between both parties is important because releasing information too early or waiting too long can put customers and organizations at risk.

### Sources

- [OWASP Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html)
- [Microsoft Coordinated Vulnerability Disclosure](https://www.microsoft.com/en-us/msrc/cvd)

---

## Task 5: OWASP Top 10 Vulnerabilities

### What is OWASP?

OWASP stands for the Open Worldwide Application Security Project. It is a nonprofit organization that provides resources, tools, and information to help individuals and organizations improve software and application security.

### What is the purpose of the OWASP Top 10?

The OWASP Top 10 identifies ten major categories of security risks affecting web applications. Its purpose is to educate developers, businesses, and cybersecurity professionals about important security weaknesses and encourage them to develop more secure applications.

### OWASP Top 10 (2025)

| Rank | Security Risk | Description |
|---|---|---|
| A01 | Broken Access Control | Users can access information or functions that they should not have permission to access. |
| A02 | Security Misconfiguration | Applications or systems contain incorrect or insecure security settings. |
| A03 | Software Supply Chain Failures | Security weaknesses are introduced through software dependencies, third-party components, or development processes. |
| A04 | Cryptographic Failures | Sensitive information is exposed because of missing or ineffective encryption. |
| A05 | Injection | Untrusted input is incorrectly interpreted as commands or instructions. |
| A06 | Insecure Design | Security weaknesses exist because protection was not properly considered during application design. |
| A07 | Authentication Failures | Weaknesses in login or identity verification allow unauthorized access. |
| A08 | Software or Data Integrity Failures | Software or data is trusted without properly verifying that it has not been altered. |
| A09 | Security Logging and Alerting Failures | Suspicious activity is not properly recorded, detected, or reported. |
| A10 | Mishandling of Exceptional Conditions | Applications fail to securely handle unexpected errors or unusual situations. |

### Why is the OWASP Top 10 important for web application developers and security professionals?

In my opinion, the OWASP Top 10 is important because it helps developers understand security risks before creating and releasing web applications. Developers can use it as a guide to identify weaknesses in their code and make better decisions regarding authentication, encryption, and access control.

For cybersecurity professionals, the OWASP Top 10 provides a starting point for evaluating applications and identifying areas that require additional security testing. It also helps organizations prioritize vulnerabilities that could have serious consequences for their customers and business operations.

### Connection to My Fitness Center Project

The OWASP Top 10 is relevant to my fitness center project because the business relies on systems that store membership information, process payments, and manage access to the facility.

For example:

- **Broken Access Control:** A member should not be able to access another member's personal information or employee-only functions.
- **Cryptographic Failures:** Membership and payment information should be encrypted to protect sensitive data.
- **Authentication Failures:** Employees should use strong passwords and multifactor authentication when available.
- **Security Misconfiguration:** The staff and guest networks should be properly separated, and administrative access should be restricted.
- **Security Logging and Alerting Failures:** Suspicious login attempts and unauthorized access should be recorded and reported.

By understanding these risks, the fitness center can make better security decisions and reduce the likelihood of unauthorized access, data breaches, and interruptions to daily operations.

### Overall Viewpoint

I believe the OWASP Top 10 is a useful resource because it makes application security easier to understand and provides organizations with a starting point for improving their security practices. Although following the OWASP Top 10 does not guarantee that an application will be completely secure, it can help developers and cybersecurity professionals prevent many common security problems.

### Sources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Top 10: 2025 Edition](https://top10.owasp.org/)

---

## Conclusion

This tutorial helped me understand how cybersecurity vulnerabilities and different threat sources can affect an organization's network. By applying the CIA Triad to my fitness center project, I was able to identify important assets and determine why they need protection.

Researching CVEs also helped me understand how vulnerabilities are classified based on their severity and potential impact. Additionally, learning about responsible vulnerability disclosure and the OWASP Top 10 demonstrated the importance of identifying and addressing security weaknesses before they cause serious problems.

