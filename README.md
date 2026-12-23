BookEase AI

BookEase AI is an AI-powered booking assistant built with n8n, Google Gemini, Supabase/PostgreSQL, and Lovable. It automates customer registration, answers service inquiries, prevents duplicate bookings, and creates new bookings directly in PostgreSQL through an intelligent conversational interface.

Problem Statement

Managing customer registrations and service bookings manually leads to slow response times, scheduling errors, and duplicate bookings. BookEase AI solves this by providing a 24/7 AI assistant connected directly to a relational database, ensuring accurate service information and enforcing duplicate booking checks before creating any new record.

Technologies Used

Orchestration & Backend: n8n

AI / LLM: Google Gemini (@n8n/n8n-nodes-langchain.lmChatGoogleGemini)

Database: Supabase / PostgreSQL

Frontend: Lovable (communicates via n8n Webhooks)

Architecture and Workflow

The n8n workflow (n8n-workflow.json) contains two independent webhook-driven flows:

1. Customer Registration Flow

Webhook (POST /customer-booking): Receives customer registration payloads (full_name, phone, email, address).

Insert rows in a table: Inserts the customer record into public.customers with an auto-generated created_at timestamp ({{ $now.toISO() }}).

Respond to Webhook: Returns a JSON response confirming registration along with the generated customer_id.

2. BookEase AI Chatbot Flow

Webhook1 (POST /bookease-ai-chat): Receives chat messages (body.message) and returns the last node's output.

AI Agent: Uses a structured system prompt to guide customers, answer questions, and strictly enforce duplicate booking prevention.

Google Gemini Chat Model: Powers reasoning and tool calling for the AI Agent.

Simple Memory: Window buffer memory connected to the AI Agent for conversation context (see Known Limitations below regarding session ID mapping).

PostgreSQL Tools:

Execute a SQL query in Postgres: Read-only tool to fetch available services from public.services (SELECT * FROM public.services LIMIT 5;).

check_existing_booking: Checks public.bookings for an existing record matching customer_id, service_id, and booking_date.

create_booking: Inserts a new booking into public.bookings with an initial status of pending only after check_existing_booking confirms no duplicate exists.

Main Features

Automated customer registration via webhook.

Conversational service discovery powered by Google Gemini.

Strict duplicate booking prevention before creating records.

Direct PostgreSQL integration for real-time data retrieval and booking creation.

Database Integration

The workflow expects the following tables in the public schema:

public.customers

customer_id (number, auto-generated primary key)

name (string, required)

email (string, required)

phone (string)

address (string)

created_at (dateTime)

public.services

Queried via SELECT * FROM public.services LIMIT 5; (service IDs, names, descriptions, prices).

public.bookings

booking_id (number, primary key)

customer_id (number)

service_id (number)

booking_date (dateTime)

status (string)

created_at (dateTime)

How to Import the Workflow into n8n

Open your n8n instance.

Create a new workflow or open the workflows menu.

Click the three-dot menu (...) in the top-right corner and select Import from File.

Select n8n-workflow.json.

Configure your credentials (see below) and activate the workflow.

How to Configure Credentials Independently

All credential references and account-specific IDs have been removed from n8n-workflow.json. After importing, reconnect the following credentials:

Google Gemini

Open the Google Gemini Chat Model node.

Create or select a Google Gemini(PaLM) Api credential.

Paste your own API key from Google AI Studio and save.

Supabase / PostgreSQL

In Supabase, go to Project Settings → Database and copy your PostgreSQL connection details (Host, Database, User, Password, Port).

In n8n, create a Postgres credential using those details (never commit passwords or service-role keys to GitHub).

Select this Postgres credential in all four database nodes:

Insert rows in a table

Execute a SQL query in Postgres

check_existing_booking

create_booking

Known Limitations

Simple Memory Session ID Mapping: In the exported workflow, the Simple Memory node (memoryBufferWindow) has empty parameters ({}). No session ID expression is currently mapped from the incoming Webhook1 payload. To maintain isolated conversations per user, update your frontend payload to include a unique sessionId (or customer_id) and configure Simple Memory to use Define below with ={{ $json.body.sessionId }}.

Service Query Limit: The Execute a SQL query in Postgres tool currently uses LIMIT 5;, so only the first 5 services are returned to the AI Agent.

Unverified End-to-End Execution: Because credentials were stripped for public sharing, the workflow must be reconnected to your own Gemini and Postgres instances and tested before production use.

Future Enhancements

Add session ID mapping to Simple Memory (or migrate to persistent PostgreSQL chat memory).

Remove the LIMIT 5 restriction on service retrieval or add filtering/search parameters.

Add payment gateway integration and booking status lookup/cancellation tools.