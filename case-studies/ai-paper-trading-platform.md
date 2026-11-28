# AI Paper-Trading and Backtesting Platform

## Project type

Independent, public portfolio project built with synthetic data. It does not represent client work, live brokerage activity or financial performance.

## The problem

A credible trading-system demonstration needs more than a strategy function. It must prevent lookahead bias, model transaction costs, reject unsafe orders, preserve an auditable order history and make the boundary between simulation and live money unmistakable.

## What I built

- A deterministic, long-only paper broker with cash, positions, realized and unrealized P&L
- A moving-average crossover reference strategy with explicit warm-up behavior
- A no-lookahead backtesting engine that generates a signal on one candle and executes at the next candle's open
- Configurable fees and slippage
- Risk controls for maximum position size, daily loss, daily trade count and trade cooldown
- Idempotent order handling to prevent duplicate execution
- A SQLite audit trail with state restoration
- A FastAPI service with API-key authentication, rate limiting, request-size limits, request IDs and security headers
- A CSV backtest command-line interface
- Non-root Docker packaging, health checks, CI, a threat model, an operations guide and a security policy

## Verified engineering evidence

GitHub Actions independently completed the following checks successfully:

- 47 automated tests
- 92.39% statement coverage
- Ruff linting
- Python byte-compilation
- Dependency vulnerability auditing
- A CLI smoke test using clearly labelled synthetic data
- Docker image construction

## Safety and evidence boundaries

The repository includes no live-broker adapter, brokerage credentials, real client data or real-money execution path. The included price series is synthetic and exists only for deterministic testing. No result in this project should be interpreted as a profitability claim, investment advice or evidence of live trading performance.

## Repository

[View the source code and documentation](https://github.com/harmlessone/ai-trading-bot)
