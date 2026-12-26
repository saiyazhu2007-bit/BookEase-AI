# BookEase AI – Agentic AI-Based Intelligent Booking Assistant

BookEase AI is an AI-powered booking assistant designed to simplify travel and accommodation booking through natural language conversations. It uses an AI Agent, LangChain components, Retrieval-Augmented Generation (RAG), n8n automation, and Supabase to provide users with booking assistance and FAQ-based responses.

## Project Overview

The system allows users to interact with an AI assistant to explore services, ask questions, and request bookings. It combines conversational AI with database operations and a knowledge retrieval system.

## Key Features

- **AI-Powered Chatbot:** Understands and responds to user queries using Google Gemini.
- **Agentic AI Workflow:** Uses an AI Agent in n8n to coordinate tools and respond to user requests.
- **RAG-Based FAQ Retrieval:** Retrieves relevant information from a Supabase vector database.
- **Booking Assistance:** Supports hotel, flight, train, bus, and holiday package booking requests.
- **Database Integration:** Uses PostgreSQL through Supabase to manage customer, service, booking, and payment information.
- **Duplicate Booking Prevention:** Checks for an existing booking before attempting to create another.
- **Conversational Memory:** Uses Simple Memory to maintain conversational context.
- **Automated Workflows:** Uses n8n to connect AI, database operations, and webhook-based interactions.

## Technology Stack

| Component | Technology |
|---|---|
| AI Model | Google Gemini |
| Workflow Automation | n8n |
| AI Agent Framework | LangChain components in n8n |
| Retrieval-Augmented Generation | RAG |
| Vector Database | Supabase Vector Store |
| Database | PostgreSQL |
| Embeddings | Google Gemini Embeddings |
| Backend Integration | Webhooks |
| Frontend | Lovable |

## System Architecture

```text
                  User
                   |
                   v
             BookEase AI UI
                   |
                   v
             n8n Webhook
                   |
                   v
              AI Agent
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Gemini   RAG Tool  Database Tools
                  |          |
                  v          v
             Supabase     PostgreSQL
             Vector DB    Database
                  |          |
                  +-----+----+
                        |
                        v
                 AI Response
                        |
                        v
                       User
```

## Workflows

This repository contains two n8n workflows.

### 1. Main Booking Workflow

File: `n8n-workflow.json`

This is the primary conversational booking workflow.

Responsibilities:
- Receives user requests through webhooks.
- Processes messages using the Google Gemini-powered AI Agent.
- Retrieves FAQ information through the Supabase Vector Store.
- Queries available services from PostgreSQL.
- Checks existing bookings before creating new bookings.
- Uses conversational memory to maintain context.
- Returns responses to the user.

### 2. FAQ Ingestion Workflow

File: `BookEase_FAQ_Ingestion.json`

This workflow prepares FAQ information for retrieval by the AI Agent.

Responsibilities:
- Generates FAQ content using a JavaScript Code node.
- Loads the content through the Default Data Loader.
- Generates embeddings using Google Gemini Embeddings.
- Inserts documents into the Supabase Vector Store.

The workflow can be executed manually whenever the FAQ knowledge base needs to be updated.

## Retrieval-Augmented Generation (RAG)

BookEase AI uses RAG to improve the accuracy of responses to frequently asked questions.

The process works as follows:

1. FAQ information is prepared in the ingestion workflow.
2. Google Gemini Embeddings converts the FAQ content into vector embeddings.
3. The embeddings and document content are stored in Supabase.
4. When a user asks a question, the AI Agent retrieves relevant documents.
5. Google Gemini generates a response using the retrieved information.

This approach helps the assistant answer questions using the project's knowledge base rather than relying only on the language model's general knowledge.

## Database Structure

The Supabase PostgreSQL database contains the following tables:

- `customers` – Stores customer information.
- `services` – Stores available booking services and prices.
- `bookings` – Stores booking records and booking status.
- `payments` – Stores payment-related information.
- `support_queries` – Stores customer support queries.
- `documents` – Stores FAQ documents, metadata, and vector embeddings for RAG.

## Booking Logic

Before creating a booking, the AI Agent checks whether an existing booking matches the customer, service, and booking date.

- If a matching booking exists, it avoids creating a duplicate.
- If no matching booking exists, it can proceed with the booking creation process according to the workflow.

Actual booking and payment information is verified using the database.

## Testing

The following RAG scenarios have been tested:

| Test scenario | Expected behaviour |
|---|---|
| Ask for hotel booking price | Retrieves the hotel demo price |
| Ask for available services | Lists services and demo prices |
| Ask about unavailable cancellation policies | Avoids inventing policy details |

Booking creation, duplicate prevention, and payment operations should be independently tested end to end before production use.

## Setup Instructions

1. Clone or download this repository.
2. Import `n8n-workflow.json` into n8n.
3. Configure the required Google Gemini, PostgreSQL, and Supabase credentials.
4. Create and configure the required Supabase tables and vector extension.
5. Import `BookEase_FAQ_Ingestion.json` into n8n.
6. Configure the Supabase Vector Store and Gemini Embeddings nodes.
7. Execute the FAQ ingestion workflow to populate the vector database.
8. Activate the main workflow and configure the frontend to use the appropriate webhook URL.

**Note:** Replace credentials and webhook URLs with your own configuration. Never expose API keys, database passwords, or Supabase secret keys in a public repository.

## Future Enhancements

- Improved FAQ knowledge base with more detailed policies.
- Enhanced booking validation and error handling.
- Payment gateway integration.
- Better conversational context management.
- Authentication and role-based access control.
- Expanded testing and production deployment.

## Project Status

**Functional Academic Prototype**

The core AI chatbot and RAG-based FAQ retrieval have been implemented and tested. Additional end-to-end testing, security validation, and deployment improvements are required before production use.

## Author

**Sai Yazhini**

- GitHub: https://github.com/saiyazhu2007-bit
- LinkedIn: https://www.linkedin.com/in/sai-yazhini-437847375/
