# Chapter 054: Idempotency, Retries, and Trigger Loops

## Learning goal

Distributed systems retry work when responses are lost or services temporarily fail. This chapter shows how idempotency prevents duplicate effects, how to detect trigger loops, and how to build retry-safe Firestore workflows.

## Why retries happen

A function may complete its database write and then lose the acknowledgement before the event platform records success. The platform may deliver the event again. A client may also retry after a timeout even though the first request succeeded.

Therefore, “my code ran once locally” is not a production guarantee. Design operations so running them again produces the same safe result.

## What idempotent means

An operation is idempotent when repeating it does not produce additional unintended effects. Setting a document to a known value at a stable path is often idempotent:

    set processedEvents/{eventId} = { status: "done" }

Adding a new document with a fresh random ID every retry is not idempotent because it creates duplicates. Sending an email or charging a card on each retry is also not idempotent unless the external service supports a stable idempotency key.

## Use a stable event or operation ID

If the source event has a stable unique ID, use it as the processing record ID:

    processedEvents/{eventId}
      processedAt: timestamp
      result: "created"

Then a retry targets the same record. For an order request, a client-generated idempotency key can be stored with the authenticated user's identity and checked before creating another order. Do not let unrelated users collide in the same key namespace.

## Atomic claim pattern

For a workflow that must ensure only one handler processes an event, use a transaction to create a marker only if it does not exist, then perform idempotent work. Keep external side effects out of a transaction callback because it may retry.

Conceptual sequence:

    transaction: if marker absent, create marker as "pending"
    perform idempotent work keyed by event ID
    update marker to "complete"

For robust workflows, store attempt state, error details, and retry timing. A simple marker alone is not enough if the process can crash after claiming but before completing; design recovery for stale pending work.

## The outbox pattern for external side effects

When a Firestore change must cause an email, webhook, or payment, write an outbox document atomically with the business state. A separate worker processes outbox records using an idempotency key and marks them complete. This separates database commit from network side effects and supports retry/repair.

The outbox worker can still run more than once, so the external action must be deduplicated or safe to repeat.

## Avoid self-trigger loops

A function listening to `tasks/{taskId}` should not blindly update that same task on every invocation. Safer approaches:

- write derived data to another collection
- trigger only when a specific field changes
- compare before and after state
- use a marker field and exit if already processed
- make repeated writes no-ops

Remember a no-op write may not generate another update event, but relying on a complicated loop to terminate is harder to reason about than separating source and derived paths.

## Ordering and stale events

Two events for the same document may arrive out of order. A handler should avoid overwriting newer derived state with an older event. Compare an event timestamp/version or reread current source state and calculate the latest result. If using event snapshots, understand they represent the state associated with that event, not necessarily the current document state.

## Retry policy and dead-letter handling

Retries help recover transient failures but can repeat expensive side effects. Configure retry behavior for the business process, distinguish transient from permanent errors, cap or observe retry attempts where supported, and provide a way to inspect or reprocess failed work. Do not silently discard failures that affect payments, data export, or user notifications.

## Exercises with answers

### Exercise 1

Why can a trigger run twice even if one database document changed once?

**Answer:** Event delivery is at least once and acknowledgements can be lost, so the platform may retry delivery.

### Exercise 2

Is `addDoc(collection(db, "emails"), data)` on every retry idempotent?

**Answer:** No. It can create a new document each time. Use a stable event ID or deduplication record.

### Exercise 3

What should a stable idempotency key identify?

**Answer:** The specific logical operation/event, scoped so unrelated users or requests cannot collide.

### Exercise 4

Why should a transaction callback avoid calling a payment API?

**Answer:** The callback can retry, potentially charging more than once. Use an idempotent server workflow/outbox outside the transaction callback.

### Exercise 5

What problem does an outbox record help solve?

**Answer:** It durably records the need for an external side effect alongside business state so a worker can process/retry it safely.

### Exercise 6

How can an old event overwrite newer derived data?

**Answer:** If events arrive out of order and the handler blindly writes its snapshot result, an older state may replace a newer result. Use versions/timestamps or reread current data.

## Solved challenge: retry-safe order confirmation

**Challenge:** An order-created trigger sends a confirmation email. Design it so repeated events do not create duplicate email sends.

**Solution:** On order creation, create or derive a stable notification job ID such as `order-confirmation-{orderId}`. A worker reads the job, verifies the order state and recipient, then calls the email provider with that stable idempotency key if supported. After successful delivery, mark the job complete. If the provider lacks idempotency, use a durable sent marker and accept/document the small crash window or choose a provider/workflow with stronger dedupe guarantees. The trigger should upsert the same outbox record on retries, not add a fresh random job each time. Monitor failed jobs and provide safe retry tooling.

## Chapter checklist

- [ ] I assume triggers and clients may retry operations.
- [ ] I use stable operation IDs to prevent duplicate records.
- [ ] I keep external effects out of retried transaction callbacks.
- [ ] I use an outbox or equivalent for durable side effects.
- [ ] I protect against loops, stale events, and permanently failed work.

## References

- [Cloud Functions retries](https://firebase.google.com/docs/functions/retries)
