<div align="center">
 
# 🏡 AI-Powered Real Estate Lead Management System
 
**An intelligent, AI-powered real estate automation system built with n8n and Google Gemini. Automates the complete lead lifecycle — from enquiry capture and AI-driven qualification to representative assignment, human approval, personalised communication, automated follow-ups, and a chat assistant that answers questions about your leads.**
 
Three evolving workflow versions: **V1 Core Automation → V2 Advanced Lead Management → V3 RAG Lead Assistant (Chat with your leads).**
 
![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/database-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/communication-Gmail-EA4335?logo=gmail&logoColor=white)
![Slack](https://img.shields.io/badge/notifications-Slack-4A154B?logo=slack&logoColor=white)
![Status](https://img.shields.io/badge/status-V1%2C%20V2%20%26%20V3%20implemented-brightgreen)
 
</div>
 
---
 
## 📑 Table of Contents
 
1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [Solution](#-solution)
4. [Versions at a Glance](#-versions-at-a-glance)
5. [Version 3: RAG Lead Assistant](#-version-3-rag-lead-assistant-chat-with-your-leads)
6. [Tech Stack and Software Requirements](#-tech-stack-and-software-requirements)
7. [Applications and Use Cases](#-applications-and-use-cases)
8. [Getting Started](#-getting-started)
9. [Example Test Scenarios](#-example-test-scenarios)
10. [Challenges and Lessons Learned](#-challenges-and-lessons-learned)
11. [Known Limitations](#-known-limitations)
12. [Roadmap](#-roadmap)
13. [Security and Privacy](#-security-and-privacy)
14. [Documentation](#-documentation)
15. [Contributing](#-contributing)
16. [Author](#-author)
 
---
 
## 🔍 Overview
 
This project is an **AI-powered Real Estate Lead Management System** built using [n8n](https://n8n.io), Google Gemini, Google Sheets, Gmail, and Slack.
 
It automates the process of capturing real estate enquiries, understanding customer requirements, evaluating lead potential, assigning sales representatives, and managing customer communication.
 
Instead of relying on manual lead qualification and follow-ups, the system uses AI-driven decision-making and workflow automation to streamline the sales process. Version 3 adds a conversational layer on top, so staff can simply **ask questions in plain language** instead of searching through spreadsheets.
 
The project was developed in three iterations, with each version introducing additional automation and intelligence:
 
| Version | In one line |
|---|---|
| **V1 – Core Automation** | Automated enquiry capture, AI lead classification, customer emails, and team notifications |
| **V2 – Advanced Lead Management** | 0–100 AI lead scoring, intelligent representative assignment, human approval, automated follow-ups, interaction tracking, and analytics workflow |
| **V3 – RAG Lead Assistant** | A chat agent that reads the live Google Sheets data and answers questions about leads, reps, follow-ups and analytics, and can make small, confirmed changes through chat |
 
![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/eaa542c4eea2143b4c0bae9f68fc2828a0605704/screenshots/Version-2/v2-complete-workflow.png)
> 📷 **Demo:** See the [Version 2 workflow](screenshots/Version-2/01-v2-workflow-overview.png) and the [Version 3 RAG agent workflow](screenshots/Version-3/v3-rag-agent-workflow.png).
 
---
 
## ❗ Problem Statement
 
Real estate businesses receive enquiries from customers with different property preferences, budgets, locations, and buying timelines.
 
Managing these enquiries manually creates operational challenges. Sales teams must evaluate each customer, decide which leads deserve immediate attention, distribute enquiries among representatives, and remember to follow up consistently.
 
Without an organised system, valuable opportunities can be missed.
 
**Real estate teams need an intelligent solution that can evaluate incoming enquiries, prioritise potential customers, distribute leads efficiently, maintain communication records, and automate follow-ups while retaining human control over important decisions.**
 
| Pain Point | Impact |
|---|---|
| Manual lead qualification | Time-consuming evaluation of every enquiry |
| No consistent lead scoring | Difficult to identify high-potential customers |
| Uneven lead distribution | Some representatives receive more leads than others |
| Delayed customer communication | Potential customers lose interest |
| Missed follow-ups | Valuable sales opportunities are lost |
| No interaction history | Difficult to track customer engagement |
| Limited performance visibility | Hard to understand lead distribution and sales performance |
| Answers are buried in spreadsheets | Staff must open Google Sheets, filter rows and cross-check several tabs for simple questions |
 
---
 
## 💡 Solution
 
The system uses **n8n as the automation engine and Google Gemini as the AI decision-making layer** to automate different stages of the real estate sales process.
 
The solution follows three development stages:
 
- **V1:** Establishes the core lead capture, classification, communication, and notification pipeline.
- **V2:** Introduces advanced lead scoring, representative allocation, human approval, follow-up automation, and interaction tracking.
- **V3:** Adds a RAG-style chat assistant that retrieves live data from the Google Sheets and answers staff questions in seconds.
 
### Overall System Architecture
 
![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/4124f44061d11be54f35f2ec0032df4a0d1b871e/architecture-flow/Version-2-Architecture.png)
 
 
```mermaid
flowchart TD
    A["Customer Enquiry"] --> B["Google Sheets"]
    B --> C["n8n Lead Capture"]
    C --> D["Google Gemini AI Analysis"]
    D --> E["Lead Score and Category"]
    E --> F["Sales Representative Assignment"]
    F --> G{"Human Approval Required?"}
    G -->|Yes| H["Owner Approval"]
    G -->|No| I["Customer Communication"]
    H -->|Approved| I
    H -->|Rejected| J["Mark Lead On Hold"]
    I --> K["Slack Notifications"]
    I --> L["Google Sheets Updates"]
    L --> M["Interaction History"]
    M --> N["Automated Follow-Up"]
    N --> O["Follow-Up Approval / Email"]
    O --> P["Lead Tracking and Reporting"]
    B -.-> Q["V3: RAG Chat Assistant reads the same Sheets"]
    Q -.-> R["Staff get answers and confirmed updates in chat"]
```
 
### Core Automation Process
 
1. **Capture:** New customer enquiries are collected through Google Sheets.
2. **Analyse:** Google Gemini evaluates customer requirements and buying intent.
3. **Qualify:** Leads receive a category or numerical score depending on the workflow version.
4. **Assign:** Suitable sales representatives are selected based on relevant criteria.
5. **Approve:** High-value leads can be routed for owner approval before communication.
6. **Communicate:** Personalised customer emails and internal notifications are generated.
7. **Track:** Lead records, interactions, and representative workloads are updated.
8. **Follow Up:** Scheduled workflows identify leads due for follow-up and generate personalised messages.
9. **Report:** An analytics workflow summarises lead and sales performance.
10. **Ask (V3):** Staff chat with the RAG assistant to look up any lead, rep, follow-up or report without opening the spreadsheet.
 
---
 
## 🧭 Versions at a Glance
 
| Capability | V1 Core | V2 Advanced |
|---|---|---|
| Automated Enquiry Capture | ✅ | ✅ |
| Duplicate Processing Prevention | ✅ | ✅ |
| AI Lead Classification | ✅ | ✅ |
| Numerical Lead Scoring (0–100) | — | ✅ |
| Personalised Customer Emails | ✅ | ✅ |
| Internal Email Notifications | ✅ | ✅ |
| Slack Notifications | ✅ | ✅ |
| Automated Lead Assignment | — | ✅ |
| Workload-Based Assignment | — | ✅ |
| Human-in-the-Loop Approval | — | ✅ |
| Automated Follow-Up Scheduling | — | ✅ |
| AI-Generated Follow-Up Messages | — | ✅ |
| Follow-Up Approval | — | ✅ |
| Interaction History | — | ✅ |
| Representative Workload Tracking | — | ✅ |
| Priority Lead Management | ✅ | ✅ |
| Scheduled Analytics Workflow | — | ✅ |
 
**V3 is a companion workflow.** It runs alongside V2 and reads the same Google Sheet, so it does not replace anything above. Its extra capabilities are listed in the [Version 3 section](#-version-3-rag-lead-assistant-chat-with-your-leads).
 
### 🔵 Version 1: Core Automation
 
![V1 Workflow](screenshots/Version-1/02-workflow-Working.png)
 
**What it does:** The first version automates the initial lead management process. New enquiries are captured through Google Sheets, analysed using Google Gemini, and classified into High-Value, Medium-Value, Low-Value, and Cold categories.
 
The system generates personalised customer emails, sends internal notifications through Gmail and Slack, and updates the original lead records.
 
**Key Features:**
 
- Automated Google Sheets enquiry capture.
- AI-based lead classification.
- Personalised customer email generation.
- Internal email notifications.
- Slack team notifications.
- Lead ID generation.
- Duplicate processing prevention.
- Automated Google Sheets updates.
- Separate priority tracking for high-value leads.
 
**Best for:** Real estate teams looking to automate enquiry processing, lead qualification, and basic customer communication.
 
**File:** [`Version 1 Workflow`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/d6f8455069dc37e952b9e334ec8ceb4e51e3ade9/workflows/Lead-version-1.json)
 
### 🟣 Version 2: Advanced AI-Powered Lead Management
 
![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/eaa542c4eea2143b4c0bae9f68fc2828a0605704/screenshots/Version-2/v2-complete-workflow.png)
 
**What's new compared with V1:**
 
- **AI Lead Scoring:** Google Gemini evaluates enquiries across five factors and generates a numerical score from 0 to 100, along with reasoning and a personalised welcome email.
- **Advanced Lead Categorisation:** Parses AI-generated scoring results and determines lead categories and follow-up dates.
- **Intelligent Representative Assignment:** Retrieves sales representatives and selects the best match based on specialisation, location, and workload.
- **Workload-Based Distribution:** Considers representative workload when allocating new leads.
- **Human-in-the-Loop Approval:** High-value leads are routed to the owner for approval before customer communication. Rejected leads are marked on hold.
- **Personalised Communication:** Sends customer emails after the required approval process.
- **Automated Follow-Up Engine:** A daily 9 AM workflow identifies leads whose follow-up dates are due.
- **AI Follow-Up Generation:** Gemini generates personalised follow-up messages based on lead information.
- **Follow-Up Approval:** High-value follow-ups can be reviewed and approved before being sent.
- **Interaction History:** Records lead interactions and follow-up activity in Google Sheets.
- **Representative Workload Tracking:** Updates representative workload records.
- **Priority Lead Management:** Moves qualifying high-value leads into a dedicated Priority Leads sheet.
- **Slack Integration:** Sends assigned-representative notifications and daily reporting.
- **Analytics Workflow:** A scheduled 6 PM reporting workflow covering lead categories, average scores, follow-ups, wins, conversion rate, and representative performance. Results are saved to the Analytics sheet and posted to Slack.
 
**Best for:** Real estate teams looking for a more advanced sales workflow with AI-based qualification, representative allocation, human approval, and automated lead nurturing.
 
**File:** [`Version 2 Workflow`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/ceedbebe565f910312c0df84d62de0ecc11f3acd/workflows/Lead-Version-2.json)
 
**Implementation note:** The analytics-building Code node (`Build Analytics`) must be **active** (not deactivated) for the Analytics sheet and the Slack report to receive values.
 
---
 
## 🟢 Version 3: RAG Lead Assistant (Chat With Your Leads)
 
![V3 RAG Agent Workflow](https://github.com/krishchobe/real-estate-lead-management-automation/blob/94c2eb3c251d8a934fd27e4e29a8ab708fe07146/screenshots/Version-3-RAG/lead-rag.png)
 
### Why this version was built
 
By V2, all the lead data (scores, reps, follow-up dates, interaction history, priority leads and daily analytics) lived across five Google Sheets tabs. The automation was working, but **getting an answer still meant opening Google Sheets, filtering rows, and cross-checking several tabs by hand.**
 
Simple questions like *"What is the status of Rohan Mehta?"*, *"Which leads need a follow-up today?"* or *"Which rep has free capacity?"* took minutes of manual searching.
 
**V3 was built to make this easier for the user: ask a question in plain language and get a clear answer in seconds, without ever opening the spreadsheet.**
 
### What it does
 
The **Lead RAG Agent** is a chat assistant for the sales team. Every time someone asks a question, the workflow:
 
1. **Retrieves** fresh data live from all five Google Sheets tabs (Leads, Interactions, Sales_Reps, Priority_Leads, Analytics).
2. **Finds the relevant leads** in code, matching by name, email, phone or Lead ID, and remembers who was being discussed so follow-up questions like *"What is his budget?"* work.
3. **Calculates exact totals in code** (leads by category, status and rep, follow-ups due or overdue), so the AI never has to count.
4. **Generates the answer with Google Gemini**, using only the retrieved data, with a short suggested next step for each lead.
 
It can also **make small changes through chat, but only after the user confirms** (see below).
 
### How it works (node by node)
 
| Step | Node(s) | What it does |
|---|---|---|
| 1. Chat input | `Lead Chat` | Chat trigger where staff type their question (protected with basic authentication) |
| 2. Retrieve | `RAG Get Leads`, `RAG Get Interactions`, `RAG Get Reps`, `RAG Get Priority`, `RAG Get Analytics` | Reads all five Google Sheets tabs live on every question |
| 3. Build context | `Retrieve Context` | Code node: matches the leads in the question, remembers the previous lead, computes exact totals, lists follow-ups due, and prepares the data for the AI |
| 4. Answer | `RAG Agent` + `Gemini Model` + `Chat Memory` | Gemini answers only from the retrieved data, with short-term conversation memory |
| 5. Validate changes | `Check Change` | Code node: if the AI proposes a change, checks that the user really confirmed it, that the field is allowed, and that exactly one lead or rep matches |
| 6. Write back | `Lead Change` → `Write Lead`, `Rep Change` → `Write Rep` | Updates the Leads or Sales_Reps sheet |
| 7. Audit trail | `Log Entry` → `Write Log` | Records every chat change in the Interactions sheet |
| 8. Reply | `Chat Reply` | Sends the final answer back to the chat |
 
### Architecture
 
```mermaid
flowchart TD
    A["Staff asks a question in chat"] --> B["Read 5 Google Sheets tabs live"]
    B --> C["Retrieve Context: find leads, exact totals, follow-ups due"]
    C --> D["Gemini RAG Agent answers from the data only"]
    D --> E{"Change requested?"}
    E -->|No| F["Answer shown in chat"]
    E -->|Yes| G["Agent states old and new value and asks for yes"]
    G --> H["User replies yes"]
    H --> I["Check Change: validates confirmation, field and lead"]
    I --> J["Update Leads or Sales_Reps"]
    I --> K["Log change in Interactions"]
    J --> F
    K --> F
```
 
### Safe changes through chat
 
The assistant can update a lead's **Status**, **Category**, **Assigned Rep** or **Follow-Up Date**, add a **note** to a lead, and change a rep's **Active** status or **Max Leads**. Several safeguards keep this safe:
 
- **Two-step confirmation:** the agent first states the Lead ID, the old value and the new value, and nothing changes until the user replies `yes`.
- **Strict validation:** only allowed fields and allowed values are accepted (for example, Status must be Assigned, Follow-up Sent, On Hold, Closed, Won or Lost).
- **Exactly one match:** a change is applied only if exactly one lead or rep matches.
- **No deleting, no sending:** the agent cannot delete rows or send messages.
- **Prompt-injection protection:** text inside the spreadsheet is treated as information, never as instructions.
- **Full audit trail:** every chat change is written to the Interactions sheet.
 
### Example questions
 
| What it shows | Example question |
|---|---|
| Single lead summary | "Give me a full summary of Rohan Mehta: his score, status, assigned rep, budget, and what I should do next." |
| Daily priorities | "Which leads need a follow-up today, and which sales rep is handling each of them?" |
| Exact totals | "How many leads do we have in each category, and which rep has the most leads?" |
| Remembers context | "Tell me about Vikram Joshi." then "What is his budget and which rep has him?" |
| Rep capacity | "Which sales rep has the most free capacity right now?" |
| Priority leads | "Show me all our High-Value leads and what the next step is for each." |
| Analytics comparison | "How did the last few days look compared to each other?" |
| Confirmed change | "Change Vikram Joshi's status to On Hold." then reply `yes` |
 
### Screenshots
 
**Retrieval and answers**
 
![Capacity and priority leads answer](https://github.com/krishchobe/real-estate-lead-management-automation/blob/47012e59a8b3329a72ce6b4e11f5e7ed29726a5a/screenshots/Version-3-RAG/v3-chat-rep-capacity-and-priority-leads.png.png)
 
![Analytics answer](https://github.com/krishchobe/real-estate-lead-management-automation/blob/2bb840d6831afe04ad9cf51e3f57723152f0fa25/screenshots/Version-3-RAG/v3-chat-analytics-answer.png.png)
 
 
**File:** [`Version 3 Workflow`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/63cf40bc514eac9d6b7eb27e73fb59f4d5829dc4/workflows/Lead-Version-3-RAG-Agent.json)
 
---
 
## 🧰 Tech Stack and Software Requirements
 
### Tools and Their Role
 
| Tool | Purpose | V1 | V2 | V3 |
|---|---|:-:|:-:|:-:|
| [n8n](https://n8n.io) | Workflow automation and orchestration | ✅ | ✅ | ✅ |
| [Google Gemini](https://aistudio.google.com) | AI classification, scoring, message generation, and chat answers | ✅ | ✅ | ✅ |
| [Google Sheets](https://workspace.google.com/products/sheets/) | Lead database and workflow data management | ✅ | ✅ | ✅ |
| [Gmail](https://workspace.google.com/products/gmail/) | Customer emails and approval requests | ✅ | ✅ | — |
| [Slack](https://slack.com) | Internal team notifications and reporting | ✅ | ✅ | — |
| n8n Chat Trigger + AI Agent | Conversational interface with short-term memory | — | — | ✅ |
| JavaScript | Data processing and workflow logic through Code nodes | ✅ | ✅ | ✅ |
 
### Prerequisites
 
- An active **n8n** instance (cloud or self-hosted).
- A **Google Gemini API key** from Google AI Studio.
- A Google account with access to Google Sheets and Gmail.
- A Slack workspace and suitable credentials for Slack notifications.
- Configured Google Sheets for leads, representatives, interactions, priority leads, and reporting.
 
### Credentials Needed Per Version
 
| Version | Credentials to Create in n8n |
|---|---|
| V1 | Google Gemini, Google Sheets, Gmail, Slack |
| V2 | Google Gemini, Google Sheets, Gmail, Slack |
| V3 | Google Gemini, Google Sheets, HTTP Basic Auth (for the chat link) |
 
*Exact credentials and node configurations may vary depending on your n8n setup.*
 
---
 
## 🎯 Applications and Use Cases
 
- **Real Estate Agencies:** Automate customer enquiries and distribute leads among sales representatives.
- **Property Consultants:** Prioritise potential buyers based on their requirements and buying intent.
- **Sales Teams:** Track assigned leads, customer interactions, and follow-up schedules.
- **Property Developers:** Manage large volumes of enquiries across different property types and locations.
- **Real Estate Startups:** Reduce manual administrative work through automated customer communication and lead tracking.
- **Sales Operations:** Monitor representative workloads and organise high-value opportunities.
- **Sales Managers (V3):** Ask the chat assistant for lead status, follow-ups due, rep capacity and daily performance without opening any spreadsheet.
 
![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/e7887510dd6010770e0a82fed2aae497103233aa/screenshots/Version-2/v2-slack-notifications.png)
---
 
## 🚀 Getting Started
 
### 1. Import a Workflow
 
1. Clone or download this repository.
2. Open your n8n instance.
3. Create a **new blank workflow** for the version you want to run.
4. Import the corresponding JSON workflow file using **Import from File**.
5. Review the workflow nodes and configure the required credentials.
 
**Available Workflows:**
 
| Version | Workflow File |
|---|---|
| V1 | [`workflow-v1.json`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/d6f8455069dc37e952b9e334ec8ceb4e51e3ade9/workflows/Lead-version-1.json) |
| V2 | [`workflow-v2.json`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/ceedbebe565f910312c0df84d62de0ecc11f3acd/workflows/Lead-Version-2.json) |
| V3 | [`Lead-Version-3-RAG-Agent.json`](workflows/Lead-Version-3-RAG-Agent.json) |
 
### 2. Configure Google Gemini
 
1. Create an API key through [Google AI Studio](https://aistudio.google.com).
2. Add the Gemini credential in n8n.
3. Connect the credential to the relevant AI nodes.
4. Test the model responses and confirm that structured output is being parsed correctly.
 
### 3. Configure Google Sheets
 
Create and configure the spreadsheets required by the selected workflow.
 
For V2 and V3, these include:
 
- Lead records.
- Sales representative information.
- Interaction history.
- Representative workload.
- Priority Leads.
- Analytics records.
 
Make sure that the column names match the field mappings used by the imported workflow. All tabs live in **one Google Spreadsheet** and are found by their exact names: `Leads`, `Sales_Reps`, `Interactions`, `Priority_Leads`, `Analytics`.
 
### 4. Configure Gmail and Slack
 
- Connect your Gmail account for customer communication and owner approval requests.
- Configure Slack credentials and the required channel.
- Add the correct email recipients and Slack representative IDs.
- Test the notifications using sample enquiries before enabling live execution.
 
### 5. Activate and Test
 
1. Execute individual nodes to check their inputs and outputs.
2. Test the complete workflow using sample customer enquiries.
3. Verify lead classification, assignment, approval, email delivery, and Google Sheets updates.
4. Activate the workflow only after verifying the required configurations.
 
### 6. Run the V3 RAG Lead Assistant
 
1. Import the V3 workflow into its **own new workflow** (keep V2 untouched).
2. Point all five `RAG Get ...` nodes and the three write nodes at your spreadsheet, selecting each tab **From list**.
3. Attach your Gemini credential to `Gemini Model`.
4. Set a username and password in the `Lead Chat` basic-auth credential.
5. Open the chat, ask *"How many leads do we have in each category?"* and compare the answer with the sheet.
6. Test a change with a **test lead**: ask for a status change and reply `yes` to confirm.
 
**Note:** Each version should be imported and configured independently. Do not overwrite the existing workflow when testing a newer version.
 
---
 
## 🧪 Example Test Scenarios
 
Use sample customer enquiries to validate the system before connecting real customer data.
 
| Test Scenario | Expected Behaviour |
|---|---|
| New property enquiry | Lead is captured and assigned a Lead ID |
| Already processed enquiry | Duplicate processing check prevents repeated handling |
| High-potential customer | AI evaluates and assigns a high lead score |
| Different property requirements | AI analyses the enquiry and assigns a suitable category |
| Representative assignment | Best available representative is selected based on assignment criteria |
| High-value lead | Owner approval is requested before customer communication |
| Rejected approval | Lead is marked on hold |
| Normal lead | Customer communication proceeds through the normal workflow |
| Follow-up due | Daily workflow identifies the lead and generates a follow-up message |
| High-value follow-up | Approval is requested before sending |
| Follow-up completed | Interaction is logged and the next follow-up is scheduled |
| Priority lead | Qualifying lead is added to the Priority Leads sheet |
| Daily analytics | A row is added to the Analytics sheet and a summary is posted to Slack |
| **V3:** Lead lookup | Chat returns status, category, score, rep, budget and next step for the named lead |
| **V3:** Follow-up question ("What is his budget?") | Assistant remembers the previous lead and answers correctly |
| **V3:** Totals question | Counts match the Google Sheet exactly |
| **V3:** Change request | Assistant asks for `yes` first; nothing changes until confirmed |
| **V3:** Confirmed change | Leads sheet is updated and a "Changed by chat" row appears in Interactions |
| **V3:** Missing information | Assistant says the information is not in the data instead of guessing |
 
For V2, also verify that the correct representative receives the Slack notification and that the corresponding lead and workload records are updated.
 
Access The Sample Test data to train and check your model : [Test-data-For-Real-Estate](https://github.com/krishchobe/real-estate-lead-management-automation/blob/89785d3c7ad57f9b92ee556ce4b575c996f7be36/sample-knowledge-files/Real%20Estate%20Sample%20Lead%20Records%20(Google%20Form%20Test%20Data).xlsx)
 
![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/2570aba8c323aee0f97f83b23e55d7dc68952744/screenshots/Version-2/v2-approval-email-automation.png)
 
![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/d734c253c2570f81f8c2ec8baed09c8617a332c8/screenshots/Version-2/v2-customer-enquiry-email.png)
 
 
---
 
## 🧗 Challenges and Lessons Learned
 
| Challenge | Cause | Learning / Improvement |
|---|---|---|
| Structured AI output parsing | Gemini returned structured fields inside a JSON string | Parse model responses before passing them to downstream nodes |
| Customer email contained internal information | Internal lead classification and customer-facing messages were mixed | Separate internal business logic from customer communication |
| Unprofessional email formatting | Markdown was rendered as raw text in Gmail | Use properly structured HTML email templates |
| Duplicate lead processing | Historical enquiries were triggered more than once | Introduce processing flags and stable Lead IDs |
| Incorrect spreadsheet row matching | A newly generated Lead ID was used before it existed in the original row, and the trigger did not return a row number | Match updates using a reliable existing identifier such as the form Timestamp |
| Missing downstream field values | Inconsistent field names and incorrect mappings between nodes | Inspect node input/output and standardise field names |
| Incorrect test results | Trigger test data differed from actual live executions | Validate using real execution records and test data separately |
| "Sheet with ID not found" errors | Tabs selected while a different document was linked kept a stale internal tab ID | Re-select every tab **From list** after linking the final spreadsheet |
| Blank analytics values | A deactivated node passed raw rows through instead of the summary | Check node status and run nodes in order to confirm each output |
| Lead assignment complexity | Different representatives have different specialisations, locations, and workloads | Use structured assignment criteria |
| Approval workflow complexity | Important customer actions should not always be executed automatically | Introduce human approval before high-value communication |
| Follow-up management | Follow-ups require scheduled checks and reliable status tracking | Maintain follow-up dates, interaction records, and rescheduling logic |
| **V3:** AI miscounting totals | Language models can make mistakes when counting rows | Calculate totals in code and give the AI the exact numbers |
| **V3:** Unsafe AI-made changes | An agent that can write to the database could change data by mistake or from injected text | Two-step confirmation, strict allow-lists, exactly-one-match rule, and an audit log |
| **V3:** Dirty cell values | A pasted value like "Priya Sharma Status = Assigned" polluted the Assigned Rep column | Clean values when reading them and fix the source mapping |
| **V3:** Follow-up questions losing context | "What is his budget?" has no name in it | Remember the last matched leads per chat session |
 
**Key lessons:** Reliable automation depends on clean data, consistent field mapping, stable identifiers, structured AI outputs, and clear separation between AI decisions and business actions. Human approval also plays an important role when automating customer-facing sales operations, and any AI that can change data needs explicit confirmation and an audit trail.
 
---
 
## 🚧 Known Limitations
 
- **AI scoring:** Lead scores depend on the quality of the customer enquiry and the configured Gemini instructions. They should be validated against real business outcomes.
- **Representative data:** Assignment quality depends on accurate representative specialisations, locations, and workload information. The location and property matching is text-based, so form answers should use consistent values (for example, dropdown choices).
- **Rep workload counts:** `Active Leads` increases automatically but is not decreased when a lead closes, unless it is changed manually or through the V3 chat.
- **Email delivery:** Customer and approval emails depend on correctly configured Gmail credentials and recipient details.
- **Approval dependency:** High-value lead communication can remain pending until an authorised person responds.
- **Follow-up scheduling:** The follow-up engine depends on accurate dates and reliable scheduled workflow execution.
- **One new lead at a time:** The V2 capture flow is designed to process one new enquiry per trigger cycle. Bulk imports need a Split In Batches step.
- **V3 reads the full sheets on every question:** This is fast and accurate for small and medium sheets (the assistant shows up to the latest 300 leads), but very large databases would need a dedicated database or vector store.
- **V3 depends on Gemini availability and quota:** Responses can take several seconds because five sheets are read for each question.
- **V3 chat access:** The chat link is protected with basic authentication, but anyone with the link and password can read lead data. Share it carefully.
- **External services:** The workflow depends on Google services, Slack, Gemini API availability, and n8n execution.
- **Scalability:** Large lead volumes may require additional database, execution, and error-handling improvements.
- **Customer data:** The current system uses Google Sheets as its primary data-management layer rather than a dedicated CRM database.
 
---
 
## 🛣 Roadmap
 
- [x] Activate and fully validate the analytics generation workflow.
- [x] Add a chat assistant that answers questions from the lead data (V3).
- [x] Allow safe, confirmed updates through chat (V3).
- [ ] Build a dedicated lead performance dashboard.
- [ ] Add advanced conversion and sales performance analytics.
- [ ] Introduce error alerts and failed-execution recovery.
- [ ] Add stronger lead validation and duplicate detection.
- [ ] Integrate WhatsApp Business for customer communication.
- [ ] Offer the chat assistant through Slack or WhatsApp.
- [ ] Add CRM integration.
- [ ] Develop a property recommendation engine.
- [ ] Introduce more advanced AI-driven sales insights.
- [ ] Expand reporting with historical trends and representative comparisons.
- [ ] Move the data layer from Google Sheets to a database with vector search for very large lead volumes.
 
---
 
## 🔐 Security and Privacy
 
- **API Credentials:** No API keys should be committed to this repository. Configure your own credentials directly in n8n.
- **Customer Information:** Real estate enquiries may contain personal information. Use sample data during development and testing.
- **Email Permissions:** Gmail nodes can send emails using your connected account. Verify recipients and approval conditions before activating workflows.
- **Slack Permissions:** Restrict notifications to the appropriate workspace and channels.
- **Human Approval:** Retain approval controls for important customer-facing actions.
- **Chat Assistant (V3):** Keep the chat link private, use a strong basic-auth password, and review the "Changed by chat" entries in the Interactions sheet. The assistant can change only a small allow-list of fields and cannot delete data or send messages.
- **Workflow Exports:** Remove credential IDs, personal information, email addresses, spreadsheet IDs, and webhook details before publishing JSON exports.
- **Third-Party Services:** Review the privacy and data-handling policies of Google, Slack, and other connected providers before processing real customer data.
 
---
 
## 📘 Documentation
 
The repository includes:
 
- Complete n8n workflow exports for all three versions.
- Workflow screenshots showing the main automation stages.
- Project documentation and implementation details.
- A demonstration video.
- Complete Project Case study PRD - [Lead-Management-Case-Study-PRD](https://github.com/krishchobe/real-estate-lead-management-automation/blob/888657e882c9da33b60c520aacbcda747eb7db67/documents/Real-Estate-Lead-Management-Agent-CaseStudy-PRD.pdf)
 
For a deeper understanding of the project, explore the workflow files and screenshots in the repository.
 
---
 
## 🤝 Contributing
 
Suggestions, improvements, and contributions are welcome.
 
1. Fork the repository and create a branch: `git checkout -b feature/my-improvement`
2. Make your changes and test them in n8n.
3. Sanitize workflow JSON before committing — remove credentials, IDs, and personal data.
4. Update the documentation if the workflow functionality changes.
5. Open a pull request describing what changed and why.
 
---
 
## 👤 Author
 
**Krish Chobe**
 
🔗 [LinkedIn](https://www.linkedin.com/in/krish-chobe-761361368/) · ✉️ krishchobe@gmail.com
 
If this project helped you, please ⭐ the repository.
 
---
 
## 🙏 Acknowledgements
 
[n8n](https://n8n.io), [Google Gemini](https://ai.google.dev), [Google Workspace](https://workspace.google.com), [Slack](https://slack.com), and the open-source automation community.
 
