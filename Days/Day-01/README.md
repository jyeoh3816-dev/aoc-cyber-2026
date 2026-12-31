# Day 01 — Who's Home?

**Programme:** TryHackMe Advent of Cyber 2026  
**Domain:** Windows Security  
**Technical Focus:** User Account Auditing, Security Event Analysis and Account Management  
**Completion Status:** Completed

---

## 1. Executive Summary

Completed a Windows security investigation exercise focused on local user account security and authentication monitoring.

The exercise covered Windows account administration, Security Event Log analysis and defensive account management. It provided practical exposure to identifying potentially suspicious account activity and understanding the role of account containment in Windows security operations.

## 2. Technical Environment and Tools

| Tool / Component | Application |
|---|---|
| Windows-based workstation | Investigation environment |
| Local Users and Groups | Local account and group administration |
| Windows Event Viewer | Security event log examination |
| Windows Security Log | Account and authentication activity monitoring |

## 3. Relevant Security Event IDs

| Event ID | Description | Security Relevance |
|---|---|---|
| 4720 | A user account was created | Supports investigation of unexpected account creation. |
| 4624 | An account was successfully logged on | Supports analysis of successful authentication activity. |

## 4. Technical Scope

The exercise covered the following areas:

**4.1 Local Account Security**
- Local user account enumeration.
- Review of privileged group membership.
- Understanding local account properties and access controls.

**4.2 Security Event Log Analysis**
- Examination of Windows Security audit records.
- Interpretation of account creation events.
- Analysis of successful logon activity.
- Understanding the importance of correlating events with contextual information.

**4.3 Defensive Account Management**
- Understanding suspicious account activity.
- Reviewing local account administration procedures.
- Applying account disablement as a defensive containment measure.

## 5. Skills and Competencies Developed

| Technical Area | Competency |
|---|---|
| Windows Administration | Local user and group management |
| Security Monitoring | Windows Security Event Log analysis |
| Event Analysis | Interpretation of Event IDs 4720 and 4624 |
| Access Control | Understanding privileged account membership |
| Incident Response | Basic account containment concepts |

## 6. Key Technical Takeaways

1. **Account Visibility:** Regular auditing of local accounts and privileged groups supports the identification of potentially unauthorised accounts.
2. **Authentication Monitoring:** Windows Security logs provide valuable records for investigating account creation and successful logon activity.
3. **Event Correlation:** Individual security events should be examined alongside relevant contextual information rather than interpreted in isolation.
4. **Access Containment:** Disabling an account can restrict further access while an investigation is conducted.

## 7. References and Technical Documentation

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Microsoft Learn — Audit User Account Management](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-user-account-management)
- [Microsoft Learn — Event ID 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)

---

**Programme:** Advent of Cyber 2026  
**Day:** 01 of 24  
**Status:** Successfully Completed

