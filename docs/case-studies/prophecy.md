# Prophecy — Market data and quantitative research backend

**Go · PostgreSQL · Docker Compose**

A private research project focused on reliable market-data ingestion and causal numerical features. This public case study describes the architecture, not the private implementation or trading results.

## Architecture

```mermaid
flowchart LR
 A[Public market feeds] --> B[Supervised adapters]
 B --> C[Normalization and bounded aggregation]
 C --> D[(PostgreSQL)]
 D --> E[Incremental feature engine]
 E --> D
 D --> F[Inspection API]
```

## Engineering decisions

- Recover missing historical candles before declaring a stream healthy; use idempotent writes to support replay.
- Invalidate inconsistent order books and rebuild from a trusted snapshot.
- Aggregate high-frequency events in bounded memory rather than persist every raw delta.
- Use the same incremental feature path for historical replay and live observations to avoid look-ahead.
- Preserve decimal precision for financial quantities and represent unavailable features explicitly.

## Verification and scope

The private repository documents recorded-message tests, database integration tests, sequence-gap recovery, migration checks and candle idempotency. A configured 90-day backfill is a design parameter, not a measured throughput result.

No independently reproduced benchmark or fresh test run is claimed here. This is a research data foundation, not an automated trading system or evidence of investment returns.
