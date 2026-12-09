# Threat Analysis & Risk Methodology — SkyHorizon Airlines

## 1. Risk Scoring Methodology
To ensure consistent and objective risk evaluation, SkyHorizon Airlines uses a **5×5 Quantitative Risk Matrix**:

$$\text{Risk Score} = \text{Likelihood (1–5)} \times \text{Impact (1–5)}$$

### Likelihood & Impact Scale
* **1 — Very Low:** Rare occurrence / Negligible operational impact.
* **2 — Low:** Unlikely / Minor inconvenience.
* **3 — Medium:** Possible / Moderate disruption or data exposure.
* **4 — High:** Likely / Significant financial, legal, or operational damage.
* **5 — Very High:** Almost certain / Catastrophic halt to operations or major breach.

### Risk Level Bands
| Risk Score | Risk Level | Required Action |
| :---: | :---: | :--- |
| **15 – 25** | **Critical** | Immediate remediation required (Priority 1). |
| **10 – 14** | **High** | Remediate in the short term (Priority 2). |
| **5 – 9** | **Medium** | Scheduled mitigation and monitoring (Priority 3). |
| **1 – 4** | **Low** | Accept or address during routine maintenance (Priority 4). |

---

## 2. Identified Threats (Aligned with Asset Inventory)

| Threat ID | Threat Name | Target Asset(s) | Attack Vector / Description |
| :--- | :--- | :--- | :--- |
| **THR-01** | **Phishing & Credential Harvesting** | `AST-009` (Booking PCs), `AST-012` (Email Server) | Attackers send spoofed emails (e.g., via SEToolkit) to trick employees into entering their AD credentials. |
| **THR-02** | **Unauthorized Internal Access** | `AST-007` (Departmental Shared Folders), `AST-008` (HR DB) | Employees or compromised accounts accessing restricted departmental folders due to weak NTFS/Share permissions. |
| **THR-03** | **Brute Force / Password Spraying** | `AST-001` (Active Directory DC), `AST-014` (Admin Accounts) | Automated login attempts against weak passwords when no account lockout policy is enforced. |
| **THR-04** | **SQL Injection / Data Exfiltration** | `AST-003` (Booking DB), `AST-004` (Customer PII & Payment) | Exploiting unvalidated inputs in booking/payment portals to extract passenger PII and financial records. |
| **THR-05** | **DDoS / Network Intrusion** | `AST-005` (Firewall & Core Switch), `AST-002` (DNS/DHCP) | Flooding corporate network interfaces or exploiting exposed management ports to disrupt connectivity. |
| **THR-06** | **Ransomware & Malware Infection** | `AST-010` (Finance PCs), `AST-011` (Executive Laptops) | Malicious payloads delivered via email attachments or unpatched software encrypting critical workstations. |
| **THR-07** | **Session Hijacking / XSS** | `AST-017` (HR Portal), `AST-018` (Helpdesk System) | Stealing active user sessions on internal web portals due to missing secure cookie flags. |
| **THR-08** | **Physical Theft / Unencrypted Devices** | `AST-019` (Ground Tablets), `AST-021` (Office Printers) | Loss or theft of mobile airport devices or interception of unencrypted print jobs. |