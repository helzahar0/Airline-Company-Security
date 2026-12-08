# Company Profile: SkyHorizon Airlines

## 1. Overview
**SkyHorizon Airlines** is a mid-sized regional commercial airline headquartered in Cairo, Egypt. The company operates domestic and short-haul international passenger and cargo flights across the Middle East and North Africa (MENA) region.

* **Company Name:** SkyHorizon Airlines
* **Industry:** Aviation & Commercial Air Transport
* **Headquarters:** Cairo, Egypt
* **Company Size:** 150 Employees (Corporate & Operations)
* **Business Model:** B2C (Direct passenger ticket booking via web/call center) and B2B (Corporate travel & air cargo partnerships).

## 2. Mission & Vision
* **Mission:** To provide safe, reliable, and affordable air travel while maintaining the highest standards of operational and cybersecurity excellence.
* **Vision:** To become the leading regional airline in the MENA region through digital innovation and customer trust.

## 3. Corporate IT Scope (Security Scope)
To fulfill the Cybersecurity Basics project requirements (Requirements 1 & 2), the security scope focuses on **SkyHorizon Airlines' Corporate IT Infrastructure** (excluding aircraft avionics/OT systems). The in-scope environment includes:

1. **Identity & Access Management:**
   * On-premises Windows Server Active Directory (AD) Domain (`skyhorizon.local`).
   * Employee user accounts, Security Groups, and Organizational Units (OUs).
2. **Endpoints & Workstations:**
   * Corporate Windows 10/11 desktops and laptops used by employees across all departments.
3. **Network & Shared Resources:**
   * Internal corporate LAN, DNS services, and centralized departmental Shared Folders.
4. **Business Applications & Data:**
   * Ticket Booking & Reservation System (used by the Booking Department).
   * HR & Payroll records, Financial databases, and Customer PII (Personally Identifiable Information).

## 4. Key Security Objectives
* Protect sensitive passenger data (PII, payment info) and corporate financial records from unauthorized access.
* Prevent social engineering attacks (e.g., Phishing) targeting front-line staff such as Booking agents.
* Enforce **Least Privilege** and **Role-Based Access Control (RBAC)** across all departmental shared folders using Active Directory.