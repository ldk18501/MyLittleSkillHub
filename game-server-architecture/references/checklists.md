# Game Server Architecture Checklist

## Discovery Questions

- What game genres will share this platform?
- Does any gameplay require authoritative realtime simulation?
- What are target DAU, peak CCU, and region assumptions?
- Which features must exist at launch: account, inventory, mail, ranking, guild, matchmaking, payment, admin tools?
- What client engines and platforms are expected?
- What operations must non-engineers perform safely?

## First Architecture Bias

- Prefer modular monolith for the first version.
- Keep module boundaries explicit in folders, namespaces, interfaces, and database ownership.
- Extract services only when deployment, scaling, fault isolation, or team ownership requires it.
- Put shared platform abstractions behind boring APIs; keep game-specific rules close to the game module.

## Design Review

- Each module has one data owner.
- Each external request has auth, validation, rate-limit, error code, and observability rules.
- Reward and payment-like flows are idempotent.
- Admin actions have audit logs and permission checks.
- Async jobs can retry without duplicate effects.
- Rollback and compatibility are considered before release.
