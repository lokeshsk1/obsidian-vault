
**Tier 1: Must know**

1. Reliability vs availability vs durability
2. Availability "nines" and downtime budgets
3. Single points of failure
4. Redundancy: active-active, active-passive
5. Failover and failback
6. Data replication: synchronous, asynchronous, leader-follower
7. Timeouts, retries, backoff and jitter
8. Idempotency
9. Health checks and heartbeats

**Tier 2: Very important**

1. Circuit breakers
2. Rate limiting and throttling
3. Cascading failures, retry storms, thundering herd
4. Monitoring and alerting
5. SLIs, SLOs, SLAs, error budgets
6. RPO, RTO and backups
7. Multi-AZ and multi-region
8. Graceful degradation and fallbacks
9. Dead-letter queues
10. Quorums, leader election, split-brain

**Tier 3: Good to know**

1. Backpressure and load shedding
2. Autoscaling
3. Bulkheads
4. Rolling, blue-green and canary releases
5. Feature flags, rollback, schema compatibility
6. Disaster recovery strategies
7. Failure domains and blast radius
8. Series vs parallel availability

**Tier 4: Advanced or less frequent**

1. Multi-leader and leaderless replication
2. Fencing tokens
3. MTBF, MTTF, MTTD, MTTR
4. Gray and Byzantine failures
5. N+1 and N+2 redundancy
6. Load, stress and soak testing
7. Chaos engineering and game days
8. Runbooks, on-call, postmortems

This ranking is geared to system design interviews. For an operations or SRE role, monitoring, incident management and postmortems would move much higher.