# Setup

How to import and wire the Debt Negotiation and Settlement Agent in your own n8n instance. The exported workflows ship with placeholders only, so you will reconnect every credential and ID to your own environment.

## Prerequisites

### Services

- An n8n instance (self-hosted or cloud) with the LangChain nodes available.
- A WhatsApp gateway via Evolution API, with a connected instance and the inbound webhook enabled.
- A Supabase project (Postgres plus pgvector) for debtor records, chats, and negotiation status.
- A PostgreSQL database for agent chat memory, message history, and negotiation context. This can be the same Supabase Postgres or a separate instance.
- A Redis instance for the message debounce buffer and per-contact idempotency locks.
- An OpenAI account for the agent LLM, the classifier, message formatting, and embeddings.
- A Google Cloud project with Google Docs and Google Drive APIs enabled, plus a shared drive that holds the settlement-agreement template and output folders.
- Access to an external monetary-index API (INPC/IPCA) for the amount-correction step.

### Credentials to create in n8n

Create these credentials first; every value below is a placeholder you replace with your own.

| Credential | Used by | Placeholder |
| --- | --- | --- |
| Evolution API key | inbound + outbound + settlement | `{{EVOLUTION_API_KEY}}` |
| Evolution API base URL | inbound + outbound + settlement | `https://example.com` |
| Supabase API | lookup, settlement, inbound, agent | `{{SUPABASE_URL}}` / `{{SUPABASE_SERVICE_KEY}}` |
| Postgres (memory + state) | agent, inbound, message handling | `{{POSTGRES_CONNECTION}}` |
| Redis | inbound (debounce + locks) | `{{REDIS_CONNECTION}}` |
| OpenAI API | agent, classifier, embeddings | `{{OPENAI_API_KEY}}` |
| Google Docs / Drive OAuth2 | settlement agreement | `{{GOOGLE_OAUTH}}` |
| Monetary-index API | amount correction | `{{INDEX_API_KEY}}` |

### Google Docs and Drive IDs

The settlement-agreement workflow references these placeholders. Replace them with the IDs from your own Google workspace:

- `{{GOOGLE_DOC_TEMPLATE_ID}}` and `{{GOOGLE_DOC_TEMPLATE_GUARANTOR_ID}}`: the two settlement-agreement templates (standard and with guarantor).
- `{{GOOGLE_SHARED_DRIVE_ID}}`: the shared drive that holds the templates and output.
- `{{GOOGLE_FOLDER_ID}}`: the parent folder where per-debtor folders are created.

### Database tables

Provision the tables the workflows expect in Supabase/Postgres. Names are kept from the export so you can match them quickly:

- `debitos_inadimplentes`: defaulter debts (CPF, original value, due date, company).
- `empresas`: creditor company data used to fill the contract.
- `dados_cliente`: debtor profile and contact.
- `contexto_negociacao`: negotiation context, UPSERTed on `sessionid`.
- `chats`, `chat_messages`, `concessionaria_mensagens`: conversation and message history.
- A vector table for the RAG knowledge base, with the matching embeddings dimension.

## Import order

Import the sub-workflows first so the main agent can resolve its tool references, then the main agent, then the inbound entry point last.

1. `workflows/amount_correction.json`
2. `workflows/payment_options.json`
3. `workflows/settlement_agreement.json`
4. `workflows/message_handling.json`
5. `workflows/customer_lookup.json`
6. `workflows/main_agent.json`
7. `workflows/inbound_orchestration.json`

> Note: each executeWorkflow tool in `main_agent.json` references a sub-workflow by its n8n workflow ID. After importing, open the main agent and repoint each tool to the ID that n8n assigned in your instance. The agent also references an external negotiation sub-agent that is not part of this export; either supply your own or remove that tool.

## Steps

1. Create every credential listed above in n8n.
2. Import the seven workflows in the order shown.
3. In each workflow, open the credential selectors (Supabase, Postgres, Redis, OpenAI, Google, HTTP/Evolution) and bind them to the credentials you created.
4. Replace the Google template, drive, and folder placeholders in `settlement_agreement.json`.
5. Replace `{{EVOLUTION_API_KEY}}`, the Evolution base URL, `{{OPERATOR_PHONE}}`, and `{{TEST_CONTACT_PHONE}}` with your real values in the inbound, outbound, and settlement workflows.
6. In `main_agent.json`, repoint each executeWorkflow tool to the imported sub-workflow IDs.
7. Provision the database tables and seed the RAG knowledge base.
8. Point the Evolution API instance webhook at the inbound workflow webhook URL.
9. Send a test message from a whitelisted contact and confirm the triage, lookup, correction, and reply path runs end to end.
10. Activate the workflows once the happy path works.
