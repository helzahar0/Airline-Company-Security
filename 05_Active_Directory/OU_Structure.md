# Organizational Unit (OU) Structure — SkyHorizon Airlines

## 1. Overview

Organizational Units (OUs) were created in Active Directory to organize employees and computers according to their departments.

This structure makes administration easier and supports the application of department-specific security policies.

## 2. Root Organizational Unit

The main organizational unit is:

`SkyHorizon_Organization`

All department OUs and the Security Groups OU are organized under this root OU.

## 3. Departmental Organizational Units

The following six department OUs were created:

1. `IT_Cybersecurity`
2. `Booking_Customer_Service`
3. `Finance_Accounting`
4. `Flight_Operations_Ground_Staff`
5. `Human_Resources`
6. `Executive_Management`

## 4. OU Substructure

Each department OU contains two child OUs:

- `Users` — stores employee user accounts.
- `Computers` — intended to store department computers.

A separate OU named `Security_Groups` was created under `SkyHorizon_Organization` to organize security groups.

## 5. Directory Hierarchy

The implemented structure is represented below:

```text
SkyHorizon_Organization
│
├── IT_Cybersecurity
│   ├── Users
│   └── Computers
│
├── Booking_Customer_Service
│   ├── Users
│   └── Computers
│
├── Finance_Accounting
│   ├── Users
│   └── Computers
│
├── Flight_Operations_Ground_Staff
│   ├── Users
│   └── Computers
│
├── Human_Resources
│   ├── Users
│   └── Computers
│
├── Executive_Management
│   ├── Users
│   └── Computers
│
└── Security_Groups
```

## 6. Benefits of the Structure

- Clear separation between departments.
- Easier user and computer management.
- Better organization of security groups.
- Supports applying Group Policy Objects to specific organizational units.
- Provides a scalable structure for the company's approximately 150 employees.

## 7. Implementation Status

The root OU, six departmental OUs, their Users and Computers child OUs, and the Security_Groups OU were created in the Active Directory environment.
