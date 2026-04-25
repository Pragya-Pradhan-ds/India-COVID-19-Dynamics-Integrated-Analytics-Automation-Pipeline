# 🛡️ Sentinel-Cov: Automated Intelligence & Risk Orchestration
### Leveraging n8n, Groq LLaMA 3.3, and Slack for Autonomous Pandemic Monitoring

---

## 🚀 The Vision
In high-pressure healthcare environments, manual data monitoring is the bottleneck of effective response. **Sentinel-Cov** is an end-to-end automation pipeline designed to eliminate human latency. By merging **Generative AI** with **Workflow Orchestration**, the system transforms raw CSV datasets into real-time executive summaries and emergency Slack alerts.

---

## 🚩 The Challenge
* **Information Overload:** Monitoring pandemic metrics across diverse states is labor-intensive.
* **Latency:** Manual report generation often lags behind real-time data spikes.
* **Risk Blindness:** Critical thresholds (positivity rates/vaccination dips) can be overlooked in dense spreadsheets.

---

## ✅ The Solution
* **Autonomous Scheduling:** The n8n engine triggers a data-pull every morning at 9 AM IST.
* **LLM-Driven Insights:** LLaMA 3.3 (via Groq) acts as a virtual analyst to interpret trends.
* **Smart Alerting:** Boolean logic filters AI outputs to distinguish between "Baseline Status" and "High-Risk Anomalies."
* **Instant Delivery:** Automated Slack dispatches keep stakeholders informed without opening a single file.

---

## 🛠️ Architecture & Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Orchestrator** | n8n (Self-Hosted) | Workflow logic and node management |
| **Brain** | Groq AI (LLaMA 3.3-70b) | Natural Language Processing & Trend Analysis |
| **Messaging** | Slack API | Real-time incident reporting |
| **Data Layer** | CSV / Local Disk | Historical and daily COVID-19 records |

---

## 🔄 Pipeline Logic (The n8n Flow)
The workflow is engineered across **10 specialized nodes** to ensure data integrity:

1.  **Chronos Trigger:** Initiates the sequence daily at 09:00 AM (Asia/Kolkata).
2.  **Ingestion:** Reads the local `covid_eda_task4.csv` file.
3.  **Parser:** Converts binary CSV data into actionable JSON objects.
4.  **Data Sculptor (JS):** Uses custom JavaScript to slice the top 10 rows and format them for the LLM.
5.  **Neural Analyst (Groq):** A POST request sends the formatted string to LLaMA 3.3 for a 200-word executive summary.
6.  **Report Engine:** Encapsulates the AI response into a timestamped `.txt` document.
7.  **Risk Heuristics:** A custom code node scans for "Rising," "High Positivity," or "Low Vaccination" keywords.
8.  **The Sentinel (IF Node):** Branches the workflow based on the "HIGH" or "LOW" risk score.
9.  **Notification Layer:**
    * 🔴 **High Alert:** Urgent Slack notification with specific risk flags.
    * 🟢 **Normal:** Routine status update for team awareness.
10. **Archival:** Writes the final intelligence report back to the disk for audit trails.

---

## 🧠 Intelligence Workflow: Data to Alert
* **Step A: Raw Input** – The system digests state-wise metrics including Confirmed, Deaths, and Recovered counts.
* **Step B: The AI Prompt** – *"You are a Senior Epidemiologist. Summarize the following data, identifying any alarming trends or regional spikes."*
* **Step C: Logic-Based Filtering** – If the AI output contains "Rising Cases", the Risk Calculator triggers a **TRUE** state, escalating the Slack message from a "Daily Update" to an "Emergency Alert."

---

## 💡 Why This Project? (Interview FAQ)
* **Why Groq AI?** It offers sub-second inference speeds and a generous free tier for LLaMA 3.3, making it superior to OpenAI for high-frequency student projects.
* **The Power BI Connection:** While Power BI provides a visual dashboard for manual exploration, this n8n pipeline provides automated action. They work together as a **"Look and Act"** ecosystem.
* **Production Readiness:** In a live environment, this would replace the local CSV with a live API (like MoHFW), providing a 24/7 autonomous monitoring system.

---

## 🏁 Quick Start
1.  **Deploy n8n:** `npm install -g n8n && n8n start`
2.  **API Keys:** Secure your Groq API key and Slack Bot Token.
3.  **Import:** Load the `sentinel_workflow.json` into your n8n instance.
4.  **Configure:** Update the file path node to point to your local dataset.

---
**Developed by [Pragya Pradhan](https://github.com/your-github-handle)**
