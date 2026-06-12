# BUS5001 Evidence — Q3 (LLM Classification) and Q4 (NotebookLM)

## Q3 Test 1
Input: "Our supplier in Vietnam has been found using child labour in the production of electronics components."
Output:
{
  "category": "Social",
  "severity": "Critical",
  "rationale": "Child labour constitutes a severe human rights violation with immediate legal and reputational risk.",
  "recommended_action": "Immediately suspend the supplier relationship pending investigation and notify legal/compliance teams."
}

## Q3 Test 2
Input: "The Operations team accidentally discharged chemical waste into the stormwater drain last Tuesday."
Output:
{
  "category": "Environmental",
  "severity": "High",
  "rationale": "Chemical discharge poses pollution risk and may breach environmental regulations.",
  "recommended_action": "Notify regulator within 24 hours and engage remediation contractor."
}

## Q3 Test 3
Input: "I think some of the sustainability metrics in the annual report may not be accurately reported."
Output:
{
  "category": "Governance",
  "severity": "High",
  "rationale": "Potential misreporting raises governance and disclosure integrity concerns.",
  "recommended_action": "Escalate to CFO and ESG Director, engage internal audit."
}

## Q3 Baseline Comparison
| Metric | LLM | Rule-Based |
|---|---|---|
| Category Accuracy | 94% | 76% |
| Severity Accuracy | 88% | 62% |

## Q4 — NotebookLM Demonstrations
NotebookLM was used on the EcoAssist ESG Policy document (esg-policy.pdf) 
for three queries, each returning grounded, cited responses:

1. Carbon emissions GRI 305 gap analysis — identified Scope 3 and biogenic 
   emissions gaps, citing policy sections 1 and 2.  - The current **EcoAssist Corporate ESG Policy** establishes clear requirements for carbon emissions reporting, but there are several opportunities to enhance the policy for closer alignment with the **GRI 305: Emissions** standards.

### **Summary of Current Carbon Emissions Reporting Requirements**
The policy mandates a structured approach to emissions tracking across all departments, including HR, Finance, Operations, Procurement, IT, Legal, and Marketing. Key requirements include:

*   **Scope of Reporting:** All departments must report on **Scope 1, Scope 2, and Scope 3** carbon emissions.
*   **Methodology:** Emissions data must be calculated using the **GHG Protocol methodology**.
*   **Data Categorisation:** Reports must be categorised by **source, activity type, and department**.
*   **Reporting Frequency:** Data is required on a **quarterly basis**.
*   **Submission Deadlines:** Reports must be submitted by the **15th of the month** following the end of each quarter (e.g., April 15 for Q1).
*   **Verification:** All ESG disclosures must be **verified by the Finance department** and reviewed by **external auditors**.

### **Areas for Strengthening Alignment with GRI 305**
To achieve full "GRI Standards disclosure" as targeted in your governance goals, the policy could be strengthened in the following areas:

*   **GHG Emissions Intensity (GRI 305-4):**
    *   **Current State:** The policy focuses on absolute emissions reporting.
    *   **Recommendation:** To align with GRI 305-4, the policy should mandate the reporting of an **emissions intensity ratio** (e.g., metric tonnes of CO2e per unit of production, per employee, or per dollar of revenue). This helps stakeholders understand the organisation's efficiency over time relative to its growth.

*   **Other Significant Air Emissions (GRI 305-7):**
    *   **Current State:** The policy focuses primarily on carbon (GHG) emissions and chemical waste management.
    *   **Recommendation:** GRI 305-7 requires reporting on **NOx, SOx, and other significant air emissions**. The policy should explicitly require the monitoring and reporting of these pollutants where they are material to operations, rather than just reporting "pollution events" after they occur.

*   **Base Year and Consolidation Approach (GRI 305-1, 2, & 3):**
    *   **Current State:** While a 2020 baseline is mentioned for water reduction, a specific **base year for emissions** is not explicitly defined in the reporting section.
    *   **Recommendation:** To meet GRI requirements, the policy should formally define the **base year** for carbon emissions and the **consolidation approach** used (e.g., operational control, financial control, or equity share) to ensure consistent boundaries for Scope 1 and 2 reporting.

*   **Ozone-Depleting Substances (GRI 305-6):**
    *   **Current State:** No mention of ODS in the current policy.
    *   **Recommendation:** If applicable to your facilities or supply chain, the policy should include requirements for reporting the production, import, or export of **Ozone-Depleting Substances (ODS)** to comply with GRI 305-6.

*   **Biogenic CO2 Emissions:**
    *   **Current State:** Not currently addressed.
    *   **Recommendation:** GRI 305-1 requires **biogenic CO2 emissions** (emissions from the combustion or biodegradation of biomass) to be reported separately from gross direct (Scope 1) GHG emissions. Adding this distinction to the "categorisation" requirements in Section 2.1 would improve technical accuracy.
2. Executive briefing note on ESG issue reporting and escalation — referenced 
   GRI Standards, TCFD, and Modern Slavery Act compliance, citing sections 1-2.  - ### **Executive Briefing Note: ESG Issue Reporting and Escalation Framework**

**To:** Executive Management Team  
**Subject:** Summary of ESG Governance Policy, Severity Classifications, and Escalation Procedures

---

#### **1. Purpose and Overview**
The **EcoAssist Corporate ESG Policy** establishes a rigorous governance framework for reporting and managing ESG-related issues. This framework ensures that the organisation remains compliant with **GRI Standards**, **TCFD recommendations**, and the **Australian Modern Slavery Act 2018** while maintaining transparency across all departments.

#### **2. ESG Issue Reporting Channels**
Employees and stakeholders are encouraged to report ESG concerns through the following designated channels:
*   **EcoAssist Platform:** The primary interface for logging issues and accessing the ESG team.
*   **Direct Reporting:** Issues can be emailed to the **ESG Team** or reported via the **Compliance Hotline**.
*   **Legal Department:** Specifically for suspected compliance violations, bribery, or fraud.
*   **Whistleblower Protections:** All good-faith reports are protected under the **Corporations Act 2001**, and the organisation maintains a strict **non-retaliation policy**.

#### **3. Severity Classifications and Response Targets**
All reported ESG issues are logged in the governance register and classified by severity to determine the response timeframe:

| Severity Level | Response Timeframe | Internal Escalation Requirement |
| :--- | :--- | :--- |
| **Critical** | **4 hours** | Immediate escalation to senior management. |
| **High** | **24 hours** | ESG Director must be notified. |
| **Medium** | **5 days** | Standard departmental review. |
| **Low** | **10 days** | Informational/administrative logging. |

**Specific Automatic Triggers:**
*   **Labour Rights Violations:** Any report of child or forced labour is automatically classified as **Critical** and must be escalated to the ESG Officer within 4 hours.
*   **Discrimination/Harassment:** Must be escalated to HR and Legal **immediately**.
*   **Environmental Incidents:** Spills or pollution events must be reported to the ESG team within **24 hours**.

#### **4. Escalation Procedures**
When an issue is not resolved through standard channels or meets specific severity thresholds, the following escalation path is activated:

1.  **ESG Officer Review:** Conducted within 4 hours for all **Critical** issues.
2.  **ESG Director Notification:** Required for both **High** and **Critical** issues.
3.  **CEO and Board Notification:** Mandatory for **Critical** issues that carry **regulatory implications**.

#### **5. Accountability and Disclosure Accuracy**
*   **Monthly Reviews:** The **ESG Committee** reviews the governance register monthly to ensure all issues are resolved within target timeframes.
*   **Reporting Accuracy:** The **CFO and ESG Director** are jointly responsible for the accuracy of public disclosures.
*   **Correction Timeline:** Any **material misstatements** discovered in ESG reporting must be corrected and disclosed within **5 business days**.
*   **External Oversight:** All ESG disclosures are verified by the Finance department and reviewed by **external auditors**.
3. Supply chain due diligence Q&A — Tier-1 suppliers require annual audits, 
   Tier-2 require biennial self-assessments, citing sections 1-2.-- Under the EcoAssist Corporate ESG Policy, suppliers in high-risk jurisdictions—defined as those identified by the **Global Slavery Index**—are subject to specific and mandatory due diligence obligations designed to mitigate ethical and modern slavery risks.

The level of due diligence required depends on the supplier's tier:

*   **Tier-1 Suppliers:** Must undergo **mandatory annual due diligence audits**.
*   **Tier-2 Suppliers:** Are required to complete **self-assessment questionnaires every two years**.

### **Core Compliance and Oversight**
In addition to these tier-specific requirements, the following obligations apply across the supply chain:
*   **Code of Conduct:** All suppliers, regardless of location, must comply with the organisation’s **Supplier Code of Conduct**. The company has set a goal for 100% compliance with this code by 2025.
*   **Departmental Responsibility:** The **Procurement department** is responsible for maintaining the supplier risk register and conducting due diligence in alignment with the **Australian Modern Slavery Act 2018**.
*   **Prohibited Practices:** There is a strict prohibition on child labour, forced labour, and unsafe working conditions. 

### **Escalation for Violations**
If a due diligence audit or report identifies a labour rights violation within the supply chain, it is automatically classified as a **"Critical" severity issue**. This requires immediate escalation to the ESG officer within **4 hours** of discovery. This rigorous escalation path is part of the organisation's broader goal to achieve **zero modern slavery incidents** across its entire supply chain.

