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

## Screenshots

### 1. Application Architecture (ServiceNow Studio)
![Campus Service Desk Studio Overview]<img width="959" height="481" alt="sn1" src="https://github.com/user-attachments/assets/3ac167c3-2324-42bd-be9e-c51170b4a611" />


### 2. Automated Routing & Gemini AI Flow
![Flow Designer Canvas]<img width="955" height="449" alt="sn2" src="https://github.com/user-attachments/assets/e30a35d7-670e-4a3a-9837-ca6803bb2e04" />


### 3. Self-Service Record Producer (Service Portal)
![Submit a Campus Request Form]<img width="956" height="455" alt="s7" src="https://github.com/user-attachments/assets/07df185d-61eb-4260-a8f1-ba05cd54f0cb" />


### 4. Live AI Triage & Automatic Routing Examples
**Placement Cell Request (`CMP0001005`)**
![Placement Cell AI Triage Result]<img width="956" height="452" alt="s10" src="https://github.com/user-attachments/assets/93ae7a42-52e3-4bc9-afbb-fbba38aea566" />


**Hostel Maintenance Request with Attachment (`CMP0001002`)**
![Hostel Maintenance AI Triage Result]<img width="958" height="449" alt="s6" src="https://github.com/user-attachments/assets/4dfe3952-0e20-4392-b48f-b4bf79792d14" />


### 5. End-User Ticket Tracking (Service Portal)
![Service Portal My Request View]<img width="958" height="416" alt="s8" src="https://github.com/user-attachments/assets/53719683-910f-4c5c-9836-54dc82574533" />




## Author

**Ankam Amarnath**  
GitHub: [@Amarnath0077](https://github.com/Amarnath0077)
