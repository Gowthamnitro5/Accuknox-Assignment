# Product Management Assignment: Cloud Posture Dashboard

**Submitted by:** Gowtham BS  
**Role:** Product Management Trainee  
**Submission For:** AccuKnox  

### 🎥 [Click Here to Watch the Video Walkthrough](https://drive.google.com/file/d/1QpwG7K2R0gTobVXS504DLsDWGdy_76XA/view?usp=sharing)
*(Duration: 3 mins)*
---

## 1. Problem Statement & User Persona

### The Challenge: Visibility Sprawl & Alert Fatigue
As organizations scale across multi-cloud environments (AWS, Azure, GCP), security teams lose the ability to see their true risk posture in real-time. Native cloud consoles are fragmented, leading to **"Visibility Sprawl."**

Consequently, security engineers are inundated with thousands of low-fidelity alerts daily. They struggle to answer the most critical question: *"Out of these 5,000 alerts, which 5 will cause a data breach today?"*

### User Persona: Alex, Senior Cloud Security Engineer (DevSecOps)
*   **Role:** Responsible for the security of 50+ cloud accounts managed by distributed DevOps teams.
*   **Goals:**
    *   **Unified Visibility:** Needs a "Single Pane of Glass" without logging into ten different consoles.
    *   **Prioritization:** Needs to know instantly which risks are "Critical" (e.g., Internet-facing) vs. "Low" (e.g., missing tag).
    *   **Rapid Remediation:** Wants to fix issues quickly (Auto-fix) or route them to Jira without friction.
*   **Frustrations:** False positives, lack of context on *why* an alert matters, and context-switching between tools.

---

## 2. Proposed Solution (Wireframes)

### Screen 1: The Unified Command Dashboard
*Goal: Provide immediate situational awareness and answer "How secure are we right now?"*

![Unified Dashboard](images/dashboard_overview.png)
**Design Logic:**
*   **Health Score:** Placed top-left to ground the user immediately in the overall status.
*   **Critical Risk Counter:** Large, red indicators focusing on "fires to fight today."
*   **Drift Indicators:** Shows percentage change (-4%) to instill urgency.

### Screen 2: Misconfiguration Explorer
*Goal: Allow deep slicing and dicing of data to find specific problems.*

![Explorer View](images/explorer_view.png)
**Design Logic:**
*   **Sticky Filter Bar:** Allows users to maintain context (e.g., "Production Only") while browsing.
*   **Normalized Data:** Displays AWS, Azure, and GCP assets side-by-side with a standardized Severity score.
*   **Bulk Actions:** "Suppress" and "Bulk Fix" buttons added to directly address alert fatigue.

### Screen 3: Investigation & Context
*Goal: visual proof of exploitability to reduce false positive investigation time.*

![Detail View](images/detail_view.png)
**Design Logic:**
*   **Attack Path Visualization:** A graph showing *Internet → Gateway → Target*. This proves the risk is real.
*   **Remediation Options:** Offers both a "Manual CLI Command" for transparency and an "Auto-Fix" button for speed.

---

## 3. Strategy & Prioritization

### Key Features
1.  **Unified Normalization Engine:** A backend layer that ingests data from multiple clouds and standardizes severity (e.g., mapping "GCP High" and "AWS Critical" to a single AccuKnox standard).
2.  **Contextual Attack Graphs:** Visualizing the network path to differentiate actual exposure from theoretical risk.
3.  **One-Click Remediation:** Bridging the gap between detection and fix.

### Prioritization (MoSCoW Framework)

| Priority | Feature Set | Reasoning |
| :--- | :--- | :--- |
| **Must Have (MVP)** | • Multi-cloud Asset Ingestion<br>• Normalized Severity Scoring<br>• Basic Filtering | We must solve "Visibility" before "Automation." If the data is missing or messy, the user loses trust immediately. |
| **Should Have (V1.5)** | • Visual Attack Path (Screen 3)<br>• Jira/ServiceNow Integration<br>• Alert Suppression Logic | These are high-value differentiators. The Attack Path specifically solves the "Context" problem. |
| **Could Have (V2.0)** | • "Ask Ada" AI Copilot<br>• Cost of Risk Estimation<br>• GitOps Integration | AI is a powerful trend, but for a security engineer, **accuracy** is more important than a chatbot in the early stages. |

---

## 4. Success Metrics (KPIs)

To measure the effectiveness of this dashboard, we will track:

1.  **Mean Time to Remediate (MTTR):** The time from "Alert Created" to "Alert Resolved." (Target: Decrease by 30%).
2.  **Triage Efficiency:** The percentage of Critical Alerts acted upon (Fixed/Suppressed) within 24 hours.
3.  **Dashboard Engagement:** Daily Active Users (DAU) interacting with the "Filter" and "Remediation" actions, ensuring the tool is not just a passive monitor.

---

## 5. Development Action Items
*Technical considerations identified for the Engineering Team:*

1.  **API Throttling Strategy:**
    *   *Challenge:* Scanning 100+ cloud accounts simultaneously can hit AWS/Azure rate limits.
    *   *Action:* Implement a queue-based throttling mechanism and caching layer to ensure the dashboard loads in <2 seconds.
2.  **Drift Detection Logic:**
    *   *Challenge:* Distinguishing between a "New" alert and an "Existing" one.
    *   *Action:* Build a worker service that compares `Scan_State_T1` vs `Scan_State_T2` to accurately calculate alert age.
3.  **Flexible Schema Design:**
    *   *Challenge:* Different clouds have different asset attributes.
    *   *Action:* Use a NoSQL approach (e.g., Document Store) for the Asset Inventory to allow easy ingestion of new cloud services without schema migrations.
