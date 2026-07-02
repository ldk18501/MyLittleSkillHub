# Game Server Data Design Checklist

## Entity Review

- Account: login identity, platform binding, ban state.
- Player: profile, display name, progression, settings.
- Economy: currencies, purchases, grants, spending history.
- Inventory: stackable items, unique items, equipment, expiration.
- Mail: template, payload, recipient, expiry, claim state.
- Ranking: score source, season, settlement, reward status.
- Activity: schedule, eligibility, progress, rewards.
- Admin audit: actor, target, reason, before/after, timestamp.

## Consistency Rules

- Use transactions for currency, inventory, payment fulfillment, and irreversible progression.
- Use idempotency keys for retried external or async operations.
- Use append-only logs for valuable mutations and admin changes.
- Use Redis with explicit TTLs where data can expire.
- Define cache invalidation at the same time as cache keys.

## Migration Rules

- Every production schema change has forward migration, compatibility notes, and rollback notes.
- Rolling deploys must tolerate old and new app versions briefly sharing the database.
- Player save migrations should be observable and retryable.
- Config changes should carry version, effective time, and compatibility range.
