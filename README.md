**AI-Powered SOC Phishing & IOC Triage Pipeline (n8n + Google Gemini)**

An automated Tier-1 Security Operations Center (SOC) triage workflow built in **n8n**. This pipeline ingests suspicious email and IP indicators, enriches them with live threat intelligence from **AbuseIPDB**, uses **Google Gemini** with a **Structured Output Parser** to assess threat severity, sends instant **Telegram** alerts for High/Critical threats, and logs Low/Medium alerts to **Google Sheets** for auditing.

**Problem Statement**

Tier-1 SOC analysts spend significant time manually looking up IP reputations, inspecting sender domains for typosquatting, and writing triage summaries. This workflow automates external threat enrichment, AI-assisted risk scoring, and severity-based alert routing in seconds—preventing alert fatigue while maintaining a complete audit trail.


**Workflow Architecture**

<img width="1051" height="394" alt="image" src="https://github.com/user-attachments/assets/daebbdc9-5326-414c-8db8-4d5c2e9f14fb" />


**Pipeline Overview**

1. **Alert Ingestion (On form submission)**: Simulates a phishing report intake interface capturing Sender Email, Suspicious IP, and Email Subject or Snippet.

2. **Threat Intelligence Enrichment (HTTP Request**): Queries the **AbuseIPDB APIv2** endpoint (GET /api/v2/check) to retrieve live abuseConfidenceScore, totalReports, isp, and countryCode.
3. 
4. **AI Triage & Structured Parsing (Basic LLM Chain + Google Gemini + Structured Output Parser)**:
	• Acts as a grounded Tier-1 SOC Analyst evaluating both the email indicators and AbuseIPDB telemetry.

	• Enforces a strict JSON output schema **(verdict, severity, confidence_score, summary, recommended_action)**.

6. **Severity-Based Routing (If Node**): Evaluates {{ $json.output.severity }} to separate urgent threats (High / Critical) from lower-risk events.

7. **True Branch — Urgent Escalation (Telegram)**: Dispatches a formatted real-time incident alert directly to a SOC Telegram chat.

8. **False Branch — Audit Logging (Google Sheets)**: Appends Low and Medium triage verdicts as structured rows in Google Sheets for tracking and reporting without causing alert fatigue.


**Step-by-Step Implementation**

**Step 1: Suspicious Alert Intake (On form submission)**

a. Configured an n8n Form Trigger ("SOC Suspicious Alert Triage") to standardize incoming alert parameters (Sender Email, Suspicious IP, and Email Subject or Snippet) and validated the payload using a simulated typosquatted phishing test case (paypa1-support.com).

<img width="1195" height="757" alt="image" src="https://github.com/user-attachments/assets/2b665ad1-33d6-465a-bbac-7d7b43d14e58" />

<img width="876" height="638" alt="image" src="https://github.com/user-attachments/assets/4e0edcaf-4ed5-4c74-953c-4f24e670c623" />

<img width="1861" height="208" alt="image" src="https://github.com/user-attachments/assets/d2c4e240-cc80-472f-a9cd-fb6b62b87401" />


**Step 2: IP Threat Intelligence Lookup (HTTP Request)**

a. Connected an HTTP Request node pointing to https://api.abuseipdb.com/api/v2/check with:
• Query Parameters: ipAddress (mapped dynamically from the form) and maxAgeInDays=90.
• Headers & Authentication: Accept: application/json and the AbuseIPDB API key stored securely inside an n8n Header Auth Credential.

<img width="1848" height="838" alt="image" src="https://github.com/user-attachments/assets/5c17074d-cf39-4e43-8a45-46c675c7c2e8" />


**Step 3: AI Risk Assessment & JSON Schema Enforcement (Basic LLM Chain)**

a. Connected Google Gemini Chat Model (gemini-2.5-flash) and a Structured Output Parser to the Basic LLM Chain. Grounded the system prompt strictly on the provided email and AbuseIPDB telemetry so downstream nodes receive reliable JSON keys rather than unstructured prose.

<img width="402" height="131" alt="image" src="https://github.com/user-attachments/assets/66b3463f-8753-49f4-9988-697f53a97469" />

<img width="966" height="361" alt="image" src="https://github.com/user-attachments/assets/7621e6c3-7314-40b7-ad9b-0e19c789b448" />

<img width="375" height="205" alt="image" src="https://github.com/user-attachments/assets/cf1a4660-ddaf-4d8f-bc4c-614f34d8f1cc" />

<img width="1202" height="574" alt="image" src="https://github.com/user-attachments/assets/55c8d1a8-c273-4c3e-abb3-2bf9fc8f64a3" />

<img width="1078" height="574" alt="image" src="https://github.com/user-attachments/assets/2a880f58-510b-45d3-9d3d-6ffee5668103" />


**Step 4: Conditional Severity Routing (If Node)**

a. Added an If node checking whether {{ $json.output.severity }} equals High (or Critical) to split urgent escalations from routine audit logs.

<img width="1254" height="540" alt="image" src="https://github.com/user-attachments/assets/fc6dd328-5ae6-437f-ba22-905054c1ab15" />

**Step 5: True Branch — Instant SOC Alert (Telegram)**

a. Connected a Telegram (Send a text message) node to the True branch to notify analysts immediately with the severity level, verdict, confidence score, summary, and recommended containment action.

<img width="634" height="308" alt="image" src="https://github.com/user-attachments/assets/2c050f84-f05b-47cf-ba62-f0149ad9d1d1" />

<img width="728" height="865" alt="image" src="https://github.com/user-attachments/assets/9afebf22-d508-4951-b030-365a1e9d8d9b" />

<img width="1420" height="1264" alt="image" src="https://github.com/user-attachments/assets/4d801f2f-5d91-46ca-8a1a-fcf008d2b36f" />



**Step 6: False Branch — Low/Medium Audit Log (Google Sheets)**

a. Connected a Google Sheets (Append Row) node to the False branch so lower-severity triage outputs are automatically recorded in a tracking spreadsheet for historical visibility.

<img width="699" height="551" alt="image" src="https://github.com/user-attachments/assets/fe72d543-28a9-4fe3-bd03-2d5e46db45dd" />


**Engineering & Troubleshooting Lessons**

• **API Endpoint vs. Web Frontend**: Ensured API calls target the dedicated JSON endpoint (https://api.abuseipdb.com/api/v2/check) rather than the web frontend to avoid HTML/Cloudflare 403 responses.

• **Schema Precision**: Verified exact field names (catching trailing whitespace in form keys) so dynamic expressions resolve cleanly.

• **Model-Agnostic Orchestration**: Kept task instructions inside Basic LLM Chain and output rules inside Structured Output Parser, decoupling the SOC logic from the underlying LLM provider.

**How to Use This Workflow**

1. Download the ai-soc-phishing-triage.json file from this repository.

2. Open n8n, create a new workflow, click the top-right menu (...), and select Import from File.

3. Add your own credentials for AbuseIPDB (Header Auth), Google Gemini (Google AI Studio API Key), Telegram Bot, and Google Sheets (OAuth2).

4. Update the Telegram Chat ID and target Google Sheet, then run a test submission via the Form Trigger.

**Security & Privacy Practices Applied**

• **Credential Isolation:** Replaced hardcoded API headers with encrypted n8n credentials and rotated test keys prior to documentation.

• **Prompt Grounding:** Constrained the LLM prompt to evaluate only supplied telemetry and indicators to minimize hallucinated threat assessments.
