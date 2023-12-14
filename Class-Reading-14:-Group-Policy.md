# Readings: Group Policy

Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

**Reading**

[What is Group Policy and What Role Does It Play in Data Security]

(https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)

**_What role does Group Policy play in Windows Active Directory?_**
- Group Policy acts as a centralized management system for configurations of users and computers within in a network. Allows admins to enforce specific settings, configs, and security polices within a network (devices and users).

**_Name and describe different ways GPOs can benefit security._**
* Password Policy: GPOs can be used to set password length, complexity, and various other requirements to prevent brute force attacks within a network.  

* Systems Management: Instead of configuring each new user and computer individually, you can save a lot of time by using a standard, universal configured environment with GPOs.

* Health Checking: GPOs can deploy software updates/system patches to keep your network environment "healthy" by being up to date against the latest security threats.

**_How can the acronym “LSDOU” help you figure out which policies are in effect?_**
* **Local**: the local computer policy is first to be processed
* **Site** and **Domain**: site level to domain AD (Active Directory) polices are next to processed
* **Organizational Units**: the last policies to be processed

If there are conflicting policies in this system (LSDOU), the last applied policies are instituted (or "win out" as the article says).


**Videos**

[Wireless Standards](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)

[Wireless Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)

[Wireless Encryption](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-encryption-n10-008/)

## Things I want to learn more about:

How can I apply this idea to my own network within my house? 