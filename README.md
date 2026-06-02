<div align="center">

# Debt Negotiation and Settlement Agent

**A WhatsApp AI agent that negotiates overdue debts with defaulters end to end, recalculates the legally correct balance from official inflation indices, and drafts the settlement contract automatically.**

![n8n](https://img.shields.io/badge/n8n-workflow_orchestration-0d1117?style=flat-square&logo=n8n&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-AI_agent-0d1117?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM_+_embeddings-0d1117?style=flat-square&logo=openai&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_+_pgvector-0d1117?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-memory_+_state-0d1117?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-debounce_+_locks-0d1117?style=flat-square&logo=redis&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Evolution_API-0d1117?style=flat-square&logo=whatsapp&logoColor=white)

</div>

## The Problem

Legal and collections teams have to reach large volumes of defaulters over a messaging channel to negotiate and settle overdue debts. Done by hand, every case is the same slow ritual: look up the debtor and their outstanding balance, recalculate the legally correct amount (monetary correction by an official index plus interest from the original due date), present acceptable payment plans, and draft a settlement agreement.

This does not scale, it is inconsistent between operators, and it is error prone. A miscalculated balance or a wrong template clause is not a cosmetic bug here, it is direct legal and financial risk.

## The Solution

One orchestrator plus six specialized sub-workflows. An inbound orchestration workflow receives messages, buffers and debounces rapid bursts, and triages intent. A customer-lookup workflow finds or creates the defaulter record and loads their negotiation status. The main AI agent (an LLM with retrieval-augmented knowledge, persistent conversation memory, and calculator/reasoning tools) drives the conversation and decides which sub-workflow to call on each turn.

The deterministic financial and legal logic lives outside the model: dedicated sub-workflows recalculate the corrected debt (official inflation index plus simple interest), compute lump-sum and installment options from that corrected balance minus any down payment, and generate the settlement agreement document from structured debtor data. A separate outbound workflow splits replies into natural chat bubbles, classifies whether to keep the bot or hand off to a human agent, and persists the full chat history.

| Sub-workflow | File | Role |
| --- | --- | --- |
| Inbound orchestration | [`workflows/inbound_orchestration.json`](workflows/inbound_orchestration.json) | Receives channel messages, debounces bursts in Redis, transcribes audio, triages intent, and forwards a clean message with debtor context. |
| Customer lookup | [`workflows/customer_lookup.json`](workflows/customer_lookup.json) | Finds or creates the defaulter record keyed by phone/CPF and loads the persisted negotiation status. |
| Main agent | [`workflows/main_agent.json`](workflows/main_agent.json) | The reasoning LLM agent. Holds memory and RAG, runs intent triage, and routes to each capability as an executeWorkflow tool. |
| Amount correction | [`workflows/amount_correction.json`](workflows/amount_correction.json) | Recomputes the corrected debt deterministically: official index (INPC/IPCA) correction factors plus 1%/month simple interest from the due date. |
| Payment options | [`workflows/payment_options.json`](workflows/payment_options.json) | Builds lump-sum and installment plans from the corrected balance minus any down payment, computed in cents to avoid rounding drift. |
| Settlement agreement | [`workflows/settlement_agreement.json`](workflows/settlement_agreement.json) | Generates the contract from a Google Docs template, filling debtor, company and financial fields, into a per-debtor Drive folder. |
| Message handling / outbound | [`workflows/message_handling.json`](workflows/message_handling.json) | Splits replies into at most three human-feeling bubbles with timed waits, classifies bot vs human, and persists chat history. |

## Architecture

```mermaid
flowchart TD
    INB["Inbound orchestration<br/>debounce + triage"]
    LOOK["Customer lookup<br/>find-or-create defaulter"]
    AGENT["Main AI agent<br/>memory + RAG + tool router"]
    CORR["Amount correction<br/>index + interest"]
    PAY["Payment options<br/>lump-sum + installments"]
    DOC["Settlement agreement<br/>contract generation"]
    OUT["Message handling / outbound<br/>bubbles + classifier"]
    HUMAN["Human escalation<br/>operator group"]

    INB -->|resolve session| LOOK
    INB -->|triaged message + context| AGENT
    AGENT -->|tool: corrigir_valor| CORR
    AGENT -->|tool: formas_pagamento| PAY
    AGENT -->|tool: termo_de_acordo| DOC
    AGENT -->|reply| OUT
    OUT -->|classifier hands off| HUMAN
```

## How It Works

1. A WhatsApp message arrives on the Evolution API webhook. The inbound workflow writes it to a Redis debounce buffer so several quick messages collapse into one turn, transcribes audio when needed, and triages intent.
2. Customer lookup resolves the contact to a defaulter record (find or create, keyed by phone/CPF) and loads the persisted negotiation status so the agent knows where the conversation left off.
3. The main agent runs with Postgres-backed memory and a retrieval-augmented knowledge base. It performs intent triage, collects and validates the CPF, then calls tools as needed.
4. For figures, the agent never guesses. It calls the amount-correction sub-workflow, which picks the correct index by cutoff date, multiplies the monetary-correction factors over the delinquency period, and applies 1%/month simple interest. Payment options are derived from that corrected balance, computed in cents.
5. Once a plan and due date are chosen and the address is confirmed, the agent calls the settlement-agreement sub-workflow, which copies a Google Docs template and fills every placeholder from structured debtor and company data.
6. The outbound workflow turns the reply into natural chat bubbles with timed waits, decides bot vs human via a text classifier, posts a summary to the operator group on handoff, and persists the full history.

## Engineering Decisions

**Sub-workflow decomposition with the agent as a tool router.** Each capability (amount correction, payment options, settlement-agreement generation, customer data) is a separate executeWorkflow tool rather than one monolith. The agent decides which to invoke and IF/Switch nodes route between them. This isolates the deterministic financial and legal logic from the probabilistic LLM, keeps each piece independently testable and reusable, and lets the agent compose them per turn.

**Deterministic amount correction isolated from the LLM.** Debt recalculation runs in dedicated Code nodes plus an external official-index (INPC/IPCA) API call, not in the language model. A cutoff date selects the correct index, correction factors are multiplied over the delinquency period, and 1%/month simple interest is applied, so amounts are legally defensible and reproducible instead of hallucinated. Payment options are computed in cents to avoid rounding drift across installments.

**Stateful negotiation context plus idempotency guards.** State persists across turns: Postgres-backed chat memory for the agent, a negotiation-context table UPSERTed ON CONFLICT(sessionid) so re-runs overwrite rather than duplicate, and find-or-create on the defaulter keyed by phone/CPF. Inbound messages are debounced in Redis, and a per-contact TTL block key stops the bot from replying over a live human handoff.

**Channel-aware outbound formatting and human handoff.** A separate outbound workflow keeps presentation and escalation out of the reasoning agent: an LLM splits long messages into at most three natural bubbles with timed waits, a text classifier decides bot vs human routing, and escalation paths post a conversation summary to an operator group. Message persistence is centralized here.

## Result / Impact

- Automates first-line debtor negotiation end to end, freeing collections and legal staff to handle only escalations.
- Produces consistent, legally defensible debt amounts by computing correction and interest deterministically from official indices.
- Generates settlement agreements automatically from structured debtor data, removing manual drafting and template mistakes.
- Scales conversational debt negotiation across many simultaneous defaulters on a single messaging channel.
- Preserves full conversation and negotiation state, enabling smooth bot-to-human handoff and auditability.

_Generalized metrics. Gabriel: drop in real numbers if you have them._

## Stack

- n8n for workflow orchestration, with sub-workflows exposed as agent tools.
- n8n LangChain nodes: AI Agent, LLM chains, text classifier, embeddings, vector store, output parser.
- OpenAI for the LLM and embeddings.
- Supabase as the Postgres-backed data store and pgvector vector store.
- PostgreSQL for chat memory, message history, and negotiation context.
- Redis for the debounce buffer and idempotency locks.
- Evolution API for WhatsApp messaging.
- External monetary-index API (INPC/IPCA) for correction factors.
- Google Docs and Google Drive for document generation.
- JavaScript Code nodes for the financial calculations.

## Repository Layout

```
debt-negotiation-agent/
  README.md                 This case study
  docs/
    setup.md                Prerequisites, import order, and steps
  workflows/
    inbound_orchestration.json
    customer_lookup.json
    main_agent.json
    amount_correction.json
    payment_options.json
    settlement_agreement.json
    message_handling.json
  assets/
    demo.gif                Placeholder, see Demo
```

## How to Reproduce

See [docs/setup.md](docs/setup.md) for prerequisites, the import order (sub-workflows first, main agent last), and the wiring steps. All credentials, IDs, URLs, and secrets in the exported workflows are placeholders such as `{{EVOLUTION_API_KEY}}`, `{{GOOGLE_DOC_TEMPLATE_ID}}`, and `https://example.com`, so nothing real ships with this repo.

## Demo

![Demo](assets/demo.gif)

> Placeholder. Replace `assets/demo.gif` with a short screen capture of a negotiation conversation.

---

Built by [Gabriel Fraga](https://github.com/GabrielFragaa), Software & AI Engineer. [LinkedIn](https://www.linkedin.com/in/gabrielfragatech/) | [Email](mailto:gabrielfragatech@outlook.com)
