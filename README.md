# ServiceNow Campus Service Desk with Gemini AI Triage

A scoped ServiceNow application that automates campus issue intake, category-based routing, and AI-powered ticket triage using **ServiceNow Flow Designer**, **Outbound REST Integration**, and the **Google Gemini API**.

## Overview

Students and staff submit campus issues through a self-service Record Producer. Upon ticket creation, an automated workflow routes the request to the appropriate support group and invokes Google Gemini to generate a concise **AI Summary** and an **AI Suggested Priority** directly on the ticket record.

## Key Features

- **Self-Service Intake:** Custom Record Producer (`Submit a Campus Request`) with mapped variables for Category, Department/Hostel, Short Description, Description, and Requester.
- **Automated Category Routing:** Flow Designer workflow (`Campus Request AI Triage & Routing`) automatically assigns incoming tickets to the right team:
  - `IT Support` → **Campus IT Support**
  - `Hostel Maintenance` → **Hostel Maintenance**
  - `Placement Cell` → **Placement Cell**
- **Google Gemini AI Triage:** Custom Flow Designer Script Action (`Analyze Campus Request with Gemini`) calls the Gemini API via `sn_ws.RESTMessageV2`, parses the structured JSON response, and populates **AI Summary** and **AI Suggested Priority** on the record.
- **Secure Credential Management:** API keys are stored in a ServiceNow System Property (`x_2330138_campus_0.gemini_api_key`) and injected dynamically at runtime—no hardcoded secrets in source control.

## Architecture & Workflow

1. **Ticket Creation:** User submits a request via `Submit a Campus Request`, creating a record in `x_2330138_campus_0_campus_request`.
2. **Trigger & Routing:** `Campus Request AI Triage & Routing` triggers on record creation, evaluates the ticket category, and updates the **Assignment group**.
3. **AI Analysis:** The flow executes `Analyze Campus Request with Gemini`, passing the ticket's Short Description and Description to the `Gemini AI Triage` REST Message.
4. **Record Enrichment:** Gemini returns a JSON payload containing a summary and urgency level, which the flow writes back to the **AI Summary** and **AI Suggested Priority** fields.

## Tech Stack

- **Platform:** ServiceNow (Scoped Application, Studio, Flow Designer, Action Designer)
- **Scripting & Integration:** Server-Side JavaScript (ES5/Glide), `sn_ws.RESTMessageV2`, JSON
- **AI Engine:** Google Gemini API
- **Version Control:** GitHub (ServiceNow Source Control Integration)

## Application Artifacts

| Component | Name | Purpose |
| :--- | :--- | :--- |
| **Custom Table** | `x_2330138_campus_0_campus_request` | Stores campus service requests and AI triage outputs |
| **Record Producer** | `Submit a Campus Request` | Portal-ready form for submitting new tickets |
| **Flow** | `Campus Request AI Triage & Routing` | Handles routing logic and triggers AI enrichment |
| **Custom Action** | `Analyze Campus Request with Gemini` | Executes outbound REST call and parses Gemini JSON |
| **REST Message** | `Gemini AI Triage` | Defines the Gemini API endpoint and `${api_key}` header |
| **System Property** | `x_2330138_campus_0.gemini_api_key` | Securely stores the Gemini API key in the instance |

## Setup & Configuration

1. **Import via Source Control:**
   - Open **ServiceNow Studio** on your Personal Developer Instance (PDI).
   - Select **Import From Source Control** and link this repository.
2. **Configure Assignment Groups:**
   - Ensure the following groups exist in `sys_user_group`: `Campus IT Support`, `Hostel Maintenance`, and `Placement Cell`.
3. **Add Your Gemini API Key:**
   - Navigate to `sys_properties.list` and open `x_2330138_campus_0.gemini_api_key`.
   - Replace `YOUR_GEMINI_API_KEY_HERE` with your active Google Gemini API key and click **Update**.
4. **Activate the Flow:**
   - Open `Campus Request AI Triage & Routing` in Flow Designer and click **Activate**.

## Screenshots

<!-- Add your screenshots to a /screenshots folder in your repo and update the paths below -->
- **Flow Designer Execution:** `![Flow Execution](screenshots/flow-execution.png)`
- **AI-Enriched Ticket (`CMP0001001`):** `![Ticket Form](screenshots/ticket-ai-triage.png)`

## Author

**Ankam Amarnath**  
GitHub: [@Amarnath0077](https://github.com/Amarnath0077)
