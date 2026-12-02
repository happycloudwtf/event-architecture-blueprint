---
name: event-architecture-blueprint
description: Design, review, implement, and evolve asynchronous event contracts and delivery in an existing codebase. Use for domain or integration events, pub/sub, queues, webhooks, message schemas, transactional outbox, consumer idempotency, ordering, retries, dead letters, replay, or breaking producer/consumer changes. Separate transport delivery from authoritative business state; prefer existing infrastructure and verify failure windows and mixed-version deployments.
---

# Event Architecture Blueprint

Publish facts with explicit ownership, contracts, and delivery limits. An event reports what occurred (`OrderApproved`); a command asks an owner to act (`ApproveOrder`). An acknowledgement, retry, offset, or dead-letter entry describes delivery, not whether an order was approved. The owning domain or workflow decides business transitions; a subscriber applies its own guards and invariants. A broker, outbox, or audit trail is not an authoritative event store unless event sourcing was explicitly designed as such.

## 1. Trace the boundary and choose the smallest mechanism

Before designing, trace a representative write from its transaction through serialization, routing, consumption, acknowledgements, downstream effects, and operator recovery. Name owners, known consumers, transaction boundaries, schema conventions, retention and authorization, and verify what the existing transport actually guarantees. Treat undocumented behavior as unknown. In a review, cite paths and evidence; in a design-only request, do not edit the project.

- Use a direct call for synchronous results and invariants that must hold within one transaction. An in-process notification suits local, best-effort reactions; document that crashes can lose it.
- If another component needs durable notification of a committed fact, reuse the existing database and job/relay or a proven equivalent before proposing a broker, CDC system, schema registry, or replacement platform. A webhook or existing queue can carry the same contract with different delivery constraints.
- Keep internal domain notifications private unless consumers need a stable integration contract. Publish domain intent and minimal data, not raw database rows or every transient status change. Establish tenant isolation and authentication at publisher, router, consumer, and replay boundaries; never trust a `source` string as authorization. Redact payloads in logs, examples, and dead letters; define retention for all copies.

## 2. Define the contract before changing publishers

For each message record: semantic name and trigger (what committed fact warrants emission), owning producer and consumer teams, channel/address and direction, payload schema and representative examples, authorization/data policy, delivery/ack guarantees, versioning, ordering scope, retry limits, and replay/retention policy. Document with the repo's existing format; use AsyncAPI where it fits, not as a requirement.

Keep these identifiers distinct:

| Identifier | Use |
|---|---|
| Event identity (e.g. CloudEvents `source` + `id`) | Stable across redelivery or recovery replay of the same event; dedup scope includes the logical consumer |
| Subject/entity ID and optional stream sequence | Entity routing and stale/gap detection under an explicit per-entity ordering policy |
| Correlation ID / causation ID | Group related activity / identify the triggering input; neither is an event identity nor authorization |
| Effect idempotency key | Prevent a specific business action from repeating, even across distinct events requesting the same effect |

For a CloudEvents envelope, `specversion`, `id`, `source`, and `type` are required; `subject`, `time`, `datacontenttype`, and `dataschema` are optional. `specversion` versions the envelope, not the domain payload. Define where additional correlation/causation metadata lives. Keep occurrence time separate from send/receive times, and don't order concurrent writes by wall clock. Reuse an existing envelope if it meets the contract; do not claim spec compliance for a lookalike.

## 3. Design for the failure windows

**Publish after commitment without a dual write.** If losing the event is unacceptable, write immutable event data (or an immutable versioned reference), its identity, and routing intent in the same local transaction as the business change. Rollback must leave no deliverable event. Relay using an existing durable mechanism; mark sent only at the transport's documented acceptance boundary. A crash between acceptance and marking sent causes redelivery under the same identity. Document recovery of stuck claims, retry bounds, backlog/retention, and failure alerts. An outbox provides durable intent, not exactly-once processing or an unconditional delivery guarantee.

**Acknowledge after durable handling.** For local effects, enforce a unique `(logical consumer, source, id)` receipt and commit it with the consumer's state change; only then acknowledge. Rollback must allow retry; a crash before ack after commit becomes a no-op redelivery. For an external effect, first commit durable effect intent, then use a stable provider idempotency key or reconcile by operation reference. A local receipt cannot prove a timed-out external effect did or did not happen. Don't send an irreversible action again unless it is safe; route indeterminate cases to reconciliation/manual review. Set dedup retention to cover the permitted redelivery/recovery window, or define safeguards for older input.

**Order only where needed.** Define the scope and allocate a sequence durably at the producer if order matters. Align relay and routing with that scope; competing consumers, retries, and DLQ bypass can still reorder processing. Choose a policy: apply a newer self-contained snapshot and ignore stale versions, buffer/retry gaps or rebuild for ordered deltas, or accept unordered delivery for commuting operations. A filtered stream may legitimately skip aggregate revisions: only treat gaps as loss when a contiguous sequence is promised. Decide whether a poison event blocks later work for that key. Do not promise global ordering or infer strict order from a routing key alone.

**Handle failures deliberately.** Retry transient failures with bounded backoff and jitter; quarantine malformed or unsupported messages, using the existing DLQ or durable recovery record when available. Skip only when the contract permits it. Record event identity, failure category, attempts, and a safe payload reference. Assign an operator owner and monitor outbox age/backlog, consumer lag, retries, duplicates, and quarantine age; set thresholds appropriate to business latency. Throttle and authorize replay, verify version support and side-effect safety, and audit who ran it. Recovery replay keeps the original event identity; projection rebuild uses a separate checkpoint/receipt scope and disables irreversible effects. Do not mint new identities just to bypass dedup.

## 4. Evolve contracts through mixed versions

Check both directions: new consumers reading retained/queued old messages and old consumers receiving new messages during rollout or rollback. Optional additions are safe only if existing readers allow them and missing/default/unknown values keep their old meaning. Check strict validators, enum additions, nullability, units, meaning, event frequency, and routing as well as schema shape. Never silently reinterpret or rewrite historical facts.

For a break, choose a new type/version and schema identifier or an explicit adapter with a tested cutover. Roll out compatible readers/adapters before switching writers; if dual publication is necessary, map both representations to the same logical effect or isolate subscriptions so neither duplicates business work. Keep old readers/routes while backlog, DLQ, rollback, and permitted replay still need them; name the removal gate and owner. Keep business workflow versioning separate from message versioning.

## 5. Verify with the project's tools

Use existing fixtures, a local test DB or transaction-aware harness, and a fake or existing transport. Assert business rows, outbox/receipt records, effects, and acknowledgements—not just that a handler returned success. Inject failures before producer commit, after commit before relay, after publish before sent mark, before consumer commit, and after consumer commit before ack. Exercise concurrent duplicates, ambiguous external success, stale/gapped delivery, mixed schema versions/rollback, poison isolation, and authorized replay without new effects. A mock cannot establish broker-specific routing/ack guarantees: verify them with the existing integration environment or mark them unverified. See [manual scenarios](references/manual-scenarios.md) for design checks.

## Sources and adaptations

- [CloudEvents v1.0.2: Required Attributes and `dataschema`](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md#required-attributes) — borrow envelope semantics and `source` + `id` identity; keep payload evolution separate from `specversion`.
- [AsyncAPI 3.0: Operation Object](https://www.asyncapi.com/docs/reference/specification/v3.0.0#operationObject) and [Message Object](https://www.asyncapi.com/docs/reference/specification/v3.0.0#messageObject) — adapt channel, application send/receive direction, payload, headers, and correlation location to the existing contract documentation.
- [Microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — adapt atomic business write + message intent and relay redelivery to the existing store and execution mechanism; verify ordering and consumer idempotency separately.
- [Blueprint collection](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md) and [Workflow Blueprint](https://github.com/happycloudwtf/workflow-blueprint) — use the latter for business guards, deadlines, compensation, and persisted lifecycle decisions, not delivery status.

## Deliverable

Return the boundary/ownership map, contract table with examples, durability and failure-window decisions, ordering and idempotency policies, compatibility/cutover plan, and verification evidence or gaps. In implementation mode, update only relevant code, tests, and contract/runbook docs. Call out any proposed new infrastructure or breaking change separately for approval.

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.

