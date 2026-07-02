---
name: game-server-data-design
description: Design game server data models, persistence, cache strategy, config tables, player save data, inventory/currency transactions, idempotent reward grants, leaderboard storage, schema migrations, version compatibility, and data ownership. Use when defining database tables, Redis keys, save formats, migration plans, or consistency rules for a game backend.
---

# Game Server Data Design

Use this skill before creating tables, Redis keys, player save formats, or config pipelines for a game backend.

## Workflow

1. Identify the owner of each data type: account, player, inventory, economy, battle, ranking, guild, mail, activity, payment, or admin audit.
2. Classify consistency: strong transaction, idempotent eventual settlement, cache-only, derived view, append-only audit, or disposable telemetry.
3. Define the write path before the read path.
4. Use stable business ids for rewards, purchases, migrations, and externally retried operations.
5. Separate authored config from runtime player state.
6. Version player data and config data independently.
7. Plan migration, rollback, and compatibility before the first production launch.
8. Add validation, invariants, and repair tooling for data that affects currency, items, progression, or payments.

## Data Rules

- Store currencies and inventory mutations through a ledger or auditable transaction record when value matters.
- Make mail claims, reward grants, order fulfillment, and season rewards idempotent.
- Never trust client-reported final state for valuable data.
- Keep Redis as cache, lock, queue, session, or derived ranking storage unless persistence guarantees are explicitly designed.
- Avoid one giant player blob for everything; avoid over-normalizing fast-changing game state into tiny unrelated tables.
- Include schema version and data version where migrations are expected.
- Treat config ids as public API between design tools, server, and client.
- Keep admin audit records append-only.

## Common Storage Choices

- Relational database: accounts, players, durable inventory/economy, orders, mail state, audit logs.
- Redis: sessions, rate limits, short locks, queues, hot ranking pages, room directory, presence.
- Object storage: large logs, replays, snapshots, exported reports.
- Search/log system: operational logs, admin search, support diagnostics.

## Output Shape

When asked for data design, produce:

- Entities and ownership.
- Tables or collections.
- Important indexes and uniqueness constraints.
- Redis key patterns if needed.
- Transaction boundaries.
- Idempotency keys.
- Migration/version strategy.
- Validation and repair tools.
- Residual risks.

## References

Read `references/data-checklist.md` when designing a new storage area or reviewing schema changes.
