# Chapter 053: Cloud Functions and Firestore Triggers

## Learning goal

Cloud Functions can run backend code when Firestore documents are created, updated, deleted, or written. This chapter introduces event triggers, before/after snapshots, and safe trigger design.

## What is a Firestore trigger?

A Firestore trigger runs in response to a document change. Common second-generation Node.js handlers include `onDocumentCreated`, `onDocumentUpdated`, `onDocumentDeleted`, and `onDocumentWritten` from the Firestore functions module.

Example: when an order is created, a backend can validate it and prepare a receipt notification. The trigger is asynchronous; the client write does not wait for the function to finish.

## Create trigger example

Illustrative second-generation Node.js function:

    import { onDocumentCreated } from "firebase-functions/v2/firestore";
    import { getFirestore } from "firebase-admin/firestore";

    export const onOrderCreated = onDocumentCreated(
      "orders/{orderId}",
      async (event) => {
        const snapshot = event.data;
        if (!snapshot) return;

        const order = snapshot.data();
        const db = getFirestore();

        await db.collection("orderEvents").doc(event.params.orderId).set({
          orderId: event.params.orderId,
          state: order.status,
          processedAt: new Date()
        }, { merge: true });
      }
    );

Initialize the Admin SDK according to your function entrypoint and runtime. Function code uses trusted server credentials and bypasses Firestore Security Rules, so write only validated data and keep the runtime service account appropriately scoped.

## Create, update, delete, and write events

- `onDocumentCreated`: a document is created for the first time.
- `onDocumentUpdated`: an existing document changes.
- `onDocumentDeleted`: a document is removed; the event carries prior data.
- `onDocumentWritten`: handles create, update, or delete and exposes before/after state.

Events are document-based. A no-op write with unchanged data does not produce an update/write event. A trigger path can use wildcards such as `users/{userId}/notes/{noteId}`; event params contain the captured path values.

## Before and after snapshots

For write/update events, the event includes state before and after the change. Compare only the fields relevant to the function. For example, send a notification only when `status` changes from `pending` to `approved`, not whenever any field is edited.

## Events may be repeated or out of order

Event delivery is at least once, so one event can cause multiple function invocations. Ordering is not guaranteed for rapid updates. Do not depend on exactly-once execution or arrival order. Make side effects idempotent and use timestamps/version checks if event ordering matters.

## Avoid trigger loops

If a function writes to the same path that triggers it, it may invoke itself repeatedly. Avoid the loop by writing to a different collection, checking whether the relevant field actually changed, or writing a processed marker that does not satisfy the trigger condition.

For example, a trigger on `orders/{orderId}` that writes `orders/{orderId}.processed = true` fires again. If the second invocation sees the marker and exits, it terminates, but an explicit trigger condition and idempotent event record are clearer.

## Retries and external side effects

Depending on the trigger and retry configuration, failed invocations may be retried. Emails, webhooks, and payment calls must use idempotency keys or an outbox/deduplication record. Do not assume a function runs exactly once because the document changed once.

## Choose function location and resource settings

Function/database location mismatch can add latency and network cost. Where supported, place functions near the Firestore database and set reasonable memory, timeout, concurrency, and retry options for the workload. Validate current deployment settings for the chosen generation/runtime.

## Test triggers locally

Use the Emulator Suite to write the triggering document and verify the expected function side effects. Test duplicate invocations, malformed documents, missing fields, and trigger loops. Keep emulator project IDs consistent across services.

## Exercises with answers

### Exercise 1

What does `onDocumentCreated` react to?

**Answer:** The first creation of a document at a matching path.

### Exercise 2

Can a trigger event be delivered more than once?

**Answer:** Yes. Events are delivered at least once, so handlers should be idempotent.

### Exercise 3

Is event ordering guaranteed for rapid updates?

**Answer:** No. Do not depend on invocation order; use version or state checks if ordering matters.

### Exercise 4

Why can a trigger writing to the same triggering document create a loop?

**Answer:** Its write can produce another event that invokes the same function again.

### Exercise 5

Do Admin SDK writes inside a function pass through client Security Rules?

**Answer:** No. The function uses server credentials and bypasses Security Rules; validate and authorize in the backend.

### Exercise 6

How can an email notification avoid duplicate sends on retried invocations?

**Answer:** Use an idempotency/deduplication key or outbox record so repeated processing does not send a second email.

## Solved challenge: write an audit event when a task completes

**Challenge:** When a task's `done` field changes from false to true, create one audit event. Avoid duplicates if the trigger retries.

**Solution:** Use an `onDocumentUpdated` trigger for `tasks/{taskId}`. Read before and after snapshots; return unless `before.done == false` and `after.done == true`. Write the event to a stable ID derived from the task and completion version, such as `taskCompletionEvents/{taskId}-{version}`, using a set/merge that is safe to repeat. Include the task owner, actor context if available, and server timestamp. Validate the source record, avoid writing back to the triggering task, and test duplicate invocation in the emulator. If a task can be completed and reopened repeatedly, increment/use a stable transition ID so each genuine completion gets a distinct event.

## Chapter checklist

- [ ] I choose the correct create/update/delete/write trigger type.
- [ ] I use before/after snapshots for transition-specific behavior.
- [ ] I design handlers for repeated and out-of-order events.
- [ ] I prevent loops and secure privileged Admin SDK writes.
- [ ] I test triggers and side effects in the emulator.

## References

- [Firestore events in Cloud Functions](https://firebase.google.com/docs/functions/firestore-events)
