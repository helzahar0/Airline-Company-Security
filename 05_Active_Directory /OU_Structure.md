# Users and Security Groups — SkyHorizon Airlines

## 1. Overview

Active Directory user accounts and security groups were created to represent the company's employees and departments.

Security groups simplify permission management by assigning access rights to groups rather than configuring permissions for every employee individually.

## 2. Sample User Accounts

The following representative accounts were created in the lab:

| Username | Department | Organizational Unit |
|---|---|---|
| sara.hassan | Human Resources | Human_Resources/Users |
| ahmed.mohamed | Executive Management | Executive_Management/Users |
| omar.ali | IT & Cybersecurity | IT_Cybersecurity/Users |
| mariam.hassan | Booking & Customer Service | Booking_Customer_Service/Users |
| youssef.adel | Finance & Accounting | Finance_Accounting/Users |
| nour.samir | Flight Operations & Ground Staff | Flight_Operations_Ground_Staff/Users |
| it.admin | IT & Cybersecurity | IT_Cybersecurity/Users |
| helpdesk.user | IT & Cybersecurity | IT_Cybersecurity/Users |

These accounts represent a sample of the company's approximately 150 employees.

## 3. Security Groups

The following Global Security Groups were created:

| Group Name | Purpose |
|---|---|
| GG_Executive_Management | Executive department employees |
| GG_IT_Employees | General IT department employees |
| GG_IT_Admins | Designated IT administrative account |
| GG_Helpdesk | Helpdesk support account |
| GG_Booking_Employees | Booking department employees |
| GG_HR_Employees | Human Resources employees |
| GG_Finance_Employees | Finance department employees |
| GG_Operations_Employees | Flight Operations and Ground Staff employees |

## 4. Group Membership

The intended group membership is:

| User Account | Security Group |
|---|---|
| sara.hassan | GG_HR_Employees |
| ahmed.mohamed | GG_Executive_Management |
| omar.ali | GG_IT_Employees |
| mariam.hassan | GG_Booking_Employees |
| youssef.adel | GG_Finance_Employees |
| nour.samir | GG_Operations_Employees |
| it.admin | GG_IT_Admins |
| helpdesk.user | GG_Helpdesk |

## 5. Administrative Security

Separate groups were created for IT administration and helpdesk support.

The IT administrative group is kept separate from the general IT employee group to support the principle of least privilege.

The helpdesk group is intended for limited support tasks rather than unrestricted domain administration.

## 6. Security Benefits

- Centralized employee account management.
- Department-based group organization.
- Easier permission assignment.
- Reduced need for individual permission configuration.
- Better separation of administrative responsibilities.
- Support for least-privilege access control.

## 7. Implementation Notes

The lab uses representative accounts rather than creating all 150 employee accounts.

Group membership and group placement should be verified in Active Directory before treating this documentation as final.
