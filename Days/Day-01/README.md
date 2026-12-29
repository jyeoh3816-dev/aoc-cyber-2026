# Day 01 — Who's Home?

**Event:** Advent of Cyber 2026  
**Platform:** TryHackMe  
**Challenge:** Who's Home?  
**Day:** 01  
**Category:** Windows Security  
**Focus:** Windows User Account Investigation

---

## 1. Challenge Overview

Day 01 of Advent of Cyber 2026 introduced the fundamentals of Windows operating system security through a practical user account investigation challenge.

The challenge, titled **"Who's Home?"**, focused on investigating Windows user accounts, examining account-related security activities and identifying potentially suspicious accounts.

During this exercise, I explored how Windows manages local user accounts and how security logs can provide useful information when investigating account activity.

I also gained practical experience investigating user accounts, reviewing Windows Event Viewer and taking defensive action by disabling a suspicious account.

This challenge provided an introduction to Windows security administration, account management and basic security investigation techniques.

## 2. Learning Objectives

The main learning objectives of this challenge were:

- Understand the fundamentals of Windows operating systems.
- Explore local Windows user account management.
- Understand the differences between standard user and administrator accounts.
- Understand the importance of user privileges and access control.
- Investigate local user accounts.
- Navigate Windows Event Viewer.
- Examine Windows Security Logs for account-related activities.
- Recognise potentially suspicious account activity.
- Understand the importance of disabling unauthorised or suspicious accounts.

## 3. Technical Concepts

### 3.1 Operating Systems

An Operating System (OS) is system software responsible for managing computer hardware, software resources and system operations.

It provides an interface between users, applications and the underlying hardware.

Examples include:

- Microsoft Windows
- Linux
- macOS

Understanding operating systems is important in cybersecurity because security investigations frequently involve examining system configurations, user permissions and operating system activities.

### 3.2 Windows User Accounts

Windows user accounts allow individuals to authenticate themselves and access system resources according to their assigned permissions.

User accounts help administrators manage access, maintain accountability and control which resources users can access.

Investigating user accounts can help identify unfamiliar accounts or accounts with potentially excessive privileges.

### 3.3 Standard User vs Administrator

**Standard User**

- Can use applications and access permitted resources.
- Has limited system configuration privileges.
- Cannot normally perform administrative operations without additional authorisation.

**Administrator**

- Can perform administrative operations.
- Can manage user accounts and groups.
- Can modify system-wide configurations.
- Can install software and perform privileged system changes.

The principle of least privilege recommends providing users with only the permissions necessary to perform their responsibilities.

### 3.4 Windows User Groups

Windows user groups allow administrators to manage permissions and privileges for multiple accounts collectively.

For example, membership in the local Administrators group grants elevated administrative privileges.

Reviewing group membership is important when investigating accounts that may have unnecessary or suspicious privileges.

### 3.5 Windows Event Logs

Windows Event Logs record activities and events occurring within an operating system.

The Security log is particularly useful for investigating authentication activities, account management and other security-related events.

Security administrators can use these records to investigate unusual activity and understand what happened within a system.

## 4. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Windows | Operating system environment used for the investigation |
| Windows User Account Management | Investigating local user accounts |
| Windows Event Viewer | Reviewing system and security events |
| Windows Security Logs | Examining account-related security activities |

### Relevant Windows Security Event IDs

Two useful event identifiers associated with account investigations are:

**Event ID 4720 — A user account was created**

Records the creation of a user account. This can help security investigators identify unexpected account creation.

**Event ID 4624 — An account was successfully logged on**

Records successful logon activity. Investigators can examine the event details to understand account authentication activity.

These event identifiers are useful references when conducting Windows security investigations.

## 5. Investigation Methodology

During this challenge, I performed a practical investigation involving Windows user accounts and security logs.

My investigation included the following activities:

1. **Account Investigation**

   Examined the available local Windows user accounts to understand the accounts present within the system.

2. **Account Assessment**

   Investigated account information to identify potentially suspicious accounts requiring further attention.

3. **Security Log Investigation**

   Used Windows Event Viewer to examine Security Logs and understand account-related activities recorded by the operating system.

4. **Suspicious Account Identification**

   Identified a suspicious user account during the investigation.

5. **Defensive Action**

   Disabled the suspicious account as part of the challenge's investigation process.

This exercise demonstrated how reviewing user accounts and security logs can support basic defensive security investigations.

## 6. Technical Findings and Analysis

### 6.1 Local User Account Investigation

Investigating local Windows user accounts is an important part of system security administration.

Unfamiliar accounts, unexpected account privileges or accounts without a legitimate purpose may require further investigation.

Through this exercise, I gained practical experience examining local user accounts and identifying an account that required attention.

### 6.2 Windows Event Viewer and Security Logs

Windows Event Viewer provides a centralised interface for examining recorded operating system events.

I used Event Viewer to investigate Security Logs and understand how Windows records account-related activities.

Security log analysis is useful for identifying unusual authentication patterns and investigating potentially unauthorised account activity.

### 6.3 Suspicious Account Identification and Disabling

One of the key practical activities in this challenge was identifying a suspicious account and disabling it.

Disabling an account prevents it from being used for normal authentication while preserving the account information for administrative review.

This is an important defensive security measure when dealing with accounts suspected of being unauthorised or compromised.

However, in a real-world environment, account disabling should follow the organisation's incident response procedures and be supported by appropriate investigation and authorisation.

## 7. Challenges Encountered

One of the important learning areas was understanding how Windows user account management and security logging work together.

Investigating an account requires more than simply identifying an unfamiliar username. Its account information, privileges and associated activities should also be considered.

Another important aspect was understanding how Windows Event Viewer can provide useful information for investigating account-related activities.

This challenge helped me become more familiar with the relationship between Windows account management and defensive security investigation.

## 8. Key Takeaways

Through Day 01 of Advent of Cyber 2026, I strengthened my understanding of:

- Windows operating system fundamentals.
- Local user account investigation.
- Standard user and administrator privileges.
- Windows account management.
- Windows Event Viewer.
- Security log investigation.
- Identification of suspicious user accounts.
- Disabling suspicious accounts as a defensive measure.

Most importantly, I gained hands-on experience investigating Windows user accounts, examining Security Logs and taking action against a suspicious account.

## 9. Real-World Cybersecurity Applications

The knowledge gained from this challenge is relevant to several cybersecurity disciplines.

**Security Operations Centre (SOC)**

Security analysts monitor account-related events and investigate potentially suspicious authentication activities.

**Incident Response**

Disabling a suspected compromised account can help contain potential unauthorised access while further investigation takes place.

**Windows System Administration**

System administrators manage user accounts, review group memberships and enforce appropriate access permissions.

**Defensive Security**

Monitoring account creation and login activities helps organisations identify potential security issues and maintain better control over their systems.

## 10. Personal Reflection

Completing Day 01 helped me understand the importance of Windows user account management in maintaining system security.

Before this exercise, I understood that user accounts were used to control access to a computer system. However, this challenge gave me practical exposure to investigating accounts, examining Windows Security Logs and disabling a suspicious account.

One important lesson I gained was that account management is not simply about creating and maintaining user accounts. It is also about monitoring account activity, identifying potential risks and taking appropriate defensive action.

This experience strengthened my interest in Windows security, security monitoring and incident investigation.

## 11. References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Microsoft Learn — Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-user-accounts)
- [Microsoft Learn — Windows Event Viewer](https://learn.microsoft.com/en-us/shows/inside/event-viewer)

---

**Day 01 Completed — Advent of Cyber 2026**

*24 Days. Continuous Learning. Practical Cybersecurity.*

