# Company Profile — SkyHorizon Airlines

## 1. Company Overview
* **Organization Name:** SkyHorizon Airlines
* **Industry:** Commercial Aviation & Air Travel
* **Company Size:** Medium-Sized Enterprise (~150 Corporate & Ground Employees)
* **Headquarters:** Cairo, Egypt (with regional airport ground offices)
* **Business Nature:** Regional commercial passenger airline providing scheduled domestic and international flights, online ticket reservations, customer support, and airport ground handling.

## 2. Mission & Vision
* **Mission:** To provide safe, reliable, and affordable air travel while maintaining the highest standards of operational and cybersecurity excellence.
* **Vision:** To become the leading regional airline in the MENA region through digital innovation and customer trust.

## 3. Corporate IT Scope (Security Scope)
Per the Cybersecurity Basics project requirements (Requirements 1 & 2), the security scope focuses on **SkyHorizon Airlines' Corporate IT Infrastructure** (excluding aircraft avionics/OT systems). The in-scope environment includes:
1. **Identity & Access Management:** On-premises Windows Server Active Directory (AD) Domain (`skyhorizon.local`), employee user accounts, Security Groups, and Organizational Units (OUs).
2. **Endpoints & Workstations:** Corporate Windows 10/11 desktops and laptops used by employees across all departments.
3. **Network & Shared Resources:** Internal corporate LAN, DNS services, and centralized departmental Shared Folders.
4. **Business Applications & Data:** Flight booking systems, HR employee records, financial/payroll databases, and corporate email.

## 4. Key Assumptions
* **Scope Boundary:** Aircraft avionics, air traffic control systems, and Operational Technology (OT) are out of scope; security controls focus strictly on the Corporate IT network.
* **Workforce Model:** All 150 employees operate within an on-premises/hybrid corporate LAN managed centrally via Active Directory (`skyhorizon.local`).
* **Regulatory Baseline:** The airline handles passenger PII and payment data, requiring strict access control and data protection aligned with standard privacy practices.
* **Lab Simulation:** All practical attacks (Phishing & Unauthorized Access) and mitigations (AD & GPOs) are simulated in an isolated virtual lab environment.