# Asset Criticality Matrix — SkyHorizon Airlines

## 1. Criticality Classification Criteria
| Level | Criteria |
| :--- | :--- |
| **Critical** | Core infrastructure or sensitive data; compromise halts operations, causes severe legal/financial damage, or gives full domain control. |
| **High** | Essential business systems or departmental data; compromise causes significant operational disruption or confidential data exposure. |
| **Medium** | Supporting internal systems or isolated environments; temporary downtime is tolerable with moderate impact. |
| **Low** | General internal portals or standard office peripherals; minimal business or security impact. |

---

## 2. Asset Criticality Mapping (21 Assets)

| Asset ID | Asset Name | Department | Criticality |
| :--- | :--- | :--- | :---: |
| **AST-001** | Active Directory Domain Controller (`skyhorizon.local`) | IT & Cybersecurity | **Critical** |
| **AST-002** | Internal DNS & DHCP Server | IT & Cybersecurity | **Critical** |
| **AST-003** | Flight Booking & Reservation Database | Booking & Customer Service | **Critical** |
| **AST-004** | Customer PII & Payment Records | Finance & Accounting | **Critical** |
| **AST-005** | Corporate Firewall & Core Switch | IT & Cybersecurity | **Critical** |
| **AST-013** | Flight Dispatch & Crew Scheduling App | Flight Operations & Ground Staff | **Critical** |
| **AST-014** | Privileged Admin Accounts (Domain & Local Admins) | IT & Cybersecurity | **Critical** |
| **AST-006** | Central File Server (Windows Server) | IT & Cybersecurity | **High** |
| **AST-007** | Departmental Shared Folders | IT & Cybersecurity | **High** |
| **AST-008** | HR Employee & Payroll Database | Human Resources (HR) | **High** |
| **AST-009** | Booking Agent Workstations (50 PCs) | Booking & Customer Service | **High** |
| **AST-010** | Finance & Accounting Workstations (20 PCs) | Finance & Accounting | **High** |
| **AST-011** | Executive Laptops (CEO, CFO, CISO) | Executive Management | **High** |
| **AST-012** | Corporate Email Server / Webmail | IT & Cybersecurity | **High** |
| **AST-015** | AD Security Groups & Organizational Units (OUs) | IT & Cybersecurity | **High** |
| **AST-016** | Security Testing Lab (Kali Linux & Target VMs) | IT & Cybersecurity | **Medium** |
| **AST-017** | HR Recruitment & Onboarding Portal | Human Resources (HR) | **Medium** |
| **AST-018** | IT Helpdesk Ticketing System | IT & Cybersecurity | **Medium** |
| **AST-019** | Ground Staff Tablets & Scanners | Flight Operations & Ground Staff | **Medium** |
| **AST-020** | Corporate Intranet & Policy Portal | Executive Management | **Low** |
| **AST-021** | Office Printers & Scanners | IT & Cybersecurity | **Low** |