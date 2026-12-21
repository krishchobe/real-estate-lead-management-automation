
# 🏡 AI-Powered Real Estate Lead Management System

**An intelligent, AI-powered real estate automation system built with n8n and Google Gemini. Automates the complete lead lifecycle — from enquiry capture and AI-driven qualification to representative assignment, human approval, personalised communication, and automated follow-ups.**

Two evolving workflow versions: **V1 Core Automation → V2 Advanced Lead Management System.**

![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/database-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/communication-Gmail-EA4335?logo=gmail&logoColor=white)
![Slack](https://img.shields.io/badge/notifications-Slack-4A154B?logo=slack&logoColor=white)
![Status](https://img.shields.io/badge/status-V1%20%26%20V2%20implemented-brightgreen)

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [Solution](#-solution)
4. [Versions at a Glance](#-versions-at-a-glance)
5. [Tech Stack and Software Requirements](#-tech-stack-and-software-requirements)
6. [Applications and Use Cases](#-applications-and-use-cases)
7. [Getting Started](#-getting-started)
8. [Example Test Scenarios](#-example-test-scenarios)
9. [Challenges and Lessons Learned](#-challenges-and-lessons-learned)
10. [Known Limitations](#-known-limitations)
11. [Roadmap](#-roadmap)
12. [Security and Privacy](#-security-and-privacy)
13. [Documentation](#-documentation)
14. [Contributing](#-contributing)
15. [Author](#-author)

---

## 🔍 Overview

This project is an **AI-powered Real Estate Lead Management System** built using [n8n](https://n8n.io), Google Gemini, Google Sheets, Gmail, and Slack.

It automates the process of capturing real estate enquiries, understanding customer requirements, evaluating lead potential, assigning sales representatives, and managing customer communication.

Instead of relying on manual lead qualification and follow-ups, the system uses AI-driven decision-making and workflow automation to streamline the sales process.

The project was developed in two iterations, with each version introducing additional automation and intelligence:

| Version | In one line |
|---|---|
| **V1 – Core Automation** | Automated enquiry capture, AI lead classification, customer emails, and team notifications |
| **V2 – Advanced Lead Management** | 0–100 AI lead scoring, intelligent representative assignment, human approval, automated follow-ups, interaction tracking, and analytics workflow |

![alt](https://github.com/krishchobe/real-estate-lead-management-automation/blob/eaa542c4eea2143b4c0bae9f68fc2828a0605704/screenshots/Version-2/v2-complete-workflow.png)
> 📷 ** Demo:** See the [Version 2 workflow](screenshots/Version-2/01-v2-workflow-overview.png).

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

---

## 💡 Solution

The system uses **n8n as the automation engine and Google Gemini as the AI decision-making layer** to automate different stages of the real estate sales process.

The solution follows two development stages:

- **V1:** Establishes the core lead capture, classification, communication, and notification pipeline.
- **V2:** Introduces advanced lead scoring, representative allocation, human approval, follow-up automation, and interaction tracking.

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
9. **Report:** An analytics workflow is designed to summarise lead and sales performance.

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
| Scheduled Analytics Workflow | — | Introduced |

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
- **Slack Integration:** Sends assigned-representative notifications and supports daily reporting.
- **Analytics Workflow:** Introduces a scheduled 6 PM reporting workflow covering lead categories, average scores, follow-ups, wins, conversion rate, and representative performance.

**Best for:** Real estate teams looking for a more advanced sales workflow with AI-based qualification, representative allocation, human approval, and automated lead nurturing.

**File:** [`Version 2 Workflow`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/ceedbebe565f910312c0df84d62de0ecc11f3acd/workflows/Lead-Version-2.json)

**Important implementation note:** The analytics-building Code node is currently deactivated. The analytics workflow is included in the architecture, but complete analytics generation should be treated as pending activation and testing.

---

## 🧰 Tech Stack and Software Requirements

### Tools and Their Role

| Tool | Purpose | V1 | V2 |
|---|---|:-:|:-:|
| [n8n](https://n8n.io) | Workflow automation and orchestration | ✅ | ✅ |
| [Google Gemini](https://aistudio.google.com) | AI classification, scoring, and message generation | ✅ | ✅ |
| [Google Sheets](https://workspace.google.com/products/sheets/) | Lead database and workflow data management | ✅ | ✅ |
| [Gmail](https://workspace.google.com/products/gmail/) | Customer emails and approval requests | ✅ | ✅ |
| [Slack](https://slack.com) | Internal team notifications and reporting | ✅ | ✅ |
| JavaScript | Data processing and workflow logic through Code nodes | ✅ | ✅ |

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

*Exact credentials and node configurations may vary depending on your n8n setup.*

---

## 🎯 Applications and Use Cases

- **Real Estate Agencies:** Automate customer enquiries and distribute leads among sales representatives.
- **Property Consultants:** Prioritise potential buyers based on their requirements and buying intent.
- **Sales Teams:** Track assigned leads, customer interactions, and follow-up schedules.
- **Property Developers:** Manage large volumes of enquiries across different property types and locations.
- **Real Estate Startups:** Reduce manual administrative work through automated customer communication and lead tracking.
- **Sales Operations:** Monitor representative workloads and organise high-value opportunities.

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
| V1 | [`workflow-v1.json`]((https://github.com/krishchobe/real-estate-lead-management-automation/blob/d6f8455069dc37e952b9e334ec8ceb4e51e3ade9/workflows/Lead-version-1.json) |
| V2 | [`workflow-v2.json`](https://github.com/krishchobe/real-estate-lead-management-automation/blob/ceedbebe565f910312c0df84d62de0ecc11f3acd/workflows/Lead-Version-2.json) |

### 2. Configure Google Gemini

1. Create an API key through [Google AI Studio](https://aistudio.google.com).
2. Add the Gemini credential in n8n.
3. Connect the credential to the relevant AI nodes.
4. Test the model responses and confirm that structured output is being parsed correctly.

### 3. Configure Google Sheets

Create and configure the spreadsheets required by the selected workflow.

For V2, these include:

- Lead records.
- Sales representative information.
- Interaction history.
- Representative workload.
- Priority Leads.
- Analytics records.

Make sure that the column names match the field mappings used by the imported workflow.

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
| Incorrect spreadsheet row matching | A newly generated Lead ID was used before it existed in the original row | Match updates using a reliable existing identifier or row reference |
| Missing downstream field values | Inconsistent field names and incorrect mappings between nodes | Inspect node input/output and standardise field names |
| Incorrect test results | Trigger test data differed from actual live executions | Validate using real execution records and test data separately |
| Lead assignment complexity | Different representatives have different specialisations, locations, and workloads | Use structured assignment criteria |
| Approval workflow complexity | Important customer actions should not always be executed automatically | Introduce human approval before high-value communication |
| Follow-up management | Follow-ups require scheduled checks and reliable status tracking | Maintain follow-up dates, interaction records, and rescheduling logic |

**Key lessons:** Reliable automation depends on clean data, consistent field mapping, stable identifiers, structured AI outputs, and clear separation between AI decisions and business actions. Human approval also plays an important role when automating customer-facing sales operations.

---

## 🚧 Known Limitations

- **AI scoring:** Lead scores depend on the quality of the customer enquiry and the configured Gemini instructions. They should be validated against real business outcomes.
- **Representative data:** Assignment quality depends on accurate representative specialisations, locations, and workload information.
- **Email delivery:** Customer and approval emails depend on correctly configured Gmail credentials and recipient details.
- **Approval dependency:** High-value lead communication can remain pending until an authorised person responds.
- **Follow-up scheduling:** The follow-up engine depends on accurate dates and reliable scheduled workflow execution.
- **Analytics:** The analytics-building Code node is currently deactivated and requires activation and testing before the reporting process can be considered fully operational.
- **External services:** The workflow depends on Google services, Slack, Gemini API availability, and n8n execution.
- **Scalability:** Large lead volumes may require additional database, execution, and error-handling improvements.
- **Customer data:** The current system uses Google Sheets as its primary data-management layer rather than a dedicated CRM database.

---

## 🛣 Roadmap

- [ ] Activate and fully validate the analytics generation workflow.
- [ ] Build a dedicated lead performance dashboard.
- [ ] Add advanced conversion and sales performance analytics.
- [ ] Introduce error alerts and failed-execution recovery.
- [ ] Add stronger lead validation and duplicate detection.
- [ ] Integrate WhatsApp Business for customer communication.
- [ ] Add CRM integration.
- [ ] Develop a property recommendation engine.
- [ ] Introduce more advanced AI-driven sales insights.
- [ ] Expand reporting with historical trends and representative comparisons.

---

## 🔐 Security and Privacy

- **API Credentials:** No API keys should be committed to this repository. Configure your own credentials directly in n8n.
- **Customer Information:** Real estate enquiries may contain personal information. Use sample data during development and testing.
- **Email Permissions:** Gmail nodes can send emails using your connected account. Verify recipients and approval conditions before activating workflows.
- **Slack Permissions:** Restrict notifications to the appropriate workspace and channels.
- **Human Approval:** Retain approval controls for important customer-facing actions.
- **Workflow Exports:** Remove credential IDs, personal information, email addresses, spreadsheet IDs, and webhook details before publishing JSON exports.
- **Third-Party Services:** Review the privacy and data-handling policies of Google, Slack, and other connected providers before processing real customer data.

---

## 📘 Documentation

The repository includes:

- Complete n8n workflow exports for both versions.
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
