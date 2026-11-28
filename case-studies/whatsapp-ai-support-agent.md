# Secure WhatsApp AI Support and Booking Agent

## Project type

Independent public portfolio project built with a fictional clinic and synthetic identifiers. It does not represent client work, an approved WhatsApp Business deployment, or measured customer results.

## The problem

A business messaging agent needs more than generated replies. It must verify provider requests, prevent duplicate processing, respect opt-out, stop automation during human escalation, distinguish an appointment request from a confirmed booking, and preserve enough audit evidence for operations.

## What I built

- A provider-neutral conversation domain with transparent intent routing
- Meta-style webhook verification and HMAC-SHA256 request-signature validation
- A two-step appointment-request flow that requires staff confirmation
- Persistent opt-out behavior
- Human handoff that pauses normal automation
- Idempotent inbound-message processing
- SQLite conversation state and audit events
- Authenticated simulator and conversation-inspection endpoints
- Request-size and rate limits, request IDs, and security headers
- Bounded outbound retries with dead-letter behavior
- Non-root, read-only Docker deployment configuration
- CI, a security policy, threat model, operations guide, validation report, and provider integration boundary

## Verified engineering evidence

GitHub Actions independently completed the full quality gate successfully:

- 52 automated tests
- 98.12% statement coverage
- Ruff linting
- Python byte-compilation
- Production dependency vulnerability audit
- Docker image construction

## Safety and evidence boundaries

The repository includes no production credentials, real phone numbers, client conversations, external messaging calls, confirmed calendar bookings, medical advice, payment actions, or autonomous tool execution. The included outbound adapter records messages instead of contacting a provider.

The project demonstrates engineering behavior. It does not establish Meta approval, real message delivery, production availability, privacy compliance, booking conversion, or commercial results.

## Repository

[View the source code and documentation](https://github.com/harmlessone/whatsapp-ai-support-agent)
