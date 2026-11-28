# Secure AI Invoice and Payment Follow-up Agent

**Repository:** [harmlessone/ai-invoice-follow-up-agent](https://github.com/harmlessone/ai-invoice-follow-up-agent)

## Context

Invoice follow-up automation is risky when it treats payment data, reminders and customer replies as simple text processing. A safe implementation must reconcile payments exactly, prevent duplicate processing, stop reminders after terminal events, respect disputes and payment-plan requests, and make uncertain cases visible to a person.

This is an independent public portfolio project. It uses a fictional company and synthetic identifiers.

## What I built

- A FastAPI service for invoice creation, lookup, reply processing, follow-up runs and signed payment webhooks.
- Exact `Decimal` arithmetic for partial and full payment reconciliation.
- Idempotency controls so duplicate payment events are recognized without applying a payment twice.
- HMAC verification for payment webhooks plus API authentication, request-size limits, rate limits, request IDs and security headers.
- A deterministic, auditable reply classifier for paid notices, disputes, payment-plan requests, human requests and unknown replies.
- A reminder policy with minimum spacing, reminder caps and terminal-state blocking.
- Human escalation and manual reconciliation paths for disputed or ambiguous invoices.
- Durable SQLite storage with WAL, an audit-event trail, bounded delivery retries and dead-letter handling.
- Docker, Compose, health checks, CI, a threat model, an operations guide, an integration guide and a security policy.

## Verification

The published implementation was verified with:

- **61 automated tests passed**
- **98.31% measured code coverage**
- Ruff lint and format checks passed
- Python byte-compilation passed
- Production dependency audit reported no known vulnerabilities
- GitHub Actions completed successfully
- Docker image build completed successfully in GitHub Actions

The work was developed in five logical commits, reviewed through [pull request #2](https://github.com/harmlessone/ai-invoice-follow-up-agent/pull/2), and tracked by [issue #1](https://github.com/harmlessone/ai-invoice-follow-up-agent/issues/1).

## Evidence boundaries

This project does not contain client invoices, real customer contacts, payment credentials or external messaging calls. It has not been presented as a live accounting integration or a client deployment. No claims are made about recovered revenue, reduced days-sales-outstanding, payment accuracy in production or customer acceptance; those outcomes require evidence from an authorized deployment.
