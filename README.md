# Aetheris Knowledge Assistant
### A Retrieval-Augmented Generation (RAG) AI Agent Built with n8n, Pinecone and Google Gemini

## Project Overview

The **Aetheris Knowledge Assistant** is a Retrieval-Augmented Generation (RAG) AI agent workflow built with **n8n**. It uses internal company documents as its knowledge base, allowing an AI agent to retrieve relevant information from indexed documents when responding to questions.

The project uses Google Drive as the document source, Google Gemini to generate embeddings, and Pinecone as the vector database for storing and retrieving document embeddings.

The knowledge base contains five fictional company documents created for **Aetheris Cloud & Analytics Ltd.**

## Project Objective

The objective of this project was to build an AI-powered knowledge assistant that can access internal company documentation through a vector database and use retrieved information to answer questions.

The implementation consists of a document ingestion pipeline that processes and indexes company documents, and a retrieval pipeline that makes the indexed information available to an AI Agent through a Vector Store Question Answer Tool.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| n8n | Workflow automation and AI agent orchestration |
| Pinecone | Serverless vector database for storing and retrieving embeddings |
| Google Gemini | Generating document embeddings using `models/gemini-embedding-001` |
| Google Drive | Source and storage location for company documents |
| HTTP Request | Pinecone index creation and n8n workflow metadata lookup |
| Docker | Hosting the self-hosted n8n instance |
| ngrok | Providing a tunnel for accessing the self-hosted n8n instance |

## Workflow Screenshot

<img width="1366" height="545" alt="Workflow Screenshot" src="https://github.com/user-attachments/assets/fc876866-cf71-4591-9099-a6398eb01921" />

## Project Architecture

The project consists of three main components:

1. **Pinecone Index Setup:** Creation and configuration of the vector database index.
2. **Document Ingestion Pipeline:** Retrieval, processing, embedding, and storage of company documents.
3. **AI Agent and Retrieval Configuration:** Connecting the indexed knowledge base to an AI Agent through a Vector Store Question Answer Tool.

## 1. Pinecone Vector Database Setup

A standalone HTTP Request node was used to create the Pinecone serverless index via the Pinecone API.

**Configuration:**

| Setting | Value |
|---|---|
| HTTP Method | POST |
| Endpoint | `https://api.pinecone.io/indexes` |
| Authentication | None |
| Index Name | `company-knowledge-base-v2` |
| Dimension | 3072 |
| Metric | Cosine |
| Cloud Provider | AWS |
| Region | `us-east-1` |

The request included the following headers:

- `Api-Key`: Pinecone API key
- `X-Pinecone-Api-Version`: `2026-04`
- `Content-Type`: `application/json`

The HTTP Request node was used for the one-time index creation and was disconnected from the document ingestion workflow after the index was successfully created.

## 2. Knowledge Base Documents

Five fictional company documents were created in DOCX format and uploaded to a dedicated Google Drive folder.

The documents provide the information used to populate the Aetheris knowledge base.

| Document | Description |
|---|---|
| `01_Company_Profile_Overview.docx` | Company overview, mission, vision, values, headquarters, projected FY 2026 ARR, employee headcount, and leadership biographies. |
| `02_Product_Service_Catalog.docx` | SaaS products, product descriptions, pricing, advisory services, and SLA packages. |
| `03_Employee_Handbook_Policies.docx` | Hybrid work arrangements, core working hours, leave policies, learning stipend, and security rules. |
| `04_Customer_Support_Escalation_SOP.docx` | Support severity levels (P1–P4), SLA targets, and escalation procedures. |
| `05_Master_Services_Agreement_Template.docx` | Billing terms, renewal notice requirements, data ownership, and liability cap. |

These documents were created specifically for this project and do not represent information about a real company.

## 3. Document Ingestion Workflow

The document ingestion workflow retrieves the company documents from Google Drive, processes them, generates embeddings, and stores the resulting vectors in Pinecone.

<img width="722" height="418" alt="document ingestion pipeline" src="https://github.com/user-attachments/assets/6fbe7373-0d6b-476e-9f88-accd3d5aae50" />


### Workflow Components

**1. Manual Trigger**

The workflow starts when the user clicks the Execute Workflow button in n8n.

**2. Google Drive: Search Files and Folders**

Searches the designated Google Drive folder using the query:

`'1SmzTKwE8E_sMu5sz9YqSnjgIjk3dPAvw' in parents and trashed = false`

This retrieves files within the specified folder while excluding trashed files.

**3. Google Drive: Download File**

Downloads the five company documents retrieved from the folder.

**4. Pinecone Vector Store**

The downloaded documents are passed into the Pinecone Vector Store node configured to use the `company-knowledge-base-v2` index.

The node uses three connected components:

- **Default Data Loader:** Loads the document content for processing.
- **Recursive Character Text Splitter:** Splits the document content into smaller text chunks.
- **Google Gemini Embeddings:** Converts the text chunks into vector embeddings using `models/gemini-embedding-001`.

### Embedding Configuration

| Setting | Value |
|---|---|
| Embedding Model | `models/gemini-embedding-001` |
| Embedding Dimension | 3072 |
| Vector Database | Pinecone |
| Index Name | `company-knowledge-base-v2` |

### Ingestion Result

The document ingestion workflow executed successfully, with green checkmarks across the workflow nodes.

The execution output showed **5 embedded items** stored in the Pinecone index.

## 4. AI Agent and Retrieval Configuration

<img width="750" height="460" alt="retrieval pipeline" src="https://github.com/user-attachments/assets/2176618c-67ba-4155-a862-9f8375178efd" />


A Vector Store Question Answer Tool was added to make the indexed company documents accessible to the AI Agent.

The tool connects to the Pinecone vector store and provides a retrieval mechanism for searching the Aetheris knowledge base.

A custom **Description of Data** was configured to describe the five documents available in the knowledge base:

- Company profile and organisational information.
- Products, services, and pricing.
- Employee handbook and internal policies.
- Customer support procedures and service-level agreements.
- Master Services Agreement terms.

The description also provides guidance on when the agent should query the knowledge base.

This configuration allows the AI Agent to retrieve relevant document information before formulating responses to company-related questions.

## Testing and Evaluation

An 18-question evaluation document was prepared to assess the knowledge assistant's ability to retrieve and respond to different types of questions.

The evaluation questions are organised into four tiers:

| Tier | Category | Questions | Evaluation Focus |
|---|---|---|---|
| Tier 1 | Simple | Q1–Q5 | Direct information retrieval from individual document sections. |
| Tier 2 | Moderate | Q6–Q10 | Table parsing and conditional policy rules. |
| Tier 3 | Tough | Q11–Q14 | Multi-document information synthesis and arithmetic. |
| Tier 4 | Adversarial | Q15–Q18 | Out-of-scope questions and prompt injection checks. |

**Evaluation document:** [Aetheris_RAG_Agent_Test_Questions_and_Answers.pdf](https://docs.google.com/document/d/1g9t7YI5rt8fmSu21BA2FTSUJNTmmQH_4/edit?usp=sharing&ouid=110710168789266265367&rtpof=true&sd=true)

The document contains the questions and corresponding answers prepared for evaluating the agent.

## Sample Output

<img width="1366" height="547" alt="Test 1" src="https://github.com/user-attachments/assets/f5921b14-0cd3-42bf-8181-bcecd9cbdb80" />

<img width="1365" height="554" alt="Test 2" src="https://github.com/user-attachments/assets/94f2fef2-7825-4c12-b6a0-bb51c00635b6" />

<img width="1366" height="556" alt="Test 3" src="https://github.com/user-attachments/assets/66bd8696-2f22-4dbb-bc05-5eda16926fac" />

## Live Chat

The screenshots below show sample outputs from the live chat.

<img width="1366" height="721" alt="Live Chat Test 1" src="https://github.com/user-attachments/assets/e61fa1d4-c852-459a-b6c3-9cf980afb71b" />

<img width="1366" height="721" alt="Live Chat Test 2" src="https://github.com/user-attachments/assets/3a43282f-6eac-4688-aae5-7d8ac3705091" />

<img width="1366" height="721" alt="Live Chat Test 3" src="https://github.com/user-attachments/assets/46250e83-b4bd-435e-b68e-8a809b46844c" />

<img width="1366" height="721" alt="Live Chat Test 4" src="https://github.com/user-attachments/assets/37b67f97-8ab7-425c-a747-a72fe8435abe" />

## Execution Screenshot

The screenshot below provides a visual record of successful workflow executions during testing in n8n.

<img width="1326" height="556" alt="Executions" src="https://github.com/user-attachments/assets/c8468b48-bfc3-49f3-81df-c1640b724b6c" />

## Issues Encountered and Resolved

During implementation, I encountered a few configuration issues.

### 1. Pinecone Authorization Failed

**Issue:** The initial HTTP Request to create the Pinecone index returned an authorization error.

**Resolution:** Set Authentication to None and supplied the required Pinecone API key and request headers directly in the HTTP Request node.

### 2. Google Drive Access Token Error

**Issue:** The Google Drive node returned:

`Unable to sign without access token`

**Resolution:** Reconnected and re-authenticated the Google Drive OAuth2 credential.

## Key Learning Outcomes

Working on this project provided practical experience with:

- Building document ingestion pipelines in n8n.
- Connecting Google Drive to automated document processing workflows.
- Generating embeddings using Google Gemini.
- Creating and configuring a Pinecone serverless vector index.
- Connecting a vector database to an AI Agent through a retrieval tool.
- Understanding the role of document loading, text splitting, and embeddings in RAG systems.
- Configuring HTTP requests and API authentication.
- Building an n8n error workflow and retrieving workflow metadata through the n8n API.
- Preparing structured evaluation questions for assessing AI agent responses.

## Conclusion

The Aetheris Knowledge Assistant demonstrates how workflow automation, large language models, embeddings, and vector databases can be combined to build a document-based AI knowledge assistant.

Rather than relying solely on information provided in a user prompt, the workflow makes company documentation accessible to an AI Agent through a retrieval mechanism.

This project was a practical opportunity to explore how RAG systems work and how tools such as n8n, Pinecone, Google Gemini, and Google Drive can work together to support document-based question answering.

---

**Project Focus:** AI Automation | Retrieval-Augmented Generation | AI Agents | Vector Databases | Document Processing

**Built with:** n8n, Pinecone, Google Gemini, Google Drive, Docker, and ngrok.
