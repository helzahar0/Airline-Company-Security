# Departments & Organizational Structure

## 1. Department Breakdown

SkyHorizon Airlines consists of **6 core departments** with a total of **150 employees** within the Corporate IT scope:

| # | Department | Headcount | Primary Functions & Responsibilities |
| :--- | :--- | :---: | :--- |
| 1 | **Executive Management** | 5 | Strategic decision-making, corporate governance, regulatory compliance, and overall company oversight (CEO, COO, CFO, CISO, Legal). |
| 2 | **IT & Cybersecurity** | 15 | Managing corporate network, Active Directory, servers, workstations, helpdesk support, and implementing security controls. |
| 3 | **Booking & Customer Service** | 50 | Handling flight reservations, ticket modifications, cancellations, and customer inquiries via phone, email, and web portals. |
| 4 | **Human Resources (HR)** | 15 | Recruitment, employee onboarding/offboarding, payroll coordination, and maintaining confidential employee records. |
| 5 | **Finance & Accounting** | 20 | Managing corporate budgets, ticket revenue reconciliation, vendor payments, auditing, and financial reporting. |
| 6 | **Flight Operations & Ground Staff** | 45 | Flight scheduling, crew coordination, baggage handling systems, and airport gate operations. |
| **Total** | **6 Departments** | **150** | |

## 2. Organization Chart

Below is the hierarchical structure of SkyHorizon Airlines. *(To export as `Organization_Chart.png`, copy the Mermaid code below into [mermaid.live](https://mermaid.live/) and download as PNG).*

```mermaid
graph TD
    CEO[Executive Management<br/>5 Employees] --> IT[IT & Cybersecurity<br/>15 Employees]
    CEO --> HR[Human Resources<br/>15 Employees]
    CEO --> FIN[Finance & Accounting<br/>20 Employees]
    CEO --> OPS[Flight Operations & Ground Staff<br/>45 Employees]
    CEO --> BKG[Booking & Customer Service<br/>50 Employees]

    IT --> IT1[System & AD Admins]
    IT --> IT2[Security & Helpdesk]
    BKG --> BKG1[Reservation Agents]
    BKG --> BKG2[Customer Support]
    OPS --> OPS1[Flight Scheduling]
    OPS --> OPS2[Ground Operations]
```