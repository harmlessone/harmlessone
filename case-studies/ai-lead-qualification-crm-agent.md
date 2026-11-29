# Secure AI Lead Qualification and CRM Routing Agent

**Repository:** [harmlessone/ai-lead-qualification-crm-agent](https://github.com/harmlessone/ai-lead-qualification-crm-agent)

## Context

Lead automation becomes unreliable when scoring rules are hidden, duplicate events create repeated CRM records, missing information is treated as fact, or follow-ups ignore consent. A safer implementation needs transparent evidence, idempotent intake, suppression controls, bounded retries and a clear path to human review.

This is an independent public portfolio project. It uses a fictional company and synthetic lead records.

## What I built

- A FastAPI service for authenticated lead intake, retrieval, requalification, consent, opt-out, human review and scheduled follow-up.
- HMAC verification for generic lead-source webhooks.
- Contact normalization, keyed contact fingerprints and duplicate-event protection.
- A deterministic, auditable score based only on submitted budget, timeline, pain points, company, demo request and email-domain evidence.
- Hot, warm and cold tiers with written scoring reasons and missing-evidence flags.
- Automatic provider-neutral CRM routing for qualified warm and hot leads.
- Human review when evidence is incomplete or an integration fails.
- Explicit consent, opt-out suppression, follow-up spacing and maximum-contact limits.
- Durable SQLite state with WAL and lifecycle audit events.
- Bounded CRM and follow-up retries with dead-letter handling.
- API authentication, production secret requirements, body-size limits, rate limits, request IDs and security headers.
- Docker, Compose, health checks, CI, a scoring guide, threat model, operations guide, integration guide and security policy.

## Verification

The published implementation was verified with:

- **85 automated tests passed**
- **97.72% measured code coverage**
- Ruff lint and format checks passed
- Bandit static security analysis passed
- Python byte-compilation passed
- Production dependency audit reported no known vulnerabilities
- GitHub Actions completed successfully
- Docker image build completed successfully in GitHub Actions

The work was developed in five logical commits, reviewed through [pull request #2](https://github.com/harmlessone/ai-lead-qualification-crm-agent/pull/2), and tracked by [issue #1](https://github.com/harmlessone/ai-lead-qualification-crm-agent/issues/1).

## Evidence boundaries

This project contains no scraped contacts, client leads, CRM credentials or external messaging calls. The included provider adapters record only synthetic data. It has not been presented as a live CRM deployment, and no claims are made about improved conversion, reduced response time, generated revenue, legal compliance or customer acceptance. Those outcomes require evidence from an authorized deployment.
