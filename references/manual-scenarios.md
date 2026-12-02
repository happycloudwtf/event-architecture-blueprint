# Manual event architecture scenarios

Give an agent each prompt and compare its design with the checks. For implementation verification, inject faults with existing fixtures, a transaction-aware store, and a fake or existing transport. At each step inspect domain state, outbox records, published identities, receipts, effects, and acknowledgements. Treat any guarantee not modeled by the harness as unverified.

## Committed fact, duplicate delivery

**Prompt:** “A shipment's update and notification sometimes diverge. We have a database and scheduled job; no broker upgrade. Propose a fix.”

**Check:** Roll back the producer and see no deliverable fact. Crash after commit before relay and see a recoverable event. Crash after acceptance before marking sent; both copies must have the same identity. Deliver duplicates concurrently; a consumer rollback must not suppress a retry, but a crash after durable consumer commit before ack must not repeat the committed effect. No delivery state becomes the shipment's business status.

## Gaps, poison, and replay

**Prompt:** “Our warehouse projection sometimes sees revision 12 before 11. One malformed message is stuck and ops want to replay last week's messages. Some subscribers consume only selected types.”

**Check:** Distinguish snapshots and deltas. A newer full snapshot may supersede old ones; an ordered delta waits, rebuilds, or reconciles on a true gap. A filtered stream does not assume aggregate revisions are contiguous. State whether quarantine blocks later events for the key. Test a targeted replay with original IDs and retention limits; test a separate rebuild that cannot send real notifications or write to external systems.

## Breaking change under mixed versions

**Prompt:** “Change an invoice notification amount from cents to dollars during a rolling release. Consumers include one strict validator and an external billing integration.”

**Check:** Reject a silent unit change. Test queued old payloads in new readers and new payloads against old readers (or prove routing isolates them). If publishing two forms, show how one billing action remains single despite distinct event IDs. Inject a timeout after the billing provider applies the action; reconcile or use the same provider key instead of blindly resending. Test rollback with backlog, quarantine, and authorized replay; name when the old route can be retired.
