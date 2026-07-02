# Aliyun Game Server Deployment Checklist

## Cloud Building Blocks

- ECS for app, worker, gateway, and room processes.
- VPC and security groups for network isolation.
- SLB or NLB for public traffic and multi-instance routing.
- RDS for durable relational data.
- ApsaraDB for Redis for cache, session, locks, ranking caches, and lightweight queues.
- OSS for logs, exports, replays, backups, and large artifacts.
- SLS or equivalent logging for centralized logs.
- CloudMonitor or equivalent for alerts.

## Launch Readiness

- Production and staging are separate.
- Domain, HTTPS, and certificate renewal are handled.
- Database backup and restore drill are documented.
- Secrets are injected outside source control.
- Deployment has version tagging and rollback.
- Health checks are wired to the load balancer.
- Logs include correlation ids and enough player context for support.
- Security group rules have named reasons.
- Runbook covers deploy, rollback, database restore, Redis failure, hotfix, and incident contact path.

## Cost Control

- Start with simple ECS plus managed database/cache.
- Add autoscaling after metrics show stable load patterns.
- Keep staging smaller than production but behaviorally equivalent.
- Budget for logs and backups; they grow quietly.
