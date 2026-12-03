# WhatsApp AI Support & Sales Agent (n8n + Gemini + Supabase RAG)

An end-to-end 24/7 WhatsApp customer support and sales automation system built with **n8n**, **WhatsApp Cloud API**, **Google Gemini**, **Supabase Vector Store**, and **Postgres Chat Memory**.

## Business Problem Solved
Retail businesses lose leads and sales when customer inquiries go unanswered after hours or when staff spend hours answering repetitive questions about product prices, sizes, colors, delivery, and store policies. This system automates instant, accurate responses using verified catalog data while seamlessly escalating complex inquiries, order confirmations, and non-text messages to human staff.

## Repository Contents

### 1. `Whatsapp AI Support Agent.json` (Main Production Workflow)
Handles incoming WhatsApp messages in real time:
- **Webhook Verification & Fast Acknowledgement:** Validates Meta webhook subscriptions (`hub.mode`, `hub.verify_token`, `hub.challenge`) and immediately returns `200 OK` to prevent Meta webhook retries.
- **Deduplication & Message Filtering:** Tracks processed `message.id` values in workflow static data for 10 minutes to prevent duplicate replies, and separates valid text/interactive button replies from non-text media (voice notes, images, documents).
- **Multilingual RAG AI Agent:** Powered by `models/gemini-3.5-flash-lite` with **Postgres Chat Memory** (keyed by customer phone number) and **Supabase Vector Store** retrieval. Automatically detects and replies 100% in **English**, **Haitian Creole**, or **French** using strictly verified catalog data without hallucinating prices or availability.
- **Smart Human Handoff:** Detects `[HANDOFF]` triggers (requests for a human agent, complaints, or confirmed orders with customer details) to send an instant email alert to the team via Gmail while confirming handoff to the customer on WhatsApp.
- **Non-Text Media Fallback:** Sends a polite fallback reply to customers who send voice notes, photos, or documents and notifies the team via email to follow up manually.

### 2. `Load Mode Kevin Catalog.json` (Knowledge Base Ingestion Workflow)
Prepares and loads product catalogs, pricing, sizes, colors, delivery details, and store policies into the **Supabase Vector Store** using **Google Gemini Embeddings** so the AI agent always retrieves up-to-date store information.

## Tech Stack
- **Orchestration:** n8n
- **Messaging API:** Meta WhatsApp Cloud API (`v25.0`)
- **LLM & Embeddings:** Google Gemini (`models/gemini-3.5-flash-lite` & Gemini Embeddings)
- **Vector Database (RAG):** Supabase (`pgvector`)
- **Conversation Memory:** PostgreSQL
- **Team Alerts:** Gmail

## Setup Instructions
1. **Load the Knowledge Base:** Import `Load Mode Kevin Catalog.json` into n8n, connect your Supabase and Google Gemini credentials, and run the workflow to populate your `documents` vector table.
2. **Import the Main Agent:** Import `Whatsapp AI Support Agent.json` into n8n.
3. **Configure Placeholders:** Replace all placeholder values (`YOUR_PHONE_NUMBER_ID`, `RECIPIENT_PHONE_NUMBER`, `your-webhook-path`, `YOUR_VERIFY_TOKEN`, and `your-email@example.com`).
4. **Connect Credentials:** Add your WhatsApp Cloud API Bearer token (HTTP Header Auth), Google Gemini API key, Postgres database, Supabase API, and Gmail OAuth2 credentials.
5. **Activate & Connect Meta:** Activate the workflow in n8n and configure the production webhook URL and verify token in your Meta App Dashboard.
