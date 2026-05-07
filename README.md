# 🚀 TicketFlow.ai

> AI-Powered Automated Support Ticket Routing & Incident Management System


---

## 📌 Overview

**TicketFlow.ai** is an AI-powered customer support automation system that intelligently processes incoming support emails, categorizes issues, assigns priority levels, routes tickets to the correct department, and logs all incidents into Google Sheets for monitoring and analytics.

The project eliminates manual ticket sorting and improves response efficiency by automatically forwarding customer requests to the appropriate internal teams such as:

* 💰 Billing Team
* 🛒 Sales Team
* 🛠 Technical Support Team

This workflow was built using **n8n**, **Gmail API**, **Google Sheets**, and custom JavaScript logic to simulate a real-world enterprise helpdesk automation pipeline.

---

# ✨ Key Features

## 🤖 AI-Based Ticket Categorization

Automatically detects the ticket category from customer emails.

Examples:

* Login issues → Technical Team
* Refund/payment queries → Billing Team
* Product/demo inquiries → Sales Team

---

## ⚡ Intelligent Priority Assignment

Automatically marks tickets with:

* 🔴 High Priority
* 🟡 Medium Priority
* 🟢 Low Priority

based on keywords and issue severity.

---

## 📧 Automated Email Routing

Incoming tickets are automatically forwarded to the correct department email.

No manual intervention required.

---

## 📊 Incident Logging Dashboard

Every support request is logged into Google Sheets for:

* Ticket monitoring
* Auditing
* Reporting
* Team tracking
* SLA management

---

## 🔄 End-to-End Workflow Automation

The entire process is automated using **n8n workflow orchestration**.

---

# 🏗 System Architecture

```text
Customer Email
       │
       ▼
Company Support Inbox (Gmail)
       │
       ▼
n8n Workflow Trigger
       │
       ▼
JavaScript Processing Logic
       │
 ┌───────────────┬───────────────┬───────────────┐
 ▼               ▼               ▼
Billing Team   Sales Team   Technical Team
       │
       ▼
Google Sheets Incident Log
```

---

# 📸 Project Screenshots

## 🔧 n8n Workflow Automation

* Gmail trigger fetches incoming support emails
* JavaScript logic classifies tickets
* Switch node routes requests to appropriate teams
* Google Sheets logs incidents automatically

---

## 📊 Incident Log Dashboard

The system maintains a centralized spreadsheet containing:

| Field        | Description           |
| ------------ | --------------------- |
| Subject      | Customer issue title  |
| Body         | Email message content |
| Category     | Assigned department   |
| Priority     | Severity level        |
| Client Email | Sender email          |
| Timestamp    | Request time          |
| Status       | Ticket status         |

---

## 📩 Automated Team Notification

Each department receives structured support emails automatically.

Example:

* Technical issue → Technical Team Inbox
* Billing issue → Billing Team Inbox
* Sales inquiry → Sales Team Inbox

---

# 🛠 Tech Stack

| Technology        | Purpose                     |
| ----------------- | --------------------------- |
| n8n               | Workflow automation         |
| Gmail API         | Email processing            |
| Google Sheets API | Ticket logging              |
| JavaScript        | Ticket classification logic |
| Google Workspace  | Communication & storage     |

---

# ⚙️ Workflow Breakdown

## 1️⃣ Email Collection

The workflow monitors the company support inbox using Gmail integration.

---

## 2️⃣ Ticket Parsing

Customer email details are extracted:

* Subject
* Email body
* Sender email
* Timestamp

---

## 3️⃣ AI Classification Logic

JavaScript logic analyzes keywords and classifies:

* Ticket category
* Ticket priority

Example Rules:

```javascript
if(body.includes("refund") || body.includes("payment")) {
   category = "Billing Team";
   priority = "Low";
}

if(body.includes("error") || body.includes("login") || body.includes("not working")) {
   category = "Technical Team";
   priority = "High";
}
```

---

## 4️⃣ Smart Routing

The Switch node automatically forwards emails to:

* Billing Team
* Sales Team
* Technical Team

---

## 5️⃣ Incident Logging

All ticket details are appended to Google Sheets for centralized monitoring.

---

# 📈 Business Impact

## 🚀 Benefits

* Reduces manual ticket triaging
* Faster response times
* Improved customer experience
* Centralized incident tracking
* Scalable support workflow
* Reduces operational overhead

---

# 🔐 Real-World Enterprise Use Cases

This project simulates production-grade support systems used in:

* SaaS companies
* IT service desks
* MSP support teams
* E-commerce support operations
* Enterprise helpdesk environments

---

# 🧠 Skills Demonstrated

This project demonstrates practical skills in:

* Workflow Automation
* IT Support Operations
* Incident Management
* Email Automation
* JavaScript Logic Building
* API Integrations
* Business Process Automation
* System Design Thinking
* Monitoring & Logging

---

# 📂 Project Structure

```bash
TicketFlow.ai/
│
├── workflow/
│   └── ticketflow-workflow.json
│
├── screenshots/
│   ├── workflow.png
│   ├── incident-log.png
│   └── email-routing.png
│
├── README.md
│
└── docs/
    └── architecture.md
```

---

# 🚀 How To Run

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/ticketflow-ai.git
```

---

## 2️⃣ Import n8n Workflow

* Open n8n
* Import `ticketflow-workflow.json`
* Configure Gmail credentials
* Configure Google Sheets credentials

---

## 3️⃣ Configure Support Emails

Update destination emails for:

* Billing Team
* Sales Team
* Technical Team

---

## 4️⃣ Execute Workflow

Run the workflow and send a test email to your support inbox.

---

# 📊 Example Ticket Flow

## Incoming Email

```text
Subject: App login issue
Body: After latest update I cannot login into my account.
```

## System Output

```text
Category: Technical Team
Priority: High
Action: Forwarded to Technical Team Inbox
Logged: Google Sheets
```

---

# 🔮 Future Improvements

* OpenAI / LLM-based ticket classification
* Sentiment analysis
* Auto ticket ID generation
* Slack / Microsoft Teams integration
* Dashboard analytics
* Auto-reply system
* Database integration
* Multi-language support
* SLA breach monitoring
* Real-time notifications

---

# 🎯 Resume Value

This project is highly relevant for roles such as:

* Infrastructure Specialist
* IT Support Engineer
* Automation Engineer
* NOC Engineer
* Helpdesk Engineer
* DevOps Intern
* System Administrator
* Workflow Automation Engineer

---

# 📬 Contact

## 👨‍💻 Developer

**Your Name**

* LinkedIn: [https://linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)
* GitHub: [https://github.com/your-username](https://github.com/your-username)
* Email: [your-email@gmail.com](mailto:your-email@gmail.com)

---

# ⭐ Support

If you found this project useful:

* ⭐ Star the repository
* 🍴 Fork the project
* 🛠 Contribute improvements

---

# 📜 License

This project is licensed under the MIT License.

---

# 💡 Final Note

TicketFlow.ai demonstrates how modern workflow automation and intelligent routing systems can streamline enterprise support operations using low-code automation platforms and practical system integration.

This project reflects real-world IT operations and incident management workflows commonly used across enterprise support environments.
