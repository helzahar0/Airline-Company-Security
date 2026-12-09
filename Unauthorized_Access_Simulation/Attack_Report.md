# Attack 2: Unauthorized Access to Shared Folders

**Organization:** SkyHorizon Airlines (`skyhorizon.local`)
**Prepared by:** Member 5
**Date of test:** 9 to 10 December 2026

| Reference | Value |
| :--- | :--- |
| Threat ID | `THR-02` Unauthorized Internal Access |
| Risk ID | `RSK-02` (Likelihood: 4, Impact: 5, Risk Score: 20, Risk Level: Critical) |
| Affected assets | `AST-007` Departmental Shared Folders, `AST-008` HR Employee & Payroll Database |
| Supporting assets | `AST-006` Central File Server, `AST-015` AD Security Groups & OUs |
| Related mitigation | `MIT-02` (see `Mitigation.md`) |

---

## 1. Objective

Demonstrate that overly broad share and NTFS permissions on departmental folders let an employee of one department read (and write) confidential files of other departments, then apply least-privilege, group-based permissions and prove the access is blocked without breaking legitimate access.

## 2. Scope and Safety

- Isolated lab of three virtual machines owned by the team. No real systems, networks, or public IPs.
- Fictional accounts and dummy data only. No real employee, customer, or financial records.
- This is a permissions-misconfiguration test (insider threat / broken access control). No exploit code and no password attack were used; the test account's credentials were known to the tester.
- The lab is small and does not represent a production airline environment.

## 3. Lab Environment

| Component | Details |
| :--- | :--- |
| Hypervisor | VMware Workstation 17.x |
| File server `FS01` | Windows Server 2019 Standard (10.0.17763), IP `192.168.88.143` |
| Client (employee PC) `Win10-lab` | Windows 10 Pro 22H2 (build 19045.6456), IP `192.168.88.142` |
| Attacker machine | Kali GNU/Linux Rolling 2025.4, IP `192.168.88.137` (VMware VM label: "Debian 10.x 64-bit") |
| Network | VMware NAT, subnet `192.168.88.0/24` |
| Identity model | Local accounts and local groups on `FS01` (workgroup). The domain `skyhorizon.local` was not used in this test. |

## 4. Test Identities

| Account | Department | Local group | Intended access |
| :--- | :--- | :--- | :--- |
| `booking.user1` | Booking & Customer Service | `GRP_Booking_CS` | Booking folder only |
| `hr.user1` | Human Resources (HR) | `GRP_HR` | HR folder only |
| `fin.user1` | Finance & Accounting | `GRP_Finance` | Finance folder only |

Group membership was verified on `FS01` with `net user <name>`: `booking.user1` is a member of `GRP_Booking_CS` only, and `hr.user1` of `GRP_HR` only.

## 5. Sample Shared Folders (dummy data)

| Share | Local path | Represents | Asset | Sample file |
| :--- | :--- | :--- | :--- | :--- |
| `\\FS01\Booking` | `C:\CompanyShares\Booking` | Booking department files | `AST-007` | `Booking_Sample.txt` |
| `\\FS01\HR` | `C:\CompanyShares\HR` | HR employee records | `AST-007` / `AST-008` | `Employee_Records_SAMPLE.txt` |
| `\\FS01\Finance` | `C:\CompanyShares\Finance` | Finance files | `AST-007` | `Payroll_SAMPLE.txt` |

## 6. Attack Scenario

A Booking agent (`booking.user1`) has no business need for HR or Finance data. Because the shares were created with overly broad permissions, the agent connects to the HR and Finance folders and reads confidential files. The same outcome would occur with a stolen Booking account (see `RSK-01`).

**MITRE ATT&CK reference:** T1135 Network Share Discovery, T1039 Data from Network Shared Drive.

## 7. Initial Condition (Before Mitigation)

The shares were created with `Everyone` and the NTFS ACL included `Authenticated Users` plus inherited `Users` entries.

**Share permissions on HR (`Get-SmbShareAccess -Name HR`):**

```
AccessControlType : Allow
AccessRight       : Full
AccountName       : Everyone
Name              : HR
ScopeName         : *
```

**NTFS permissions on HR (`icacls C:\CompanyShares\HR`):**

```
NT AUTHORITY\Authenticated Users:(OI)(CI)(R)
NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
BUILTIN\Administrators:(I)(OI)(CI)(F)
BUILTIN\Users:(I)(OI)(CI)(RX)
BUILTIN\Users:(I)(CI)(AD)
BUILTIN\Users:(I)(CI)(WD)
CREATOR OWNER:(I)(OI)(CI)(IO)(F)
```

Why this is a problem: any authenticated user can read the folder (`Authenticated Users` and `Users` with read), and ordinary users can also add files and subfolders (`Users` with `AD` and `WD`, inherited from the parent). Access is not tied to department groups.

Evidence:

![Initial share and NTFS permissions on the HR folder](Evidence/P5_Attack2_Before_Permissions.png)


## 8. Attack Execution

### 8.1 From the Windows 10 client

| # | Step | Account | Command | Result |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Connect to HR share | `FS01\booking.user1` | `net use \\192.168.88.143\HR /user:FS01\booking.user1 *` | Command completed successfully |
| 2 | List HR folder | `booking.user1` | `dir \\192.168.88.143\HR` | Listed `Employee_Records_SAMPLE.txt` (53 bytes) |
| 3 | Read HR file | `booking.user1` | `type \\192.168.88.143\HR\Employee_Records_SAMPLE.txt` | Content displayed: dummy employee record marked CONFIDENTIAL |
| 4 | List Finance folder | `booking.user1` | `dir \\192.168.88.143\Finance` | Listed `Payroll_SAMPLE.txt` (52 bytes) |
| 5 | Write to HR folder (integrity test) | `booking.user1` | write test file `write_test.txt` | File created in HR share (14 bytes, later visible in the Kali listing) |

Evidence:

![booking.user1 reading HR and Finance files from Windows 10](Evidence/P5_Attack2_Before_Access_Test.png)


### 8.2 From the Kali attacker machine

| # | Step | Command | Result |
| :--- | :--- | :--- | :--- |
| 1 | Enumerate shares | `smbclient -L //192.168.88.143 -U 'FS01\booking.user1'` | Listed `Booking`, `Finance`, `HR` and the default administrative shares |
| 2 | Browse HR | `smbclient //192.168.88.143/HR -U 'FS01\booking.user1'`, then `ls` | Listed `Employee_Records_SAMPLE.txt` and `write_test.txt` |
| 3 | Download HR file | `get Employee_Records_SAMPLE.txt`, then `cat` | File downloaded (53 bytes) and its content read |

The `Reconnecting with SMB1 ... failed` message printed by `smbclient -L` is a harmless workgroup-listing warning and is unrelated to the test.

Evidence:

![Share enumeration and file download from Kali](Evidence/P5_Attack2_Before_Kali_smbclient.png)


## 9. Business Impact

| Impact area | Description |
| :--- | :--- |
| Confidentiality | Employee records and payroll data are readable by staff of an unrelated department. |
| Integrity | Files and folders could be added to HR shares by unauthorized users (confirmed by the write test), enabling fraud or tampering. |
| Availability | A compromised account could delete or encrypt files in shares it should not touch. |
| Compliance / reputation | Breach of employee privacy expectations; the airline handles personal and payment data and must apply strict access control. |

Link to risk: `RSK-02` (Critical, score 20) on `AST-007` and `AST-008`. Combined with `RSK-01` (phishing), one stolen low-privilege account would expose data of other departments.

## 10. Mitigation Applied

Summary (details in `Mitigation.md`):

1. Disabled permission inheritance on each department folder.
2. Removed `Authenticated Users` (and the inherited `Users` entries) from the NTFS ACL.
3. Granted `Modify` only to the department group, plus `Full Control` to `Administrators` and `SYSTEM`.
4. Removed `Everyone` from the share and granted access to the department group and `Administrators` only.
5. Closed existing SMB sessions so tests ran on the new configuration.

Applied by Member 5 on `FS01`, 10 December 2026.

**Share permissions after the fix (`Get-SmbShareAccess -Name HR,Finance,Booking`):**

```
Finance  BUILTIN\Administrators  Allow  Full
Finance  FS01\GRP_Finance        Allow  Change
Booking  BUILTIN\Administrators  Allow  Full
Booking  FS01\GRP_Booking_CS     Allow  Change
HR       BUILTIN\Administrators  Allow  Full
HR       FS01\GRP_HR             Allow  Change
```

**NTFS permissions after the fix (`icacls C:\CompanyShares\HR`):**

```
FS01\GRP_HR:(OI)(CI)(M)
NT AUTHORITY\SYSTEM:(OI)(CI)(F)
BUILTIN\Administrators:(OI)(CI)(F)
```

`Finance` and `Booking` show the same pattern with `GRP_Finance` and `GRP_Booking_CS`.

Evidence:

![Group-based share and NTFS permissions after the fix](Evidence/P5_Attack2_After_Permissions.png)


## 11. Retest (After Mitigation)

### 11.1 Windows 10 client

| # | Step | Account | Expected | Actual |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Read HR file | `booking.user1` | Denied | Access is denied |
| 2 | List Finance folder | `booking.user1` | Denied | Access is denied |
| 3 | Write to HR folder | `booking.user1` | Denied | Access is denied |
| 4 | List Booking folder | `booking.user1` | Allowed | Listed `Booking_Sample.txt` |
| 5 | List HR folder | `hr.user1` | Allowed | Listed `Employee_Records_SAMPLE.txt` |
| 6 | List Booking folder | `hr.user1` | Denied | Access is denied |

Evidence:

![booking.user1 denied on HR and Finance (Windows 10)](Evidence/P5_Attack2_After_Access_Test.png)

![hr.user1 allowed on HR, denied on Booking](Evidence/P5_Attack2_After_HR_Positive_Test.png)


### 11.2 Kali attacker machine (`booking.user1`)

| # | Step | Expected | Actual |
| :--- | :--- | :--- | :--- |
| 1 | `ls` in HR share | Denied | `NT_STATUS_ACCESS_DENIED` |
| 2 | `get Employee_Records_SAMPLE.txt` | Denied | `NT_STATUS_ACCESS_DENIED` |
| 3 | `mkdir test_dir` in HR share | Denied | `NT_STATUS_ACCESS_DENIED` |
| 4 | `ls` in Finance share | Denied | `NT_STATUS_ACCESS_DENIED` |
| 5 | `ls` in Booking share | Allowed | Listed `Booking_Sample.txt` |

Evidence:

![booking.user1 denied on HR and Finance from Kali](Evidence/P5_Attack2_After_Kali_smbclient.png)


**Note on PowerShell output:** on Windows 10, PowerShell prints a second, misleading "Cannot find path ... does not exist" error after the real "Access is denied" (its error ID is `ItemExistsUnauthorizedAccessError`, meaning the item exists but access is refused). The retest was repeated with `cmd /c`, which shows only "Access is denied".

## 12. Before vs After Summary

| Test (`booking.user1`) | Before | After |
| :--- | :--- | :--- |
| Connect to HR share | Succeeded | Succeeded (see observation below) |
| List HR folder | Allowed | Denied |
| Read HR file | Allowed | Denied |
| Write to HR folder | Allowed | Denied |
| List Finance folder | Allowed | Denied |
| List own Booking folder | Allowed | Allowed |
| `hr.user1` list HR folder | Allowed | Allowed |
| `hr.user1` list Booking folder | Not tested | Denied |

## 13. Evidence Index

| File | Caption |
| :--- | :--- |
| `P5_Attack2_Before_Permissions.png` | Initial share and NTFS permissions on the HR folder |
| `P5_Attack2_Before_Access_Test.png` | `booking.user1` reading HR and Finance files from Windows 10 |
| `P5_Attack2_Before_Kali_smbclient.png` | Share enumeration and file download from Kali |
| `P5_Attack2_After_Permissions.png` | Group-based share and NTFS permissions after the fix |
| `P5_Attack2_After_Access_Test.png` | `booking.user1` denied on HR and Finance (Windows 10) |
| `P5_Attack2_After_HR_Positive_Test.png` | `hr.user1` allowed on HR, denied on Booking |
| `P5_Attack2_After_Kali_smbclient.png` | `booking.user1` denied on HR and Finance from Kali |

Screenshots do not contain passwords.

## 14. Observations and Limitations

- After the fix, the connection to the share itself (`net use`, and the `smbclient` login) still succeeded for `booking.user1` on `HR` and `Finance`, although that account is not in the share-level permissions of those shares. Access to the files was denied by the NTFS permissions. The share security descriptor of `HR` (`Get-SmbShare -Name HR | Format-List Name,SecurityDescriptor`) was checked and contains only `BUILTIN\Administrators` (full control) and one local group SID with the `Change` mask (`0x1301bf`), with no `Everyone` entry, so the share-level configuration itself is as intended. Restarting the Server service (`LanmanServer`) on `FS01` and reconnecting did not change the behavior (the connection still succeeded). Why the connection is accepted was not determined; this is recorded as an open point rather than explained.
- The lab is small, with three users and dummy data; it is not a production environment.
- Tested only SMB share and NTFS permissions, not other attack paths.
- Local accounts and groups on `FS01` were used (`GRP_*`). The team's Active Directory implementation (`05_Active_Directory`) uses `GG_*` groups on `C:\SkyHorizon_Shared`; the test has not yet been repeated on `skyhorizon.local` with those groups.

## 15. Conclusion

Overly broad share and NTFS permissions allowed a Booking user to read, and write to, HR and Finance folders from both a Windows 10 client and a Kali machine. After removing inheritance and the broad entries, and granting access only to department groups, the same user was denied read and write access to those folders, while Booking and HR users kept access to their own folders. This confirms that group-based least privilege mitigates `RSK-02` for the tested paths.
