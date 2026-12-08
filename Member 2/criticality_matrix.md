# Asset Criticality Matrix — SkyHorizon Airlines

## 1. Criticality Classification Criteria
To ensure consistent risk evaluation across SkyHorizon Airlines, all corporate assets are categorized into four criticality levels based on the **CIA Triad (Confidentiality, Integrity, Availability)** and business impact:

| Criticality Level | Definition & Business Impact |
| :--- | :--- |
| **Critical** | Essential to core airline operations, revenue, or legal compliance. Compromise or downtime causes severe financial loss, operational halt, or major data breach. |
| **High** | Important for daily departmental functions or stores sensitive internal/employee data. Compromise causes significant disruption or reputational damage. |
| **Medium** | Supports general business processes. Temporary unavailability causes minor inconvenience with manageable operational impact. |
| **Low** | Non-essential or easily replaceable assets. Minimal impact on security or business continuity if compromised or unavailable. |

---

## 2. Asset Criticality Breakdown & Justification

### Critical Assets
* **Active Directory Domain Controller (`AST-001`):** Manages authentication and access control for all 150 employees. If compromised, attackers gain full control over the corporate network.
* **Ticket Booking & Reservation System (`AST-002`):** The primary source of airline revenue. Any downtime stops ticket sales, and any manipulation affects customer trust.
* **Customer PII & Payment Database (`AST-003`):** Holds sensitive passenger information. A breach violates data protection regulations and causes severe reputational damage.
* **Corporate LAN & Core Network (`AST-004`):** Connects all departments and servers. A network outage halts all corporate IT operations.
* **Finance & Payroll Database (`AST-006`):** Contains sensitive financial records and payroll data. Unauthorized modification or leakage leads to direct financial loss and fraud.
* **Flight Scheduling & Dispatch System (`AST-008`):** Crucial for coordinating flights and crew. Any disruption delays operations.

### High Criticality Assets
* **Departmental Shared Folders (`AST-005`):** Central repository for departmental files. Weak permissions can lead to unauthorized access (e.g., an employee viewing HR or Finance files).
* **HR Employee Records (`AST-007`):** Contains personal employee data that requires strict confidentiality.
* **Corporate Workstations — Booking, HR, Finance, Executives (`AST-009`, `AST-010`, `AST-012`):** Endpoints used to access critical systems. They are the primary entry points for phishing and malware.
* **Internal DNS Server (`AST-011`):** Required for Active Directory (`skyhorizon.local`) and internal service resolution.
* **Corporate Email System (`AST-013`):** Essential for communication and a common target for social engineering/phishing.

### Medium & Low Criticality Assets
* **IT Helpdesk Ticketing Tool (`AST-014` - Medium):** Helpful for tracking support requests, but IT can temporarily operate via phone/email if it goes down.
* **Office Printers & Scanners (`AST-015` - Low):** Standard office hardware with low direct impact on core security or operations.