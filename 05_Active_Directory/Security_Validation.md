# Security Validation — SkyHorizon Airlines

## 1. Overview

This document records the validation of the Active Directory security configuration: the account lockout policy and the departmental folder permissions. Each check was run, compared with what the other documents in this folder state, and corrected where it did not match. Evidence screenshots are in `Validation_Evidence/`.

| Item | Details |
| :--- | :--- |
| Date | 13 December 2026 |
| Tester | Member 5 |
| Environment | Domain Controller `WIN-PJKMATLQNSI`, Windows Server 2022, domain `skyhorizon.local` (NetBIOS `SKYHORIZON`), VirtualBox |
| Scope | Account lockout policy, departmental folder permissions, group membership |
| Not in scope of the tests | Screen lock and firewall GPOs on a domain-joined client (see section 7) |

## 2. Summary of Results

| # | Check | Result before | Action | Result after |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Account lockout (5 attempts, 15 minutes) | Not enforced (effective threshold 0) | Changed GPO link order | Enforced (account locked after 5 attempts) |
| 2 | Departmental folder isolation | Every tested user could open every tested folder | Removed inheritance, explicit group permissions | Each user opens only their own department folder |
| 3 | Group membership (Executive and Operations) | Memberships swapped | Corrected membership | Matches the documented design |
| 4 | Screen lock GPO | Not tested | None | Not tested |
| 5 | Firewall GPO | Not tested | None | Not tested |

## 3. Account Lockout Policy

### 3.1 Finding

`GPO_Policies.md` states that accounts lock after 5 invalid attempts for 15 minutes. The effective domain policy showed `LockoutThreshold = 0`, which means no lockout.

| GPO | Link order at the domain root | Lockout threshold in the GPO |
| :--- | :---: | :---: |
| Default Domain Policy | 1 | 0 |
| `GPO_Account_Lockout_Policy` | 2 | 5 (duration 15, reset 15 minutes) |

The GPO created by the team was configured correctly, but the Default Domain Policy has the higher precedence (order 1) and defines the same setting as 0, so the team's GPO was not the effective one.

![GPO settings before the fix](Validation_Evidence/Validation_Lockout_Before_GPO_Settings.png)

### 3.2 Test before the fix

Six wrong passwords were sent for the test account `help.desk`.

Result: `LockedOut = False`, `BadLogonCount = 6`. The account was not locked.

![Lockout test before the fix](Validation_Evidence/Validation_Lockout_Before_Test.png)

### 3.3 Fix

The link order was changed so that `GPO_Account_Lockout_Policy` is order 1, then `gpupdate /force` was run:

```powershell
Set-GPLink -Name "GPO_Account_Lockout_Policy" -Target "DC=skyhorizon,DC=local" -Order 1
gpupdate /force
```

Effective policy after the fix: `LockoutThreshold = 5`, `LockoutDuration = 00:15:00`, `LockoutObservationWindow = 00:15:00`.

![Effective policy and link order after the fix](Validation_Evidence/Validation_Lockout_After_Fix.png)

### 3.4 Test after the fix

Six wrong passwords were sent for the test account `omar.ali`.

Result: `LockedOut = True`, `BadLogonCount = 5`. The first run of the loop did not register the attempts (`LockedOut = False`, `BadLogonCount = 0`); the cause was not investigated. After running the loop again, the account locked after 5 attempts. Both accounts were unlocked afterwards with `Unlock-ADAccount`.

![Lockout test after the fix](Validation_Evidence/Validation_Lockout_After_Test.png)

## 4. Departmental Folder Permissions

### 4.1 Preparation

- No SMB shares existed for the departmental folders (only the default shares), so the six shares were created for testing, with share permission `Change` for `Authenticated Users` so that NTFS permissions decide access:

```powershell
foreach($n in "HR","Finance","Booking","IT","Executive","Operations"){
  New-SmbShare -Name $n -Path "C:\SkyHorizon_Shared\$n" -ChangeAccess "Authenticated Users"
}
```

- A dummy file (`<Folder>_SAMPLE.txt`) was placed in each folder so a listing is never empty.
- The passwords of the test accounts used (`mariam.amr`, `sara.hassan`, `youssef.adel`, `nour.samir`, `ahmed.mohamed`, `omar.ali`) were reset to a test password so the tests could run.

### 4.2 Test method

For each user and folder, the test connects to `\\<server>\<share>` as the domain user and tries to list the folder. `ALLOWED` means the listing succeeded and `DENIED` means access was refused. The tests were run from the Domain Controller itself (see section 7). The function is in the appendix.

### 4.3 Finding (before the fix)

All seven tests returned `ALLOWED`, including users reading folders of other departments:

| User (department) | Folder | Result |
| :--- | :--- | :---: |
| `mariam.amr` (Booking) | HR | ALLOWED |
| `mariam.amr` (Booking) | Finance | ALLOWED |
| `mariam.amr` (Booking) | Booking | ALLOWED |
| `sara.hassan` (HR) | HR | ALLOWED |
| `sara.hassan` (HR) | Booking | ALLOWED |
| `youssef.adel` (Finance) | Finance | ALLOWED |
| `youssef.adel` (Finance) | HR | ALLOWED |

Cause: the folders inherited `BUILTIN\Users` (read and execute, plus create-file and create-folder rights) from the parent, and on a Domain Controller all domain users belong to `BUILTIN\Users`. The department group entry (for example `GG_HR_Employees` with Modify) was present but the inherited entries made it irrelevant for isolation.

```
SKYHORIZON\GG_HR_Employees:(OI)(CI)(M)
NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
BUILTIN\Administrators:(I)(OI)(CI)(F)
BUILTIN\Users:(I)(OI)(CI)(RX)
BUILTIN\Users:(I)(CI)(AD)
BUILTIN\Users:(I)(CI)(WD)
CREATOR OWNER:(I)(OI)(CI)(IO)(F)
```

![Access test before the fix](Validation_Evidence/Validation_Access_Before_Test.png)

### 4.4 Fix

Inheritance was removed on the six folders and only `Administrators`, `SYSTEM` and the department group were granted access:

```powershell
icacls $path /inheritance:r
icacls $path /grant "Administrators:(OI)(CI)F" "SYSTEM:(OI)(CI)F" "SKYHORIZON\<Department group>:(OI)(CI)M"
```

Result for HR:

```
SKYHORIZON\GG_HR_Employees:(OI)(CI)(M)
NT AUTHORITY\SYSTEM:(OI)(CI)(F)
BUILTIN\Administrators:(OI)(CI)(F)
```

![ACL after the fix](Validation_Evidence/Validation_Access_After_ACL.png)

During the fix, `Modify` on `Operations` was granted by mistake to `GG_Executive_Management` (the lookup picked the wrong group because of finding 5.3). It was removed with `icacls ... /remove`; the final ACL of `Operations` contains only `GG_Operation_Employees`, `SYSTEM` and `Administrators`.

### 4.5 Test after the fix

| User (department) | Own folder | Other folders tested |
| :--- | :---: | :--- |
| `ahmed.mohamed` (Executive) | Executive: ALLOWED | Operations: DENIED, HR: DENIED |
| `nour.samir` (Operations) | Operations: ALLOWED | Executive: DENIED, HR: DENIED |
| `mariam.amr` (Booking) | Booking: ALLOWED | HR: DENIED |
| `sara.hassan` (HR) | HR: ALLOWED | Finance: DENIED |
| `youssef.adel` (Finance) | Finance: ALLOWED | HR: DENIED |
| `omar.ali` (IT) | IT: ALLOWED | HR: DENIED |

Every tested user opens only their own department folder.

![Access test after the fix](Validation_Evidence/Validation_Access_After_Test.png)

## 5. Other Findings

### 5.1 Names in the documents differ from Active Directory

| Documents state | Active Directory contains |
| :--- | :--- |
| `mariam.hassan` | `mariam.amr` |
| `helpdesk.user` | `help.desk` |
| `GG_Operations_Employees` | `GG_Operation_Employees` |
| `GG_IT_Admins` | `GG_IT_Admin` |

The documents `Users & Groups.md` and `Access_Control.md` should be updated to the real names.

### 5.2 Documentation states lockout works

`GPO_Policies.md` says the lockout policy is configured as 5 attempts and 15 minutes. It was configured, but not effective until the link order was changed (section 3).

### 5.3 Group membership swapped

| Group | Members found | Expected |
| :--- | :--- | :--- |
| `GG_Executive_Management` | `nour.samir` | `ahmed.mohamed` |
| `GG_Operation_Employees` | `ahmed.mohamed`, `nour.samir` (added during testing) | `nour.samir` |

The effect was that the Executive user could open `Operations` and was denied `Executive`. Membership was corrected with `Add-ADGroupMember` and `Remove-ADGroupMember`.

![Group membership before the correction](Validation_Evidence/Validation_Groups_Before.png)

![Group membership after the correction](Validation_Evidence/Validation_Groups_After.png)

## 6. Changes Made to the Environment

| Change | Reason |
| :--- | :--- |
| `GPO_Account_Lockout_Policy` set to link order 1 | Make the lockout policy effective |
| Six SMB shares created | Allow network access tests |
| Inheritance removed and group-based permissions set on six folders | Isolate departments |
| Group membership of `GG_Executive_Management` and `GG_Operation_Employees` corrected | Match the documented design |
| Passwords of six test accounts reset | Run the tests |
| Dummy files added to each folder | Make listings non-empty |

## 7. Limitations

- **Tests were run from the Domain Controller**, not from a domain-joined client computer. The results show what Active Directory and NTFS allow or deny; they do not show client-side behavior.
- **The screen lock and firewall GPOs were not tested.** They exist in the domain (`GPO_Screen_Lock_Policy`, `GPO_Windows_Firewall_Policy`), but their effect on a client was not verified. A computer account must be placed under `SkyHorizon_Organization` for these GPOs to apply to it.
- Only listing a folder was tested (`ALLOWED` or `DENIED`); read and write operations on files were not tested separately here.
- Only the users and folders listed in section 4.5 were tested; the `IT` and `Executive` folders and the `it.admin` and `help.desk` accounts were not tested for access.
- Share permissions were set to `Change` for `Authenticated Users` for the tests, so NTFS permissions are the control being validated.

## 8. Recommendations

1. Update `GPO_Policies.md`, `Users & Groups.md` and `Access_Control.md` with the real names and with the findings in this document.
2. Keep the lockout GPO at the highest precedence, or set the lockout values in the Default Domain Policy, and check the effective policy with `Get-ADDefaultDomainPasswordPolicy` after every change.
3. Do not rely on `BUILTIN\Users` inheritance on department folders; keep explicit group permissions only.
4. Join a Windows client to the domain, place its computer account under `SkyHorizon_Organization`, and test the screen lock and firewall GPOs with `gpresult` and `Get-NetFirewallProfile`.
5. Enable auditing (Event IDs 5140 and 5145) on the HR and Finance folders.

## Appendix: Test Function

```powershell
$s = $env:COMPUTERNAME
function T($u,$sh){
  net use * /delete /y | Out-Null
  net use "\\$s\$sh" /user:"SKYHORIZON\$u" $pw 2>&1 | Out-Null
  if($LASTEXITCODE -ne 0){ $r = "CONNECT-FAILED" }
  else { try { Get-ChildItem "\\$s\$sh" -ErrorAction Stop | Out-Null; $r = "ALLOWED" } catch { $r = "DENIED" } }
  "{0,-14}{1,-12}{2}" -f $u,$sh,$r
}
```

(`$pw` holds the test password, which is not recorded in this document.)
