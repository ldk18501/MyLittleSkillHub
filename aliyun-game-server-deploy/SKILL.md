---
name: aliyun-game-server-deploy
description: Plan and implement Alibaba Cloud deployment and operations for game servers, including ECS, Docker, VPC, SLB/NLB, domain/HTTPS, security groups, RDS, Redis, logging, backups, observability, release strategy, rollback, environment separation, and cost-aware staging/production layouts. Use when deploying or preparing to deploy a game backend to Aliyun or when designing cloud operations for a game server.
---

# Aliyun Game Server Deploy

Use this skill when a game backend needs an Alibaba Cloud deployment plan, production readiness review, or operations checklist.

## Workflow

1. Identify runtime shape: HTTP API, WebSocket/TCP gateway, background workers, admin panel, scheduled jobs, and realtime room processes.
2. Separate environments: local, dev, staging, production. Never share production databases or Redis with test environments.
3. Choose the smallest deployable topology first, then define the scale-out path.
4. Place services inside a VPC with least-privilege security groups.
5. Put public traffic behind SLB/NLB when more than one instance or zero-downtime release is needed.
6. Use managed RDS and Redis unless there is a strong reason to self-host.
7. Define secret handling, backup, restore, logs, metrics, alerts, and release rollback before launch.
8. Document manual operations that still exist, then automate the ones repeated more than twice.

## Baseline Topologies

Small prototype:

- 1 ECS instance running Docker Compose.
- Managed RDS or local database only for disposable tests.
- Managed Redis if cache/session state matters.
- Domain and HTTPS configured before external testing.
- Daily database backup once real player data exists.

First production:

- 2+ ECS app instances behind SLB/NLB.
- RDS with automated backups and restricted network access.
- Redis for sessions, locks, ranking caches, rate limits, and queues when applicable.
- Separate worker process for async jobs.
- Centralized logs and alerting.
- Blue/green, rolling, or canary release plan.

Realtime game:

- Gateway process for connection/session management.
- Room/match process separated from account/profile API.
- Explicit reconnect and room recovery policy.
- Load balancer choice verified for the target protocol.
- Sticky routing or room directory when connections must reach a specific process.

## Production Checks

- Security groups expose only required ports.
- Database is not publicly reachable.
- Secrets are not stored in source control or image layers.
- Backups have restore drills, not just scheduled snapshots.
- Migrations are backward-compatible across rolling releases.
- Health checks cover dependencies enough for routing decisions.
- Logs include request id, player id where safe, server id, version, and error code.
- Admin actions are audited with actor, target, before/after, reason, and timestamp.

## References

Read `references/aliyun-checklist.md` before producing a deployment plan, production readiness checklist, or launch runbook.
