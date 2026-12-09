# Mitigation: Unauthorized Access to Shared Folders

| Reference | Value |
| :--- | :--- |
| Risk ID | `RSK-02` (Critical, score 20) |
| Threat ID | `THR-02` |
| Mitigation ID | `MIT-02` |
| Assets | `AST-007`, `AST-008` (supporting: `AST-006`, `AST-015`) |
| Attack report | `Attack_Report.md` |

## 1. Root Cause

Departmental folders were reachable by users who do not belong to the owning department. The share allowed `Everyone`, the NTFS ACL allowed `Authenticated Users`, and inherited entries from the parent folder gave `Users` read and write-type rights. Access was not tied to department security groups.

## 2. Mitigation Strategy

Apply **Role-Based Access Control (RBAC)** and **Least Privilege**:

| # | Control | Purpose |
| :--- | :--- | :--- |
| 1 | One security group per department (`GRP_Booking_CS`, `GRP_HR`, `GRP_Finance`) | Access is granted by role, not per individual. |
| 2 | Each user is a member of their own department group only | Prevents cross-department access. |
| 3 | Remove `Everyone`, `Authenticated Users` and `Users` from sensitive folders | Removes the root cause. |
| 4 | Disable inheritance on department folders and set explicit NTFS permissions | Stops broad permissions flowing from the parent. |
| 5 | Share permissions limited to the department group and Administrators | Second layer of defense; the most restrictive of share and NTFS applies. |
| 6 | Give only the access level needed (`Modify` for the department, `Full Control` for Administrators/SYSTEM) | Reduces integrity risk. |
| 7 | Recommended: Access-Based Enumeration | Users would not see folders they cannot open. |
| 8 | Recommended: object access auditing (Event IDs 5140 and 5145) | Failed and successful access attempts are logged. |
| 9 | Recommended: periodic permission review | Detects permission drift. |

Controls 1 to 6 were implemented and tested. Controls 7 to 9 are recommendations only.

## 3. Permission Matrix (after mitigation)

| Folder | `GRP_Booking_CS` | `GRP_HR` | `GRP_Finance` | Administrators / SYSTEM |
| :--- | :---: | :---: | :---: | :---: |
| Booking | Modify | None | None | Full |
| HR | None | Modify | None | Full |
| Finance | None | None | Modify | Full |

## 4. Implementation Summary

- Applied by: Member 5
- Date: 10 December 2026
- Environment: file server `FS01` (Windows Server 2019), local accounts and local groups. Not yet applied on `skyhorizon.local`.
- Method (PowerShell, run on `FS01`):

```powershell
$root = "C:\CompanyShares"
$map = @{ Booking="GRP_Booking_CS"; HR="GRP_HR"; Finance="GRP_Finance" }

foreach ($f in $map.Keys) {
    $p = "$root\$f"; $g = $map[$f]

    icacls $p /inheritance:r | Out-Null
    icacls $p /remove "Authenticated Users" | Out-Null
    icacls $p /grant "Administrators:(OI)(CI)F" "SYSTEM:(OI)(CI)F" "${g}:(OI)(CI)M" | Out-Null

    Revoke-SmbShareAccess -Name $f -AccountName "Everyone" -Force | Out-Null
    Grant-SmbShareAccess  -Name $f -AccountName "Administrators" -AccessRight Full   -Force | Out-Null
    Grant-SmbShareAccess  -Name $f -AccountName $g              -AccessRight Change -Force | Out-Null
}

Get-SmbSession | Close-SmbSession -Force
```

What each part does:

| Command | Reason |
| :--- | :--- |
| `icacls /inheritance:r` | Removes permissions inherited from the parent folder. |
| `icacls /remove "Authenticated Users"` | Removes the explicit broad entry, which inheritance removal does not delete. |
| `icacls /grant ...` | Restores Administrators and SYSTEM and grants `Modify` to the department group only. |
| `Revoke-SmbShareAccess ... Everyone` | Removes the broad share-level access. |
| `Grant-SmbShareAccess ...` | Allows only Administrators and the department group on the share. |
| `Close-SmbSession` | Ends existing connections so tests use the new configuration. |

## 5. Validation Results

| Test | Expected | Actual | Pass / Fail |
| :--- | :--- | :--- | :--- |
| `booking.user1` reads HR file (Windows 10) | Denied | Access is denied | Pass |
| `booking.user1` lists Finance (Windows 10) | Denied | Access is denied | Pass |
| `booking.user1` writes to HR (Windows 10) | Denied | Access is denied | Pass |
| `booking.user1` lists Booking (Windows 10) | Allowed | Listed `Booking_Sample.txt` | Pass |
| `hr.user1` lists HR (Windows 10) | Allowed | Listed `Employee_Records_SAMPLE.txt` | Pass |
| `hr.user1` lists Booking (Windows 10) | Denied | Access is denied | Pass |
| `booking.user1` `ls` HR (Kali) | Denied | `NT_STATUS_ACCESS_DENIED` | Pass |
| `booking.user1` `get` HR file (Kali) | Denied | `NT_STATUS_ACCESS_DENIED` | Pass |
| `booking.user1` `mkdir` in HR (Kali) | Denied | `NT_STATUS_ACCESS_DENIED` | Pass |
| `booking.user1` `ls` Finance (Kali) | Denied | `NT_STATUS_ACCESS_DENIED` | Pass |
| `booking.user1` `ls` Booking (Kali) | Allowed | Listed `Booking_Sample.txt` | Pass |

Evidence:

![booking.user1 denied on HR and Finance (Windows 10)](Evidence/P5_Attack2_After_Access_Test.png)

![hr.user1 allowed on HR, denied on Booking](Evidence/P5_Attack2_After_HR_Positive_Test.png)

![booking.user1 denied on HR and Finance from Kali](Evidence/P5_Attack2_After_Kali_smbclient.png)


**Open point:** the connection to the share still succeeded for a user outside the share-level permissions, while the files were protected by NTFS. The share security descriptor was checked and holds only Administrators (full) and one group SID with the Change mask, with no Everyone entry, so the share-level configuration is as intended. Restarting the Server service (`LanmanServer`) and reconnecting did not change this. The cause of the accepted connection was not determined. Because of this, NTFS permissions are the control relied on in this test.

## 6. Residual Risk

- A compromised account inside the correct department can still reach that department's files (see `RSK-01` for phishing controls such as MFA and awareness training).
- Privileged admin accounts (`AST-014`) remain high-value targets (see `RSK-03`).
- Permissions can drift over time without periodic review.
- Share names are still visible to enumeration (`smbclient -L` lists `HR` and `Finance`); Access-Based Enumeration was not enabled.

Proposed residual risk: Likelihood 4 reduced to 2, Impact 5, score 10 (High). To be confirmed with Member 3.

## 7. Recommendations

1. Keep AD security groups as the only way to grant folder access.
2. Review group membership when employees change departments.
3. Enable auditing on HR and Finance folders and review Event IDs 5140 and 5145.
4. Enable Access-Based Enumeration on department shares.
5. Combine with the account lockout and password policies in `RSK-03`.
6. Repeat the test on `skyhorizon.local` using AD security groups. Mapping from the lab groups to the AD groups documented in `05_Active_Directory`:

| Lab group (local to `FS01`) | AD group |
| :--- | :--- |
| `GRP_HR` | `GG_HR_Employees` |
| `GRP_Finance` | `GG_Finance_Employees` |
| `GRP_Booking_CS` | `GG_Booking_Employees` |

The AD documentation states that exclusive access restrictions have not yet been verified; the test method in `Attack_Report.md` can be reused for that verification, including removing the inherited `Users` and `Authenticated Users` entries.
