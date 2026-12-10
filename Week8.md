
# Tutorial 8: Attacks and Vulnerabilities

## Task 1: CIA Protections

For my project, I am designing a network for a fitness center. The fitness center has several devices and systems that need to be protected to keep members' information safe and allow the business to operate properly.

### Asset 1: Local Membership Server

- **Confidentiality:** Members' names, contact information, and membership records should only be accessible to authorized employees.
- **Integrity:** Membership records and class bookings should not be changed or deleted without permission.
- **Availability:** Employees need to access this information throughout the day to manage memberships and class bookings.

### Asset 2: Reception Computers

- **Confidentiality:** Members and other unauthorized individuals should not have access to information stored on the computers.
- **Integrity:** Information entered by employees should remain accurate.
- **Availability:** Employees need the computers to check in members, register new customers, and complete their daily tasks.

### Asset 3: Security Cameras

- **Confidentiality:** Only authorized employees should be able to view the camera footage.
- **Integrity:** Camera footage should not be edited or deleted without permission.
- **Availability:** If the cameras stop working, there may not be any footage available if a crime or accident occurs.

### Asset 4: Network Video Recorder (NVR)

- **Confidentiality:** Recorded footage should be kept private.
- **Integrity:** Recordings should not be altered because they may be needed as evidence.
- **Availability:** Employees should be able to access previous recordings when needed.

### Asset 5: Keycard Entry System

- **Confidentiality:** Members' keycard information should be protected.
- **Integrity:** Unauthorized individuals should not be able to change membership access permissions.
- **Availability:** The system needs to work so members can enter the fitness center.

### Asset 6: Staff Wi-Fi

- **Confidentiality:** Guests should not be able to access private information shared through the staff network.
- **Integrity:** Unauthorized users should not be able to change network settings.
- **Availability:** Employees need internet access to complete their daily tasks.

### Asset 7: Guest Wi-Fi

- **Confidentiality:** The guest network should be separate from the staff network to protect private business information.
- **Integrity:** Guests should not be able to change the network settings.
- **Availability:** Members should be able to connect to the internet while using the fitness center.

### Asset 8: Cloud Payment System

- **Confidentiality:** Customers' payment information should be kept private.
- **Integrity:** Payment amounts should not be changed because this could result in incorrect charges.
- **Availability:** Employees need access to the payment system to process membership fees and purchases.

### Asset 9: Router and Firewall

- **Confidentiality:** Administrative passwords and network settings should be protected.
- **Integrity:** Unauthorized individuals should not be able to change firewall rules.
- **Availability:** If the router or firewall stops working, the fitness center could lose internet access or network protection.

### Asset 10: Network Switch

- **Confidentiality:** Only authorized individuals should have administrative access.
- **Integrity:** VLAN settings should not be changed without permission.
- **Availability:** The switch needs to work because it connects the different devices throughout the fitness center.

### Asset 11: Backup Storage

- **Confidentiality:** Backup files may contain private membership information that needs to be protected.
- **Integrity:** Backup files should not be changed or damaged.
- **Availability:** Employees need to be able to recover information if the original files are lost.

---

## Task 2: Threat Sources and Motivation

### Threat Source 1: Cybercriminal

- **Motivation:** To steal members' personal or financial information for money. They may also try to hold the fitness center's data for ransom.

### Threat Source 2: Unhappy Employee

- **Motivation:** To get revenge on the fitness center by deleting information, changing records, or disrupting the network.

### Threat Source 3: Gym Member

- **Motivation:** To gain access to the fitness center without paying or to change their membership status without permission.

### Threat Source 4: Neighbor

- **Motivation:** To connect to the fitness center's Wi-Fi for free without being a member.

### Threat Source 5: Competitor

- **Motivation:** To gain access to customer information, membership prices, or other private business information that could benefit their own business.

### Threat Source 6: Inexperienced Hacker

- **Motivation:** To test their hacking skills or see if they can gain access to the network out of curiosity.

### Threat Source 7: Former Employee

- **Motivation:** To access private information or cause problems for the business, especially if their employee account was never disabled.

### Threat Source 8: Physical Intruder

- **Motivation:** To steal equipment or gain access to restricted areas of the fitness center.

---

## Task 3: Explore Vulnerabilities

For this task, I selected three vulnerabilities from the National Vulnerability Database (NVD). Each vulnerability has a different severity level: Critical, High, and Medium.

### Vulnerability 1: Critical

- **CVE ID:** CVE-2026-76486
- **Date Published:** October 7, 2026
- **CVSS Version:** 3.1
- **CVSS Score:** 9.8
- **Severity:** Critical
- **Company:** Cisco Systems, Inc.
- **Product:** Cisco NX-OS Software
- **CWE ID:** CWE-121
- **CWE Name:** Stack-based Buffer Overflow

#### CVE Description

A weakness in a network monitoring feature of Cisco NX-OS could allow an attacker to gain control of an affected device or cause it to stop working.

#### Impact on the CIA Triad

| Protection | Impact |
|---|---|
| Confidentiality | High |
| Integrity | High |
| Availability | High |

#### Product Description

Cisco NX-OS is an operating system used on Cisco networking equipment, including network switches. It helps manage communication between devices on a network.

#### Simple Explanation

From my understanding, this vulnerability happens because the software does not properly check certain incoming data. This can cause problems with the device's memory and potentially allow an attacker to control the device.

This could be a serious issue for a business because if its networking equipment stops working, employees may lose access to important systems.

#### Detection and Mitigation

- Check whether the device is running an affected software version.
- Install the recommended security updates from Cisco.
- Monitor the device for unusual activity or unexpected crashes.
- Limit unnecessary access to networking equipment.

#### Sources

- [NIST NVD - CVE-2026-76486](https://nvd.nist.gov/vuln/detail/CVE-2026-76486)
- [CWE-121](https://cwe.mitre.org/data/definitions/121.html)
- [Cisco Security Advisory](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-ngoam-rce-LWKQ4BU)

---

### Vulnerability 2: High

- **CVE ID:** CVE-2026-10026
- **Date Published:** October 2, 2026
- **CVSS Version:** 3.1
- **CVSS Score:** 7.2
- **Severity:** High
- **Vendor:** CTX
- **Product:** CTX Feed Pro
- **Affected Versions:** 7.6.12 and earlier
- **CWE ID:** CWE-94
- **CWE Name:** Improper Control of Generation of Code (Code Injection)

#### CVE Description

The CTX Feed Pro WordPress plugin has a code injection vulnerability that could allow someone with administrator access to run unauthorized code on the server.

#### Impact on the CIA Triad

| Protection | Impact |
|---|---|
| Confidentiality | High |
| Integrity | High |
| Availability | High |

#### Product Description

CTX Feed Pro is a WordPress plugin that helps online businesses organize and share product information with different shopping and marketing platforms.

#### Simple Explanation

The plugin does not properly check some of the information entered into its settings. Someone with administrator access could take advantage of this weakness to run harmful code.

This could put information stored on the website at risk or cause problems with how the website operates.

#### Detection and Mitigation

- Check which version of the plugin is installed.
- Update the plugin to a version that fixes the vulnerability when available.
- Remove or disable the plugin if a fix is not available.
- Limit the number of users with administrator access.
- Monitor the website for unusual activity.

#### Sources

- [NIST NVD - CVE-2026-10026](https://nvd.nist.gov/vuln/detail/CVE-2026-10026)
- [CWE-94](https://cwe.mitre.org/data/definitions/94.html)

---

### Vulnerability 3: Medium

- **CVE ID:** CVE-2026-92826
- **Date Published:** October 3, 2026
- **CVSS Version:** 3.1
- **CVSS Score:** 6.1
- **Severity:** Medium
- **Vendor:** nosilver4u
- **Product:** EWWW Image Optimizer
- **Affected Versions:** 8.7.7 and earlier
- **CWE ID:** CWE-79
- **CWE Name:** Improper Neutralization of Input During Web Page Generation (Cross-site Scripting)

#### CVE Description

The EWWW Image Optimizer plugin for WordPress has a reflected cross-site scripting vulnerability that could allow harmful scripts to run in a user's browser under certain conditions.

#### Impact on the CIA Triad

| Protection | Impact |
|---|---|
| Confidentiality | Low |
| Integrity | Low |
| Availability | None |

#### Product Description

EWWW Image Optimizer is a WordPress plugin that reduces the size of images to help websites load faster.

#### Simple Explanation

The plugin does not properly check some of the information it receives. An attacker could potentially trick someone into clicking a harmful link, which could cause an unwanted script to run in their browser.

Although this vulnerability has a lower severity score than the other two, it could still put users' information at risk.

#### Detection and Mitigation

- Check whether the website uses an affected version of the plugin.
- Install a security update when available.
- Disable the plugin if a fix is not available.
- Monitor the website for suspicious activity.
- Avoid clicking suspicious links.

#### Sources

- [NIST NVD - CVE-2026-92826](https://nvd.nist.gov/vuln/detail/CVE-2026-92826)
- [CWE-79](https://cwe.mitre.org/data/definitions/79.html)

### Vulnerability Comparison

| CVE ID | CVSS Score | Severity |
|---|---|---|
| CVE-2026-76486 | 9.8 | Critical |
| CVE-2026-10026 | 7.2 | High |
| CVE-2026-92826 | 6.1 | Medium |

After looking at these three vulnerabilities, I noticed that not all vulnerabilities affect the CIA Triad in the same way. Some can affect all three protections, while others may only affect confidentiality or integrity. Even though a vulnerability may have a lower severity score, I still think it is important for businesses to address it.

---

## Task 4: Vulnerability Disclosures

I think one of the main reasons a vendor might wait before making a vulnerability public is because they need time to figure out how to fix it. If they immediately announce the vulnerability without having a solution, attackers may take advantage of it before customers have a chance to protect themselves. The vendor also needs time to test the solution and make sure it does not cause additional problems.

In my opinion, a reasonable amount of time would be between 30 and 90 days, depending on how serious the vulnerability is. If the vulnerability is critical or is already being used by attackers, I think the company should respond much sooner.

If a vendor refuses to fix a vulnerability or ignores the researcher, I believe the researcher should have the option to make the information public. However, they should first give the company a warning and try to work with a cybersecurity organization. I do not think it would be responsible to immediately release information that could help someone attack the company's customers.

I also think bug bounty programs are a good idea because they encourage people to report vulnerabilities instead of using them for harmful purposes. These programs allow researchers to receive money or recognition for finding security issues while helping companies improve their security.

Overall, I think companies and researchers should work together because their main priority should be protecting the people who use the product.

### Sources

- [OWASP Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html)
- [Microsoft Coordinated Vulnerability Disclosure](https://www.microsoft.com/en-us/msrc/cvd)

---

## Task 5: OWASP Top 10 Vulnerabilities

OWASP stands for the Open Worldwide Application Security Project. The purpose of the OWASP Top 10 is to bring awareness to ten major security risks found in web applications.

### OWASP Top 10 (2025)

| Rank | Vulnerability Category | Description |
|---|---|---|
| A01 | Broken Access Control | Users can access information they should not have permission to see. |
| A02 | Security Misconfiguration | A system or application has insecure settings. |
| A03 | Software Supply Chain Failures | Security issues come from software components or the development process. |
| A04 | Cryptographic Failures | Sensitive information is not properly protected by encryption. |
| A05 | Injection | Harmful input is incorrectly processed by an application. |
| A06 | Insecure Design | Security was not properly considered when designing an application. |
| A07 | Authentication Failures | Weak login systems allow unauthorized access. |
| A08 | Software or Data Integrity Failures | Software or data is trusted without checking whether it has been changed. |
| A09 | Security Logging and Alerting Failures | Suspicious activity is not properly recorded or reported. |
| A10 | Mishandling of Exceptional Conditions | An application does not safely handle unexpected errors or situations. |

### Why is the OWASP Top 10 Important?

I think the OWASP Top 10 is important because it gives developers an idea of what security problems they should look out for when creating a web application. Instead of waiting until something goes wrong, developers can use this list to consider security throughout the development process.

It is also helpful for cybersecurity professionals because it gives them a starting point when testing applications for vulnerabilities. While the list does not cover every possible security issue, it helps professionals understand which risks they should pay attention to.

For my fitness center project, broken access control, authentication failures, and cryptographic failures stood out to me the most. If the fitness center had a website where members could view their accounts, it would be important to make sure that members could not access each other's information. It would also be important to protect their login and payment information.

Overall, I think the OWASP Top 10 is a helpful resource for both developers and cybersecurity professionals because it can help prevent security problems before they become more serious.

### Sources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Top 10: 2025 Edition](https://top10.owasp.org/)


