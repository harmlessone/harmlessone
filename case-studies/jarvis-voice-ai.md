# Jarvis Voice AI Assistant

## Overview

Jarvis is a private Voice AI development project that I am building to demonstrate responsible conversational-AI engineering, not just a front-end mockup.

The project began as a FastAPI and Claude text assistant backed by PostgreSQL. I then developed it through focused issues, branches and pull requests to add safer session handling, automated tests and a consent-gated browser voice layer.

## Problem

A basic chatbot can appear functional while still sharing conversation history between users, injecting untrusted text into the page, failing when credentials are missing or activating voice features without clear consent.

The goal was to establish a safer foundation before adding telephony or processing real customer conversations.

## Implemented architecture

```mermaid
flowchart TD
    U[Browser user] --> C[Consent-gated voice or text UI]
    C --> A[FastAPI API]
    A --> L[Claude language model]
    A --> D[(PostgreSQL session history)]
    L --> A
    A --> C
```

## Implemented features

- FastAPI application with structured request and response models
- Anthropic Claude integration created only when needed
- PostgreSQL conversation history isolated by browser session
- Configuration-aware health endpoint
- Structured errors for unavailable dependencies
- Safe message rendering using DOM text content rather than HTML insertion
- Browser speech recognition with a text-chat fallback
- Recognized transcripts shown for review before sending
- Optional browser speech synthesis for assistant replies
- Explicit in-page microphone consent
- Voice privacy and audio-data governance documentation
- Nine automated tests covering health, validation, consent and safe rendering

## Data and privacy decisions

The application does not upload raw microphone audio to its FastAPI backend or store microphone recordings in PostgreSQL. Browser speech services may still process audio according to the browser vendor's implementation, so that limitation is stated clearly.

No client recordings, scraped voices or production audio were used. Any future audio fixture must have documented provenance, permission, permitted use and retention rules.

## Development evidence

The private project uses:

- written milestones and acceptance criteria;
- focused feature branches;
- reviewed pull requests;
- descriptive commits;
- repeatable local tests;
- documentation that distinguishes implemented features from roadmap items.

## Current limitations

This is a development prototype, not a production deployment. It does not yet include:

- user authentication or authorization;
- rate limiting and a full audit trail;
- server-side speech-to-text or text-to-speech providers;
- telephony;
- an authorized evaluation-audio dataset;
- production monitoring and deployment hardening.

## Next development steps

1. Separate model, storage and transport providers behind testable interfaces.
2. Add mocked integration coverage.
3. Add provider-backed speech input and output.
4. Create a small synthetic or contributor-recorded evaluation dataset with a complete rights manifest.
5. Add Docker deployment, CI checks and operational monitoring.

## Role

Designed and implemented by **David Adewuyi**, AI Automation and Integration Specialist and founder of **Optimus Solution**.
