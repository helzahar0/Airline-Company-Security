# Access Control Configuration — SkyHorizon Airlines

## 1. Overview

Access control was implemented to restrict access to departmental resources based on employee roles and responsibilities.

Active Directory Security Groups were used to manage permissions centrally.

## 2. Shared Folder Structure

A main directory named `SkyHorizon_Shared` was created on the Windows Server.

The following departmental folders were created:

    C:\SkyHorizon_Shared\
    ├── HR
    ├── Finance
    ├── Booking
    ├── IT
    ├── Executive
    └── Operations

## 3. Departmental Permissions

The following security groups were assigned permissions to their corresponding folders:

| Shared Folder | Assigned Security Group |
|---|---|
| HR | GG_HR_Employees |
| Finance | GG_Finance_Employees |
| Booking | GG_Booking_Employees |
| IT | GG_IT_Employees |
| Executive | GG_Executive_Management |
| Operations | GG_Operations_Employees |

## 4. Permission Configuration

NTFS permissions were configured through the Windows folder Security properties.

The assigned departmental groups were granted the following permissions:

- Modify
- Read & Execute
- List Folder Contents
- Read
- Write

The permissions were configured to apply to:

- This folder
- Subfolders
- Files

Existing system and administrator permissions were preserved.

## 5. Access Control Strategy

The implementation follows the principle of least privilege.

Employees should receive access only to the resources required for their departmental responsibilities.

Security Groups simplify permission management and make it easier to update access when employees change roles.

## 6. Security Benefits

- Department-based access management.
- Reduced unnecessary access to organizational data.
- Centralized permission administration.
- Easier maintenance of departmental resources.
- Support for the principle of least privilege.

## 7. Verification Status

Departmental security groups were added to their corresponding folders.

However, exclusive access restrictions and effective permissions have not yet been fully verified.

Further testing with different domain user accounts is required to confirm that unauthorized departments cannot access restricted folders.

## 8. Implementation Notes

The current implementation demonstrates NTFS permission configuration in an isolated Windows Server lab.

SMB share permissions and remote network access can be configured and tested as an additional step.
