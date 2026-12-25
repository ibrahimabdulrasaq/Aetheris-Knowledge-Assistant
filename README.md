# AI Company Knowledge Assistant (RAG AI Agent Workflow in n8n)

Project documentation for a Retrieval-Augmented Generation (RAG) AI agent workflow built in **n8n**, using **Pinecone** as the vector store, **Google Gemini embeddings** (`models/gemini-embedding-001`), and **Google Drive** as the document source. The knowledge base contains five fictional company documents created for **Aetheris Cloud & Analytics Ltd.**

---

## Project Objective

Build an n8n workflow that indexes internal company documents into a Pinecone vector database and exposes them to an AI Agent through a Vector Store Question Answer Tool so questions can be answered directly from the indexed documents.

---

## Tools & Services Used

- **n8n** (self-hosted via Docker with an ngrok tunnel)
- **Pinecone** (serverless vector index)
- **Google Gemini** (`models/gemini-embedding-001`, 3072 dimensions)
- **Google Drive** (source document folder)
- **HTTP Request** node (one-time Pinecone index creation and n8n Error Workflow lookup)

---

## What Was Built

### 1. Pinecone Index Setup (One-Time HTTP Request)
- Created a standalone **HTTP Request** node (`POST https://api.pinecone.io/indexes`) with `Authentication: None` and headers:
  - `Api-Key` (Pinecone API key)
  - `X-Pinecone-Api-Version: 2026-04`
  - `Content-Type: application/json`
- Configured the serverless index with:
  - **Index name:** `company-knowledge-base-v2`
  - **Dimension:** `3072`
  - **Metric:** `cosine`
  - **Cloud / Region:** `aws` / `us-east-1`
- Disconnected/removed the HTTP Request node from the ingestion flow after the index was created.

### 2. Knowledge Base Documents (Fictional Company)
Created five `.docx` documents for **Aetheris Cloud & Analytics Ltd.** and uploaded them to Google Drive:
1. `01_Company_Profile_Overview.docx` — Executive summary, mission/vision/values, headquarters (Lagos), FY 2026 projected ARR ($18.4M), headcount (145), and leadership bios.
2. `02_Product_Service_Catalog.docx` — SaaS products (*Aetheris Pulse*, *Aetheris Nexus*, *Aetheris Flow*), pricing, and advisory/SLA packages.
3. `03_Employee_Handbook_Policies.docx` — Hybrid schedule, core hours, leave policies, learning stipend, and security rules.
4. `04_Customer_Support_Escalation_SOP.docx` — P1–P4 severity matrix, SLA targets, and escalation workflow.
5. `05_Master_Services_Agreement_Template.docx` — Billing terms, 45-day renewal notice, data ownership, and liability cap.

### 3. Document Ingestion Workflow
Connected the following pipeline in n8n:
- **Trigger:** `When clicking 'Execute workflow'`
- **Google Drive — Search files and folders:** Used query `'1SmzTKwE8E_sMu5sz9YqSnjgIjk3dPAvw' in parents and trashed = false` so deleted/trashed files are excluded on future runs.
- **Google Drive — Download file:** Downloaded all `5` files from the folder.
- **Pinecone Vector Store** (index: `company-knowledge-base-v2`) with sub-nodes:
  - **Embeddings Google Gemini** (`models/gemini-embedding-001`)
  - **Default Data Loader**
  - **Recursive Character Text Splitter**
- **Result:** The run completed end-to-end with green checkmarks across every node, outputting `10` embedded items into Pinecone.

### 4. Retrieval Tool Configuration
- Added a **Vector Store Question Answer Tool** to connect the AI Agent to the Pinecone index.
- Wrote a custom **Description of Data** detailing the five Aetheris documents (company profile, products/pricing, HR handbook, support SOP/SLAs, and MSA terms) and instructing the agent when to query the tool.

### 5. Error Workflow (Monitoring)
- Built an **Error Trigger** workflow containing an **HTTP Request** node (`GET <n8n-base-url>/api/v1/workflows/{{ $json.workflow.id }}`) using **Generic Credential Type → Header Auth**.
- Verified the endpoint returned `200 OK` with workflow metadata when tested against a real workflow ID (`SJNX1PB8UN1KoF9y`).

---

## Testing & Evaluation

Prepared an 18-question QA evaluation suite (`Aetheris_RAG_Agent_Test_Questions_and_Answers.docx`) organized into four tiers:
- **Tier 1 (Simple):** Single-chunk direct lookups (Q1–Q5).
- **Tier 2 (Moderate):** Table parsing and conditional policy rules (Q6–Q10).
- **Tier 3 (Tough):** Multi-document synthesis and arithmetic (Q11–Q14).
- **Tier 4 (Adversarial):** Out-of-scope refusals and prompt injection checks (Q15–Q18).

---

## Issues Encountered & Resolved

- **Pinecone `Authorization failed` error:** Resolved by keeping Authentication set to `None` and passing the valid `Api-Key`, `X-Pinecone-Api-Version: 2026-04`, and `Content-Type: application/json` headers directly.
- **Google Drive `Unable to sign without access token`:** Resolved by reconnecting/re-authenticating the Google Drive OAuth2 credential.
- **Error Workflow `404 Not Found`:** Caused by a space before `{{ $json.workflow.id }}` in the URL and testing against the Error Trigger's mock `workflow.id: 1`. Fixed the URL spacing and verified with a real workflow ID.
