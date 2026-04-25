# 🤖 COVID-19 Automated Risk Alert & Reporting System
### n8n + Groq GenAI Automation Workflow

---

## 📌 Automation Problem Statement

Manual analysis of COVID-19 data is time-consuming and requires constant human intervention. Delays in identifying risk conditions like rising cases, high positivity rates, or low vaccination coverage can lead to poor decision-making.

**The Problem:**
- COVID data needs daily monitoring across multiple states
- Manually reading CSV and writing summaries takes significant time
- Risk alerts for rising cases can be missed without automation
- No automated reporting or alert system exists for the team

**The Solution:**
- n8n reads COVID CSV automatically every day at 9AM IST
- Groq AI (LLaMA 3.3-70b) analyzes the data and generates a summary
- IF/ELSE logic detects risk conditions automatically
- 🔴 HIGH ALERT or 🟢 NORMAL status sent to Slack instantly
- Report saved as text file for record keeping
- Zero manual intervention required

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| n8n (Self Hosted) | Workflow Automation |
| Groq AI (LLaMA 3.3-70b) | GenAI Summary & Analysis |
| Slack API | Alert & Report Delivery |
| COVID-19 CSV Dataset | Data Source |

---

## 🔄 n8n Workflow Steps

### Complete Workflow Diagram:











## 🚩 The Challenge
* **Information Overload:** Monitoring pandemic metrics across diverse states is labor-intensive.
* **Reporting Latency:** Manual analysis often lags behind real-time data spikes.
* **Risk Blindness:** Critical thresholds (positivity rates/vaccination dips) can be overlooked in dense spreadsheets without active monitoring.

---

## ✅ The Solution
* **Autonomous Scheduling:** The n8n engine triggers a data-pull every morning at 09:00 AM IST.
* **LLM-Driven Insights:** LLaMA 3.3 (via Groq) acts as a virtual analyst to interpret complex trends.
* **Heuristic Risk Detection:** Custom JavaScript nodes filter AI outputs to distinguish between "Baseline Status" and "High-Risk Anomalies."
* **Instant Delivery:** Automated Slack dispatches keep stakeholders informed without opening a single file.

---

## 🛠️ Tech Stack & Architecture

| Tool | Purpose |
| :--- | :--- |
| **n8n (Self-Hosted)** | Workflow Automation & Orchestration |
| **Groq AI (LLaMA 3.3-70b)** | GenAI Summary & Advanced Trend Analysis |
| **Slack API** | Real-time Alert & Report Delivery |
| **COVID-19 Dataset** | CSV-based Historical and Daily Records |

---

## 🔄 Pipeline Logic (The n8n Flow)
The workflow is engineered across specialized nodes to ensure data integrity:

1.  **Chronos Trigger:** Initiates the sequence daily at 09:00 AM (Asia/Kolkata).
2.  **Ingestion & Parsing:** Reads the local CSV file and converts binary data into structured JSON rows.
3.  **Data Sculptor (JS):** A custom Code Node that slices the top 10 rows and formats them into clean text for LLM consumption.
4.  **Neural Analyst (Groq):** A POST request sends the formatted data to LLaMA 3.3 for a 200-word executive summary.
5.  **Report Engine:** Encapsulates the AI response into a timestamped, professional `.txt` document.
6.  **Risk Heuristics:** A custom code node scans for "Rising," "High Positivity," or "Low Vaccination" keywords to calculate an **Overall Risk Score**.
7.  **The Sentinel (IF Node):** Branches the workflow based on "HIGH" or "LOW" risk conditions.
8.  **Notification Layer:** * 🔴 **High Alert:** Urgent Slack notification with specific risk flags.
    * 🟢 **Normal:** Routine status update for team awareness.
9.  **Archival:** Writes the final intelligence report back to the disk for audit trails.

---

## 🧠 Intelligence Workflow: Data to Alert
* **Step A: Raw Input** – The system digests state-wise metrics including Confirmed, Deaths, and Recovered counts.
* **Step B: The AI Prompt** – *"You are a COVID data analyst. Provide brief summary, key trends and alerts in under 200 words."*
* **Step C: Logic-Based Filtering** – If the AI output detects "Rising Cases", the Risk Calculator triggers a **TRUE** state, escalating the Slack message to an "Emergency Alert."

---

## 💡 Why This Project? (Interview FAQ)
* **Why Groq AI?** It offers sub-second inference speeds and high-performance LLaMA 3.3 access, which is more efficient for high-frequency automation pipelines.
* **The Power BI Connection:** While Power BI provides a visual dashboard for human exploration, this n8n pipeline provides automated action. They work together as a **"Look and Act"** ecosystem.
* **Production Readiness:** In a live environment, the CSV input would be replaced by a live API, providing a 24/7 autonomous monitoring system.

---

## 🏁 Quick Start
1.  **Deploy n8n:** `npm install -g n8n && n8n start`
2.  **API Keys:** Secure your Groq API key and Slack Bot Token.
3.  **Import:** Load the `covid_workflow.json` into your n8n instance.
4.  **Configure:** Update the "Read File" node path to your local directory.

---
**Developed by [Pragya Pradhan](https://github.com/your-username)**
