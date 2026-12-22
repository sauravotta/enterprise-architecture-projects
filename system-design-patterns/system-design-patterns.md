# System Design Patterns
Use the table as a decision index:

- **Choose for** - the problem where the pattern usually earns its cost.
- **Trade-off** - the main burden or failure mode to make explicit.
- **Watch for** - the first question to ask during an architecture review.

## 1. Data Storage

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 1 | Primary-Replica | Read-heavy workloads and database failover | Replication lag and failover complexity | Is the replica promotion procedure automatic and tested? |
| 2 | Sharding | Scaling write throughput or data volume beyond one database | Cross-shard queries and difficult resharding | Does the shard key spread load and match access patterns? |
| 3 | Consistent Hashing | Changing cache or database membership with minimal key movement | Ring complexity and uneven distribution without virtual nodes | Is rebalancing and node failure behavior documented? |
| 4 | Write-Ahead Log | Durable recovery and ordered change capture | Double-write overhead and log growth | Are logs retained, compacted, and recoverable? |
| 5 | Event Sourcing | Audit trails, temporal reconstruction, and derived views | Replay cost, schema evolution, and storage growth | Can current state be read quickly through snapshots or projections? |
| 6 | CQRS | Workloads with materially different read and write models | Synchronization and eventual consistency | Is one model truly needed, or is it accidental complexity? |

## 2. Caching

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 7 | Cache-Aside | Frequently read, tolerably stale data | Cache stampedes and stale entries | Is expiry, jitter, and stampede protection configured? |
| 8 | Read-Through | Centralizing cache population and read behavior | Miss latency and cache coupling | Who owns invalidation and cache availability? |
| 9 | Write-Through | Immediate cache/data consistency on writes | Added write latency and cache dependency | What happens when the cache is unavailable? |
| 10 | Write-Behind | Absorbing write bursts and reducing database pressure | Loss, delay, or ordering risk if persistence fails | Can writes be replayed without duplicates or reordering? |
| 11 | Cache Stampede Protection | Protecting a hot key during expiry or failure | Locking and request delays | Is only the refresh serialized, while fast fallback remains available? |
| 12 | CDN / Edge Caching | Globally distributed static or cacheable content | Invalidation delay and regional consistency | Which data is safe to serve at the edge? |

## 3. Scaling and Traffic

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 13 | Load Balancing | Distributing traffic and removing unhealthy instances | Added hop and health-check complexity | Are routing and health semantics independent of a single component? |
| 14 | Stateless Services | Horizontal scaling and fast instance replacement | Context must be in the request or shared store | Is sticky state leaking into sessions or local memory? |
| 15 | Horizontal Autoscaling | Variable demand with no permanent peak capacity | Delayed reaction and scale-from-zero startup cost | What leading signal is scaled on, and what warm capacity exists? |
| 16 | Partitioning | Independent capacity, ownership, and operational blast-radius | Routing, resharding, and cross-partition work | Does the partition key align with the dominant workload? |
| 17 | Replication | Read scale, locality, and fault tolerance | Lag and conflict handling | Which reads require the primary or a consistency guarantee? |
| 18 | Bulkhead | Preventing one dependency or tenant from exhausting shared resources | Underused reserved capacity | Are pools sized for the worst concurrent failure or tenant? |
| 19 | Rate Limiting | Protecting scarce capacity and enforcing quotas | Rejected requests and distributed counter complexity | Is limiting per identity, tenant, route, and upstream workload? |

## 4. Messaging and Asynchronous Processing

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 20 | Publish-Subscribe | Broadcasting facts to independent consumers | Delivery and ordering guarantees vary | Is the event fact, command, or notification, and who owns it? |
| 21 | Queue-Based Load Leveling | Smoothing bursts and decoupling producers from consumers | Latency and queue storage growth | What is the maximum backlog and its recovery rate? |
| 22 | Competing Consumers | Parallel processing of independent jobs | Ordering and duplicate delivery | Are jobs idempotent and can a poison job be quarantined? |
| 23 | Claim Check | Keeping messages small by storing large payloads separately | Extra storage and access failure dependency | Is payload lifetime and access authorization controlled? |
| 24 | Outbox | Atomically recording a database change and a published event | Polling or log-reader infrastructure | Can consumers safely apply repeated deliveries? |
| 25 | Transactional Inbox | Recording external deliveries before processing | Storage and deduplication complexity | Is a single inbox key sufficient across retries and producers? |
| 26 | Dead-Letter Queue | Isolating repeatedly failing work | Manual or automated triage cost | Is every dead-lettered item observable and retryable? |

## 5. Reliability and Resilience

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 27 | Idempotency Key | Preventing duplicate writes during retries | Key storage and lifetime management | Is the operation and its response replayed atomically? |
| 28 | Timeout | Bounding waiting time and thread occupation | Legitimate work may be cut off | Are deadlines propagated across the whole request chain? |
| 29 | Retry with Backoff and Jitter | Recovering from transient failures | Retry storms and duplicated side effects | Is retry limited to safe failures and protected by a deadline? |
| 30 | Circuit Breaker | Preventing repeated calls to a failing dependency | False trips and reduced partial availability | How is health measured and how is state reset? |
| 31 | Fallback | Returning degraded but useful functionality | Data staleness or incomplete behavior | Is the fallback explicit, observable, and safe for the user? |
| 32 | Load Shedding | Preserving core service under overload | Lower traffic completion and explicit rejection | Which requests or tenants are protected or dropped? |
| 33 | Graceful Degradation | Keeping optional features available without core failure | Hidden divergence in user experience | Does degraded mode meet the critical business workflow? |
| 34 | Chaos and Failure Injection | Validating recovery assumptions | Potential production impact and test cost | Are blast radius, rollback, and halt conditions controlled? |

## 6. Consistency and Coordination

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 35 | Saga | Multi-service workflows without distributed transactions | Compensation and partial visibility | Can every step be compensated exactly as the business requires? |
| 36 | Two-Phase Commit | Atomic commit when participants support it | Blocking, latency, and coordinator failures | Would choreography or a saga better match the consistency need? |
| 37 | Distributed Lock | Short-lived mutual exclusion | Split-brain and lease expiry risk | Is fencing used to reject a stale lock holder? |
| 38 | Leader Election | One owner for scheduling or coordination | Liveness gaps and dual-leader risk | How quickly does a new leader take over and prove it is current? |
| 39 | Optimistic Concurrency | Low-contention updates with version checks | Conflicts and client retry burden | Are users given a recoverable conflict response? |
| 40 | Snapshot and Checkpoint | Recovering state without replaying every event | Snapshot consistency and storage cost | Can recovery resume from the exact checkpoint boundary? |
| 41 | Quorum | Trading latency and partition tolerance for configurable consistency | More replicas and coordination | Is the quorum consistent with read and write availability targets? |

## 7. Data and API Shape

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 42 | API Gateway | Cross-cutting routing, authentication, and policy | Central bottleneck and broad ownership | Can each route fail or evolve without gateway-wide releases? |
| 43 | Backend for Frontend | Tailored APIs for distinct clients | Duplicate logic and more services | Does it reduce real coupling or just hide API inefficiency? |
| 44 | Cursor Pagination | Stable paging through changing or large result sets | No arbitrary offset navigation | Is the cursor opaque and tied to sort stability? |
| 45 | Long-Polling or Streaming | Incremental or real-time updates | Connection scale and infrastructure constraints | Is reconnection, resume, and backpressure defined? |
| 46 | API Versioning | Controlled evolution of public contracts | Parallel implementations and maintenance | Can a version expire with a measurable migration plan? |
| 47 | Schema Registry and Contract Testing | Evolving shared event or API schemas | Governance and compatibility overhead | Is backward compatibility tested before deployment? |

## 8. Security

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 48 | Zero Trust / Identity Perimeter | Environments where network location is not a trust boundary | Strong identity infrastructure and policy complexity | Is authorization enforced per resource and action? |
| 49 | Secret and Key Management | Protecting credentials and encryption keys | Rotation, access, and audit dependencies | Can secrets rotate without downtime or manual copies? |

## 9. Observability

| # | Pattern | Choose for | Trade-off | Watch for |
|---:|---|---|---|---|
| 50 | Distributed Tracing | Finding latency and failure paths across services | Sampling, cardinality, and correlation overhead | Is trace context propagated through every synchronous and asynchronous boundary? |

## 10. Deployment and Operations

A useful pattern set needs deployment safety, but the 50-slot reference above ends on observability. Practical follow-on patterns include:

- Blue-Green and Canary Deployment
- Rolling Upgrade
- Feature Flag
- Immutable Infrastructure
- Cell-Based Isolation
- Multi-Region Active-Active
- Active-Passive Failover
- Multi-Availability-Zone Deployment
- Backpressure
- Sidecar / Service Mesh


| Family | Important patterns and concepts |
|---|---|
| Architecture styles | Monolith, modular monolith, microservices, layered/N-tier, hexagonal/ports-and-adapters, event-driven, CQRS, saga, serverless, Lambda/Kappa, pipe-and-filter |
| Data storage | Primary-replica, sharding, partitioning, replication, consistent hashing, WAL, event sourcing, indexing, schema design, OLTP/OLAP |
| Analytics storage | Data lake, data warehouse, lakehouse, schema-on-read, schema-on-write, ETL/ELT, medallion architecture, open table formats |
| Caching | Cache-aside, read-through, write-through, write-behind, invalidation, cache warming, stampede protection, CDN, Redis patterns |
| Messaging | Queue, event bus, broker, pub/sub, competing consumers, fan-out, event sourcing, outbox, inbox, dead-letter queue |
| Scalability | Load balancing, autoscaling, statelessness, partitioning, replication, sharding, hot-key isolation, bulkheads, backpressure |
| Reliability | Redundancy, failover, health checks, leader election, retry, timeout, circuit breaker, load shedding, graceful degradation |
| Consistency | Quorum, distributed lock, fencing, optimistic concurrency, two-phase commit, saga, snapshot/checkpoint |
| API | Resources, HTTP methods, idempotency, status codes, pagination, versioning, gateways, BFF, GraphQL, gRPC, WebSockets, SSE |
| Security | Authentication, authorization, OAuth 2.0, JWT/PASETO, SSO, TLS, CORS, secrets, key management, object-level authorization |
| Observability | Metrics, logs, traces, health checks, alerting, saturation, thread states, latency histograms, distributed tracing |
| Operations | CI/CD, rolling deployment, canary, blue-green, feature flags, immutable infrastructure, Kubernetes, rollback, incident response |
| AI architecture | RAG, GraphRAG, agentic RAG, MCP, embeddings, retrieval, tool use, AI agents, model routing, grounding |
| Reasoning | Requirements, estimation, bottleneck identification, trade-off matrices, decision trees, diagrams, failure scenarios |

## Repeated design signals

Patterns worth applying only when their design signal is present:

- Add caching for **high reuse and tolerable staleness**, not merely because reads are slow.
- Add a queue for **temporal, load, or failure decoupling**, not for every service-to-service call.
- Add replicas for **read scale or availability**, not for write throughput.
- Add sharding only after **query, write, storage, or growth evidence** shows that a single primary is insufficient.
- Add microservices when **deployment coupling or team ownership** creates measurable cost, not from organizational aspiration alone.
- Add event-driven architecture when **independent reactions and future subscribers** justify eventual consistency.
- Add active-active architecture only when **data conflicts, regional routing, and failback** have explicit solutions.
- Add distributed coordination only after **partition, leader, fencing, and split-brain behavior** are specified.
- Add resilience patterns together: retries need backoff and jitter, calls need deadlines, and side effects need idempotency.

## Removal or deferral checklist

Before adding one of the 50 patterns, identify how it will be removed or simplified:

1. What measurable requirement requires it?
2. What existing component or index could satisfy it cheaper?
3. What failure can the pattern introduce?
4. Which capacity or consistency assumption must remain true?
5. How will it be operated and observed?
6. What event, metric, or cost threshold triggers removal or redesign?

## Top 10 to Study First

1. Primary-Replica
2. Sharding
3. Consistent Hashing
4. Cache-Aside
5. Idempotency Key
6. Queue-Based Load Leveling
7. Publish-Subscribe
8. Circuit Breaker
9. Saga
10. Leader Election
