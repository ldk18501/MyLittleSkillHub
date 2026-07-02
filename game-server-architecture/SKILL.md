---
name: game-server-architecture
description: Design modular, scalable game server architecture for single-player online services, multiplayer games, lobby/matchmaking, gateways, account services, persistence, rankings, mail, activities, realtime rooms, combat servers, GM/admin tools, and multi-game shared backend platforms. Use when planning or reviewing a game backend before implementation, choosing module boundaries, defining service responsibilities, or preventing long-term server architecture drift.
---

# Game Server Architecture

Use this skill before writing substantial backend code for a game server or shared multi-game platform.

## Workflow

1. Clarify the game shape: online-only or offline-with-sync, realtime or async, PvE/PvP, expected CCU/DAU, session length, region model, and anti-cheat sensitivity.
2. Split shared platform services from game-specific services.
3. Define the first deployable version as a modular monolith unless the scale, team, or operational constraints justify distributed services immediately.
4. Draw service boundaries around data ownership and failure isolation, not around class names.
5. Specify protocol surfaces: client API, internal service API, admin API, webhook/callback API, and operational endpoints.
6. Decide which systems must be authoritative on the server.
7. Write an architecture decision record for major choices: runtime, database, cache, message bus, transport, deployment unit, observability, and auth.
8. Add acceptance checks before implementation: module owner, data owner, happy path, failure path, idempotency, metrics, logs, tests, and rollback plan.

## Default Service Map

- Identity: account binding, login sessions, tokens, device/platform identities.
- Player profile: player root record, basic resources, progression, rename/avatar, account-player mapping.
- Game state: inventory, heroes/cards/items, quests, stamina, currencies, unlocks.
- Config: versioned game configuration, client/server compatibility, feature flags.
- Social: friends, guilds, chat moderation hooks, invitations.
- Ranking: leaderboards, season reset, reward settlement, anti-cheat review queue.
- Mail/rewards: idempotent grant pipeline, expiry, claim state, compensation.
- Activity/liveops: scheduled events, experiments, segmentation, shop rotations.
- Matchmaking/lobby: room lifecycle, queue rules, player readiness, reconnect.
- Realtime gameplay: gateway/session, room server, authoritative simulation where required.
- Admin/GM: audit logs, role-based access, limited blast radius, dry-run for dangerous operations.
- Ops: health checks, metrics, tracing, logs, backup/restore, migration, release toggles.

## Boundary Rules

- Keep account, player, inventory, payment, and admin audit data behind explicit application services.
- Make reward grants idempotent with a stable business key.
- Treat client requests as untrusted, including timestamps, inventory deltas, and battle results.
- Prefer async jobs for settlement, mail fanout, ranking rewards, and compensation.
- Avoid putting game-specific rules in shared platform modules unless two real games need the same behavior.
- Do not introduce microservices only to organize code; start with modules and extract later when an operational reason appears.

## Output Shape

When asked to design or review architecture, produce:

- Context assumptions.
- Recommended first architecture.
- Module/service map.
- Data ownership map.
- Main request flows.
- Risks and mitigations.
- First implementation milestones.
- Open questions that would materially change the design.

## References

Read `references/checklists.md` when planning a new server, reviewing an existing design, or preparing implementation milestones.
