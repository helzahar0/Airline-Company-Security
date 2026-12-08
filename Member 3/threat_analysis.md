# Threat Analysis: SkyHorizon Airlines

## 1. Overview
This document identifies potential cyber threats and attack vectors targeting the Corporate IT assets of **SkyHorizon Airlines** (as defined in `Asset_Inventory.xlsx`).

## 2. Identified Threats & Targeted Assets

| Threat ID | Threat / Attack Name | Targeted Asset(s) | Attack Description |
| :--- | :--- | :--- | :--- |
| **THR-01** | **Phishing & Credential Harvesting** | `AST-009` (Booking PCs), `AST-013` (Email), `AST-002` (Booking System) | Attackers send deceptive emails (e.g., via SEToolkit) to Booking agents to steal their login credentials, gaining unauthorized access to customer bookings. |
| **THR-02** | **Unauthorized Access to Shared Folders** | `AST-005` (Shared Folders), `AST-006` (Finance DB), `AST-007` (HR Records) | Due to weak or misconfigured folder permissions, an internal user or compromised account accesses confidential HR or Finance files they are not authorized to view. |
| **THR-03** | **Brute Force / Password Cracking** | `AST-001` (Active Directory), `AST-009`, `AST-010` (Workstations) | Attackers attempt to guess weak employee passwords to gain domain access, especially if no Account Lockout or Password Policy is enforced. |
| **THR-04** | **Ransomware & Malware Infection** | `AST-001` (AD), `AST-005` (File Server), `AST-009`, `AST-010`, `AST-012` | Malicious software encrypts corporate files and databases, halting airline ticket sales and operations until a ransom is paid. |
| **THR-05** | **SQL Injection / Web App Exploitation** | `AST-002` (Booking System), `AST-003` (Customer PII & Payment DB) | Attackers exploit vulnerabilities in the booking portal to dump passenger PII, passport numbers, and payment details. |
| **THR-06** | **Privilege Escalation** | `AST-001` (Active Directory), `AST-010` (HR/Finance PCs) | A standard user exploits local admin rights or misconfigurations to gain Domain Admin privileges, taking full control of the network. |
| **THR-07** | **Denial of Service (DoS) / Network Disruption** | `AST-004` (Core Switches/Routers), `AST-011` (Internal DNS) | Flooding internal network devices or DNS servers, disconnecting departments from critical systems like Flight Scheduling (`AST-008`). |
| **THR-08** | **Data Leakage via Physical/Removable Media** | `AST-012` (Exec Laptops), `AST-015` (Printers), `AST-007` (HR Records) | Employees copy sensitive data to unauthorized USB drives or leave printed confidential documents unattended. |