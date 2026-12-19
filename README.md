# Google Docs to Notion Formatter AI Agent

### AI-Powered Document Processing & Notion Automation | n8n · Google Drive · Notion API · Telegram · AI Agents

An AI-powered document processing and formatting system that transforms Google Docs content into structured, professionally organised Notion pages.

The system uses a Telegram-based AI Agent to interpret user requests, validate Google Docs through Google Drive, retrieve and process document content, and generate appropriate Notion blocks based on the structure and content of the source document.

Instead of transferring document content into Notion as plain text, the system uses content-aware formatting to create structured pages containing headings, paragraphs, lists, tables, code blocks, coloured callouts, and other Notion block types.

The result is an automated document-to-Notion workflow designed to produce organised, readable documentation with a direct link to the completed Notion page.

---

## 📚 Project Documentation

The complete technical documentation covers the AI Agent architecture, Google Drive document validation, document preparation, content-aware Notion block generation, and final page creation.

**[View Complete Google Docs to Notion Formatter AI Agent Documentation (PDF)](./pdf_documentation/google_docs_to_notion_formatter_ai_agent_documentation.pdf)**

The document includes the main AI Agent architecture, three connected workflow tools, Google Drive document evidence, Telegram interactions, and workflow testing screenshots.

---

## 🎯 Project Overview

The Google Docs to Notion Formatter AI Agent was developed to automate the process of transforming existing Google Docs into properly structured Notion documents.

Users interact with the system through Telegram using natural-language requests.

The main AI Agent interprets the user's intent and determines whether the request is a document-processing action or an informational query.

For document-processing requests, the system validates the requested Google document, retrieves its content, processes the information, and prepares suitable Notion blocks.

The content is structured according to what the document actually contains rather than applying the same formatting to every document.

Once the Notion blocks are prepared and validated, they are sent to the selected Notion page. The user then receives a confirmation message containing a direct link to the completed Notion document.

The system also supports informational queries, such as retrieving the available documents from Google Drive, without unnecessarily executing the document-preparation and block-creation workflows.

---

## ✨ Key Capabilities

### 📄 Google Docs Validation

- Validates the requested Google document before processing.
- Searches Google Drive for the requested document.
- Checks document name, ID, type, link, and read permissions.
- Allows processing to continue only when the document passes validation.
- Prevents the document-processing workflow from proceeding with invalid or inaccessible document references.

### 🧠 Content-Aware AI Document Processing

- Retrieves the content of validated Google Docs.
- Cleans and prepares the extracted document content.
- Handles large documents by splitting them when required.
- Analyses the actual content and its structure.
- Determines suitable Notion block types based on the document content.
- Prepares organised content instead of applying a uniform text-only format.

### 🧱 Dynamic Notion Block Generation

Supports structured Notion content such as:

- Headings
- Paragraphs
- Bulleted lists
- Numbered lists
- Tables
- Code blocks
- Coloured callouts
- Other suitable Notion block structures

The objective is to produce a properly organised Notion page that reads like a structured document rather than a simple text dump.

### 🔗 Automated Notion Page Preparation

- Validates the prepared Notion block payload.
- Passes the generated blocks to the Notion preparation workflow.
- Sends the prepared content to the selected Notion page.
- Handles block creation through the connected Notion API workflow.
- Supports processing larger block collections through a loop-based creation process.

### 💬 Telegram-Based Interaction

- Accepts document-processing requests through Telegram.
- Supports informational queries about available documents.
- Provides document-processing status and completion feedback.
- Returns a direct Notion page URL after successful document creation.

### 🔍 Query-Based Request Handling

The main AI Agent distinguishes between document actions and informational queries.

For example, when a user asks for the available documents, the system uses the document-validation/listing capability to retrieve the available document information.

For this query path, the document-preparation and Notion block-creation tools do not run.

This keeps informational requests separate from document-generation operations.

---

## 🏗️ System Architecture

The project follows a modular AI Agent architecture consisting of a central Telegram interface and three dedicated workflow tools.

### 1. Main Telegram AI Agent

The main AI Agent acts as the central interaction and orchestration layer.

It receives Telegram messages, interprets the user's intent, and determines which operation is required.

The Agent integrates:

| Component | Responsibility |
|---|---|
| Telegram Trigger | Receives user messages |
| OpenRouter Chat Model | Provides AI model integration |
| Simple Memory | Maintains conversational context |
| Document Validation Tool | Validates documents and supports document-related queries |
| Document Preparation Tool | Retrieves and prepares document content |
| Notion Block Preparation Tool | Validates and creates the prepared Notion blocks |
| Telegram Response | Returns status messages and document links |

The three workflow tools are connected to the main AI Agent, allowing the Agent to coordinate document-processing operations without placing the entire implementation into one large workflow.

### 2. Document Validation Workflow

**First Tool — Google Drive Document Validation**

This workflow validates the Google document requested by the user.

The processing sequence includes:

1. Receives the document-related request from the main Agent.
2. Prepares and validates the incoming document information.
3. Checks the request through conditional validation.
4. Searches Google Drive for the requested file.
5. Confirms relevant document properties, including name, ID, type, link, and read permission.
6. Returns the validation result to the main Agent.

This ensures that document processing only proceeds when the requested source document is accessible and valid.

### 3. Document Preparation Workflow

**Second Tool — Document Retrieval & Preparation**

After successful validation, this workflow retrieves and prepares the Google Docs content.

Its responsibilities include:

- Retrieving document information.
- Extracting the document content.
- Cleaning and preparing the extracted information.
- Splitting large documents when required.
- Validating document size and prepared content.
- Preparing the content for the main AI Agent's Notion formatting process.

The prepared document information is then used for content-aware block generation.

### 4. Notion Block Preparation Workflow

**Third Tool — Notion Block Creation**

This workflow handles the validation and creation of the generated Notion blocks.

The processing sequence includes:

1. Receives the prepared block information.
2. Validates the incoming payload.
3. Checks whether the preparation is successful.
4. Iterates through the prepared block collection using a loop.
5. Creates the corresponding Notion block content through HTTP requests.
6. Uses controlled waiting between block-creation requests.
7. Prepares the final execution output.

This separates the content-generation process from the actual Notion API operations and provides a dedicated workflow for publishing the prepared blocks.

### 5. Final Notion Publication & Telegram Response

After successful Notion block creation, the main Agent receives the result and prepares the final response.

The user receives:

- A completion confirmation.
- A direct link to the generated Notion document.

The direct link allows the user to open the newly created Notion page without manually searching for it.

---

## 🔄 End-to-End Processing Flow

The complete document-processing sequence is:

1. User submits a document-processing request through Telegram.
2. The main AI Agent interprets the request.
3. The Document Validation Tool checks the requested Google Doc.
4. Google Drive validation confirms the document details and accessibility.
5. The Document Preparation Tool retrieves, cleans, and prepares the document content.
6. Large documents are split when required.
7. The main Agent analyses the prepared content and determines appropriate Notion block structures.
8. The Notion Block Preparation Tool validates and processes the generated blocks.
9. The workflow creates the Notion blocks through the Notion API.
10. The user receives a successful completion message with the direct Notion page URL.

---

## 🔀 Query & Action Separation

The system distinguishes informational queries from document-processing actions.

| User Intent | System Behaviour |
|---|---|
| List available documents | Retrieves available document information from Google Drive |
| Ask an informational question | Handles the query through the main Agent |
| Process a Google Doc | Executes document validation and preparation |
| Format content for Notion | Generates appropriate Notion block structures |
| Create the Notion document | Executes the Notion block preparation workflow |
| Complete document creation | Returns confirmation and direct Notion link |

**Important:** When the user makes an informational query, the document-preparation and Notion block-creation tools do not run. This avoids unnecessary document retrieval and block-generation operations.

---

## 🧪 Workflow Testing & Validation

A separate workflow tester was created to test the three sub-workflow tools independently before connecting them to the main AI Agent.

The testing environment contains dedicated input and execution paths for:

| Test Component | Purpose |
|---|---|
| Document Validation | Tests Google Drive document validation |
| Document Preparation | Tests document retrieval and content preparation |
| Notion Block Preparation | Tests Notion block payload validation and creation |

This allows the individual workflow components to be tested independently before being used through the central AI Agent.

The project documentation includes the workflow tester architecture and the individual tool workflow diagrams.

---

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| AI Agent | Request interpretation and tool coordination |
| OpenRouter | Chat model integration |
| Telegram Bot API | User interaction and final responses |
| Google Drive | Document discovery and validation |
| Google Docs | Source document content |
| Notion API | Structured block creation and page content |
| HTTP Request | API communication with Notion |
| Simple Memory | Conversational context |
| Code Nodes | Data preparation and validation |
| Loop Processing | Iterative Notion block creation |
| Structured Workflow Tools | Modular document-processing operations |

---

## 🖼️ Architecture & Implementation Evidence

The project documentation includes practical evidence of the complete implementation:

- Main Telegram AI Agent architecture.
- Document validation workflow.
- Document preparation workflow.
- Notion block creation workflow.
- Google Drive available-document listing.
- Telegram informational query output.
- Final Notion document creation confirmation.
- Workflow tester used to validate the three connected tools.

**[Explore the Complete Architecture & Implementation Documentation](./pdf_documentation/google_docs_to_notion_formatter_ai_agent_documentation.pdf)**

---

## 🎥 Demonstration Video & Implementation Access

One detailed demonstration video has been recorded for this project.

The recording covers the system architecture, individual workflow tools, Google Docs validation, document retrieval and preparation, Notion block generation, and practical execution through Telegram.

It demonstrates how the separate workflow components operate and how the complete document-processing process is coordinated by the main AI Agent.

### Why the Demonstration Video Is Not Publicly Uploaded

The recording contains implementation-specific and environment-related information, including connected-account details, document references, identifiers, and internal configuration.

To avoid exposing sensitive information or operational details, the demonstration recording is being retained privately rather than uploaded to a public video platform.

The recording is available for a controlled technical walkthrough when required for project evaluation or an authorised technical review.

### Complete n8n Workflow JSON Exports

The complete n8n workflow JSON exports have also been retained separately.

They are not uploaded to this public repository or hosted in a separate private GitHub repository. This is a deliberate decision to protect the complete workflow implementation and environment-specific configuration from unrestricted distribution.

The workflow exports can be made available for an authorised technical review after sensitive credentials, identifiers, and environment-specific values have been removed or safely substituted.

This public repository focuses on the project architecture, technical documentation, workflow diagrams, and implementation evidence without exposing the complete underlying workflow assets.

---

## ⚙️ Engineering Focus

This project demonstrates practical experience in designing and coordinating an AI-powered document-processing system involving:

- Modular AI Agent architecture.
- Workflow tool integration.
- Intent-based request handling.
- Google Drive document validation.
- Document retrieval and content preparation.
- Large-document processing and splitting.
- Content-aware document formatting.
- Structured Notion block generation.
- Notion API integration through HTTP requests.
- Loop-based block creation.
- Query and action separation.
- Independent sub-workflow testing.
- Telegram-based user interaction.
- Automated document publication and link delivery.

The architecture separates document validation, document preparation, and Notion block creation into dedicated workflow tools, making the implementation easier to test, maintain, and extend.

---

## 🏁 Project Outcome

The Google Docs to Notion Formatter AI Agent demonstrates how AI-powered document understanding can be combined with workflow automation and API-based content creation.

By validating source documents, retrieving and preparing their content, and generating appropriate Notion blocks based on document structure, the system automates the transformation of Google Docs into organised Notion pages.

The separate workflow tools provide modular processing, while the main AI Agent coordinates requests and handles both informational queries and document-generation actions.

The result is an automated document-formatting solution that transforms source content into structured Notion documentation and provides users with a direct link to the completed page.
