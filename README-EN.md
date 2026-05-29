# ⚠️ Automated Overdue Invoice Follow-up

<div align="center">

![N8N](https://img.shields.io/badge/N8N-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Banco Inter](https://img.shields.io/badge/Banco_Inter-FF6600?style=for-the-badge&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

**Category:** Financial · **Complexity:** ⭐⭐⭐⭐ · **Status:** ✅ In Production

</div>

---

> ⚠️ **Confidentiality:** The workflow JSON file is not publicly available for intellectual property reasons.

---

## 📝 Overview

Daily automated system that identifies all overdue invoices (bank slips / boletos), fetches an updated PDF from Banco Inter's API, and sends a personalized email reminder to each client's finance contact — including the updated invoice as an attachment. No manual intervention required.

> **Note:** Banco Inter is a major Brazilian digital bank with a public API for automated billing management.

## 📊 Results & Impact

| Metric | Result |
|--------|--------|
| Execution | Daily, automatic at 8:10 AM |
| Manual overdue follow-up | Eliminated |
| Unpaid invoices without follow-up | 0 — every overdue is detected and notified |
| Email personalization | Finance contact name + updated invoice attached |
| Search coverage | Past 90 days + next 30 days |

---

## 🎯 Why I Built This

**The problem:**
- Invoices expire and remain unpaid without proactive follow-up
- Sending reminders manually takes too much time
- Fetching and resending updated invoice copies manually is repetitive
- Revenue lost due to lack of automated collection follow-up

**The solution:**
A system that automatically identifies overdue invoices, finds the finance contact, generates an updated PDF copy, and sends a professional email — all without manual intervention.

## 🏗️ How It Works

### Process Flow

```
1. Schedule Trigger (8:10 AM daily)
   ↓
2. Define search period (90 days back to 30 days ahead)
   ↓
3. Authenticate with Banco Inter (OAuth2)
   ↓
4. Fetch invoice list (paginated)
   ↓
5. For each invoice:
   ├─ Filter only "ATRASADO" (overdue) status
   ├─ Fetch full details
   └─ If overdue, continue processing
   ↓
6. For each overdue invoice:
   ├─ Format data (dates, amounts)
   ├─ Look up finance contact in Google Sheets
   ├─ Fetch updated PDF invoice
   ├─ Convert Base64 → binary file
   ├─ Send personalized email with PDF attachment
   └─ Process next
   ↓
7. Check for more pages:
   ├─ If yes: wait 1 minute and fetch next
   └─ If no: finish
```

### Visual Diagram

![Collection Flow](./Imagens/Atrasados.jpg)

## ⚙️ Components & Integrations

### Technologies:
- **N8N:** Automation platform
- **Banco Inter API:** Invoice listing, details and PDF retrieval
- **Google Sheets:** Client data and finance contacts
- **Gmail:** Email sending with PDF attachments
- **Schedule:** Daily automatic execution

### Workflow Nodes:
- **Schedule Trigger:** Fires at 8:10 AM
- **Range:** Defines search period
- **Request Token:** OAuth2 authentication
- **Request List Invoices:** Paginated invoice list
- **Split Out:** Splits individual invoices
- **IF:** Filters ATRASADO (overdue) status only
- **Request Invoice Details:** Full invoice data
- **Edit Fields:** Formats dates and organizes data
- **Get row(s) in sheet:** Fetches finance contact
- **Request PDF:** Fetches updated PDF copy
- **Convert to File:** Converts Base64 to binary
- **Send a message:** Sends email with attachment
- **Wait:** 1-minute delay between pages

## 🔧 Key Features

### 1. Smart Overdue Filter

Unlike the sync workflow that fetches everything, this one only acts where there's a problem:

```javascript
IF (situacao === "ATRASADO") → Process
ELSE                         → Skip
```

### 2. Finance Contact Lookup

Before sending, fetches the responsible contact from Google Sheets by name matching:

```json
{ "Responsável financeiro": "Maria Silva" }
```

Used in the email greeting for personalization.

### 3. Updated Invoice Copy Generation

```
GET /cobranca/v3/cobrancas/{codigoSolicitacao}/pdf
```

Returns PDF in Base64, converted to binary file and attached to the email via `Convert to File` node.

### 4. Professional & Empathetic Email

Responsive HTML template with a firm but empathetic tone:
- Personalized greeting with the finance contact's name
- Visual alert about the pending invoice
- Invoice data (client, amount, due date)
- Updated copy attached
- Opening for dialogue: "contact us so we can find a solution together"

### 5. Paginated Loop with Rate-Limit Protection

```
Page 0 → Filter overdue → Process → Wait 1 min
  ↓
Page 1 → Filter overdue → Process → Wait 1 min
  ↓
... until lastPage = true
```

## 📊 Data Structure

### Google Sheets — "Clientes" Tab

| Column | Description |
|--------|-------------|
| nome | Client name (matched against invoice data) |
| Responsável financeiro | Contact name for email personalization |
| email | Email address for sending |

## 🛡️ Error Handling

- **Send failure:** logged, does not affect remaining sends
- **Client not found in Sheets:** email skipped, workflow continues
- **PDF fetch failure:** invoice skipped, next daily run retries

## 🏗️ Architecture Patterns Applied

- **Conditional processing** — filters before consuming any resources
- **Data enrichment** — merges bank data (API) with client data (Sheets)
- **Binary data handling** — converts Base64 PDF to email attachment
- **Paginated loop** — handles unlimited invoice volumes

## 🤝 Integration with the Financial Ecosystem

This workflow is part of an integrated set:

| Workflow | Role |
|----------|------|
| **Billing System** | Generates and sends invoices on schedule |
| **Overdue Follow-up** | Daily reminder with updated invoice copy |
| **Sync** | Keeps master spreadsheet updated for dashboards |

## 🚀 How to Use

1. Configure credentials (Banco Inter, Google Sheets OAuth2, Gmail)
2. Ensure "Responsável financeiro" column is filled in the "Clientes" tab
3. Customize the email template if needed
4. Activate the schedule — runs automatically at 8:10 AM

---

**Built in:** 2025 · **Frequency:** Daily (8:10 AM) · **Status:** ✅ In production
