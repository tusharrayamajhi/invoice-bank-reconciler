# Multi-Format Invoice & Bank Statement Reconciler

> Role: Forward Deployed AI Engineer (FDE) · Project 1
> Build order: 11 of 40 · Status: not started

## Goal
Ingest messy PDFs/scans via n8n, extract line items into strict schemas, and run a LangGraph matcher against PostgreSQL ledgers with a Slack human-approval gate before posting journal entries.

## Stack
n8n, Python (FastAPI), LangGraph, PostgreSQL, OCR (Tesseract or cloud OCR), Pydantic, Slack API, Docker

## Build plan
1. Build an n8n intake workflow for PDF/scan uploads (email + webhook)
2. OCR and LLM extraction into a strict Pydantic schema with validation and retry on failure
3. LangGraph matcher: exact, fuzzy-name, and amount/date-tolerance matching against PostgreSQL ledger tables
4. Slack approval gate: nothing posts to the ledger without an explicit approve action; log every decision

## Definition of done
Seed set of 50 messy synthetic invoices/statements; report match precision/recall; zero journal entries posted without approval.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
