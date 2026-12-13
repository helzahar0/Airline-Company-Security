# SkyHorizon Airlines: Cybersecurity Basics Project

A lab-based cybersecurity assessment of a fictional regional airline. The project covers the company and its departments, asset inventory and criticality, threat and risk assessment, two practical attacks with mitigations, and an Active Directory environment with policies and access control.

> **Safety note:** all practical work was done in isolated virtual machines owned by the team, using test accounts and dummy data only. No real systems, networks, or real credentials were used or are included in this repository.

## 1. The Organization

| Item | Details |
| :--- | :--- |
| Name | SkyHorizon Airlines |
| Industry | Commercial aviation and air travel |
| Size | About 150 employees, headquartered in Cairo, Egypt |
| Domain | `skyhorizon.local` |
| Scope | Corporate IT only (aircraft avionics and OT are out of scope) |

**Departments (6):** Executive Management, IT & Cybersecurity, Booking & Customer Service, Human Resources (HR), Finance & Accounting, Flight Operations & Ground Staff.

## 2. Repository Structure

| Folder | Contents |
| :--- | :--- |
| [`Company_Profile_and_Org_Chart/`](Company_Profile_and_Org_Chart) | Company profile, departments, organization chart |
| [`Asset_Inventory_and_Criticality/`](Asset_Inventory_and_Criticality) | Asset inventory (21 assets) and criticality matrix |
| [`Risk_Assessment_and_Mitigation/`](Risk_Assessment_and_Mitigation) | Threat analysis, risk register (8 risks), mitigation matrix |
| [`Phishing_Simulation/`](Phishing_Simulation) | Attack 1: SEToolkit phishing report and mitigation |
| [`Unauthorized_Access_Simulation/`](Unauthorized_Access_Simulation) | Attack 2: unauthorized access to shared folders, mitigation, evidence |
| [`05_Active_Directory/`](05_Active_Directory) | Domain setup, OU structure, users and groups, GPOs, access control |

## 3. How the Parts Connect

Every part uses the same identifiers, so any finding can be traced from asset to risk to attack to mitigation:

```
Asset (AST-xxx)  ->  Risk (RSK-xx)  ->  Attack  ->  Mitigation (MIT-xx)
```

| Risk | Threat | Practical work |
| :--- | :--- | :--- |
| `RSK-01` (Critical) | Phishing and credential harvesting | Attack 1: `Phishing_Simulation/` |
| `RSK-02` (Critical) | Unauthorized internal access to shared folders | Attack 2: `Unauthorized_Access_Simulation/` |
| `RSK-03` (Critical) | Brute force and password spraying | Account lockout GPO in `05_Active_Directory/` |

## 4. Summary by Part

### 4.1 Assets and risk
- 21 assets (`AST-001` to `AST-021`), each linked to a department and classified Critical, High, Medium, or Low.
- 8 risks (`RSK-01` to `RSK-08`) scored with a 5x5 Likelihood x Impact matrix, each with a mitigation (`MIT-01` to `MIT-08`).

### 4.2 Attack 1: SEToolkit phishing
A simulated credential-harvesting phishing campaign against the Booking & Customer Service department, run from Kali Linux in the isolated lab. The mitigation document describes defense in depth: multi-factor authentication, email authentication (SPF, DKIM, DMARC), account lockout, and awareness training.

### 4.3 Attack 2: Unauthorized access to shared folders
**Problem:** with broad share and NTFS permissions, a Booking user (`booking.user1`) could read, and write to, HR and Finance folders, from both a Windows 10 client and a Kali machine.

**Fix:** removed `Everyone`, `Authenticated Users` and inherited `Users` entries, disabled inheritance, and granted access only to department groups (RBAC and least privilege).

**Result:**

| Test (`booking.user1`) | Before | After |
| :--- | :---: | :---: |
| List and read HR files | Allowed | Denied |
| Write to HR folder | Allowed | Denied |
| List Finance folder | Allowed | Denied |
| Own Booking folder | Allowed | Allowed |

A positive test confirmed that `hr.user1` still opens the HR folder and is denied the Booking folder. Details, commands, screenshots, and an open observation about share-level behavior are in the [attack report](Unauthorized_Access_Simulation/Attack_Report.md) and [mitigation](Unauthorized_Access_Simulation/Mitigation.md).

### 4.4 Active Directory
- Domain `skyhorizon.local`, root OU `SkyHorizon_Organization`, six department OUs (each with `Users` and `Computers`) and a `Security_Groups` OU.
- Sample users, global security groups (`GG_*`), and departmental folders under `C:\SkyHorizon_Shared`.
- Three GPOs: screen lock, account lockout (5 attempts, 15-minute lockout), and Windows Firewall.
- Documents: [`AD_Setup.md`](05_Active_Directory/AD_Setup.md), [`OU_Structure.md`](05_Active_Directory/OU_Structure.md), [`Users & Groups.md`](<05_Active_Directory/Users & Groups.md>), [`GPO_Policies.md`](05_Active_Directory/GPO_Policies.md), [`Access_Control.md`](05_Active_Directory/Access_Control.md).
- Validation: [`Security_Validation.md`](05_Active_Directory/Security_Validation.md) records the tests and corrections. The account lockout policy was not effective because of GPO link order and was corrected; departmental folders were readable by other departments and were restricted to their department groups; swapped group memberships were fixed.

## 5. Requirements Coverage

| # | Requirement | Where |
| :--- | :--- | :--- |
| 1 | Select an organization | `Company_Profile_and_Org_Chart/` |
| 2 | Identify departments | `Company_Profile_and_Org_Chart/` |
| 3 | Identify assets | `Asset_Inventory_and_Criticality/` |
| 4 | Link each asset to a department | `Asset_Inventory_and_Criticality/` |
| 5 | Classify criticality | `Asset_Inventory_and_Criticality/` |
| 6 | Identify possible attacks | `Risk_Assessment_and_Mitigation/` |
| 7 | At least two attacks, one with SEToolkit | `Phishing_Simulation/`, `Unauthorized_Access_Simulation/` |
| 8 | Mitigation strategies | `Risk_Assessment_and_Mitigation/`, and the mitigation file of each attack |
| 9 | Use Active Directory | `05_Active_Directory/` |

## 6. Lab Environment

| Component | Used for |
| :--- | :--- |
| Windows Server | Domain Controller (AD) and file server |
| Windows 10 | Employee workstation (client-side tests) |
| Kali Linux | Attacker machine (SEToolkit and `smbclient` tests) |
| VMware Workstation / VirtualBox | Virtualization |

## 7. Limitations

- The labs are small (a few sample users, dummy data) and do not represent a production airline.
- Attack 2 was tested with local accounts and groups on a file server; the equivalent AD groups (`GG_*`) are documented in `05_Active_Directory/`.
- The lockout policy and the departmental folder permissions were tested and corrected as described in `05_Active_Directory/Security_Validation.md`; the screen lock and firewall GPOs are configured but were not tested on a client.
- The Active Directory tests were run from the Domain Controller, not from a domain-joined client computer.
- Several mitigations (for example MFA, WAF, EDR, BitLocker) are recommendations in the mitigation matrix and were not implemented in the lab.
- In Attack 2, the connection to a share was still accepted for a user outside the share-level permissions, while file access was blocked by NTFS; the cause is recorded as an open observation.

## 8. Team

| Member | Work package |
| :---: | :--- |
| Person 1 | Organization design |
| Person 2 | Asset inventory and criticality |
| Person 3 | Threat and risk assessment |
| Person 4 | Attack 1: SEToolkit phishing |
| Person 5 | Attack 2: unauthorized access to shared folders |
| Person 6 | Active Directory core setup |
| Person 7 | Active Directory policies, permissions, and validation |
