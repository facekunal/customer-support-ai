# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI Customer Support Automation system — a production-ready RAG-based support agent that resolves 60–80% of repetitive queries and escalates the rest to humans. Intended to be sold as a service (setup fee + monthly retainer).

See [docs/PRD.md](docs/PRD.md) for full product requirements.

## Planned Architecture

The system has five layers:

1. **Knowledge Base Layer** — FAQs, help docs, PDFs, and prior tickets processed into structured Q&A pairs and embeddings
2. **Vector DB** — Pinecone / Weaviate / FAISS stores embeddings for semantic retrieval
3. **AI Response Layer** — RAG pipeline: retrieve relevant context → send context + query to LLM (Gemini or OpenAI) → return response with confidence score
4. **Backend API Layer** — Node.js (Express/NestJS) or Python (FastAPI) handles routing, rate limiting, prompt templates, confidence scoring, and logging
5. **Channel Adapters** — Website chat widget, email auto-responder, optional WhatsApp/SMS

Human escalation triggers on low confidence, billing/complaint keywords, or negative sentiment, routing to CRM (HubSpot/Salesforce) or ticketing (Zendesk/Intercom) with Slack notification.

## Key Design Rules

- **Always include human fallback** — escalation is non-negotiable, not an afterthought
- **Confidence scoring on every response** — drives escalation decisions; log the score alongside the response
- **Start narrow** — implement for one channel and one niche before expanding
- **Knowledge base quality gates** — validate Q&A pairs before indexing; garbage in = garbage out

## Tech Stack Decisions (to be finalized)

| Layer | Options |
|-------|---------|
| Backend | Node.js (Express/NestJS) or Python (FastAPI) |
| LLM | Gemini or OpenAI |
| Vector DB | Pinecone, Weaviate, or FAISS |
| Channels | Chat widget, email, WhatsApp |
| CRM/Ticketing | HubSpot, Salesforce, Zendesk, Intercom |

## Environment

Copy `.env.example` to `.env` (once created). Never commit `.env` — it is gitignored. AI tool directories (`.claude/`, `.cursor/`, `.gemini/`, etc.) are also gitignored.
