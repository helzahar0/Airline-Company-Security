# Active Directory Setup — SkyHorizon Airlines

## 1. Overview

This document describes the implementation of Active Directory for SkyHorizon Airlines.

Active Directory is used to centrally manage employee accounts, computers, security groups, and access permissions across the organization.

## 2. Organization Information

- **Organization:** SkyHorizon Airlines
- **Industry:** Commercial Aviation & Air Travel
- **Number of Employees:** Approximately 150
- **Headquarters:** Cairo, Egypt
- **Domain Name:** `skyhorizon.local`

## 3. Lab Environment

The Active Directory environment was implemented in an isolated virtual lab.

The lab includes:

- Windows Server — configured as the Domain Controller.
- Kali Linux — used as a security testing environment.
- VirtualBox — used to run the virtual machines.

## 4. Domain Configuration

A new Active Directory forest and domain were created using the domain name:

`skyhorizon.local`

The Windows Server machine was configured as the Domain Controller.

## 5. Implemented Components

The following components were configured:

- Active Directory Domain Services (AD DS).
- Organizational Units (OUs).
- Sample employee user accounts.
- Security Groups.
- Group Policy Objects (GPOs).
- Departmental access permissions.

## 6. Implementation Scope

The lab uses representative employee accounts to demonstrate the organization's directory structure and security configuration.

Although the company has approximately 150 employees, the lab implementation uses a smaller sample of accounts to demonstrate how the environment can be managed and expanded.

## 7. Security Objective

The main objectives of the Active Directory implementation are:

- Centralized identity management.
- Organized employee accounts by department.
- Role-based access control.
- Consistent security policies.
- Reduced unauthorized access.

## 8. Verification Status

The domain and directory structure were configured in the lab.

Further testing of Group Policy application and access permissions requires validation using appropriate domain-joined client accounts and computers.
