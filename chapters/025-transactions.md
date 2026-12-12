# Chapter 025: Transactions

## Learning goal

Transactions let an application read current document values and commit dependent writes atomically. You will learn when to use one, how a transaction can retry, and why its callback must not perform external side effects.

## The read-modify-write problem

Suppose a product has one item left. Two buyers read `stock: 1` at nearly the same time. If each client independently writes `stock: 0` and creates an order, both may believe they bought the last item.

A transaction reads the current stock, checks the condition, and writes only if the value is still valid. Firestore may retry the callback if a document it read changed before commit, so the decision can be recalculated using fresh data.

## Transaction with the modular Web SDK

    import { doc, runTransaction } from "firebase/firestore";

    const inventoryRef = doc(db, "inventory", "item-1");

    const result = await runTransaction(db, async (transaction) => {
      const inventorySnapshot = await transaction.get(inventoryRef);

      if (!inventorySnapshot.exists()) {
        throw new Error("Item does not exist.");
      }

      const stock = inventorySnapshot.data().stock;
      if (stock < 1) {
        throw new Error("Out of stock.");
      }

      transaction.update(inventoryRef, { stock: stock - 1 });
      return { remaining: stock - 1 };
    });

The example is illustrative. A real purchase should also validate price and create an order in the same transaction or in a carefully designed trusted backend workflow. Never trust the browser's price as authoritative.

## Read before writing

Transaction operations have ordering rules. Read the documents needed to make the decision first, then queue writes. Do not wait for user input while a transaction is running. Keep the callback short and limited to database decisions.

Transactions are atomic: if the transaction succeeds, its writes commit together. If the callback throws or the operation cannot commit, its writes are not applied.

## A transaction callback can run more than once

Firestore may retry a transaction after contention. Therefore, do not put side effects inside the callback, such as:

- charging a credit card
- sending email or push notifications
- mutating global app state
- generating an externally visible sequential number
- calling an unrelated API

Those actions could happen more than once even though the transaction eventually commits once or fails. Instead, commit database state and then trigger an idempotent backend workflow, or use an outbox/idempotency pattern for external actions.

## Transactions versus batches

Use a transaction if the write depends on data you read. Use a batch if all writes are already known and no read-dependent decision is needed.

Example:

    Create a task + audit entry with known values -> batch
    Decrement inventory only if stock > 0 -> transaction

Transactions incur reads for the documents they access and can be retried. Batches avoid transaction reads but cannot protect a decision based on the latest value.

## Transactions are online and bounded

Client transactions require a connection to coordinate with the server and may fail offline. They also have limits on duration, request size, and read/write work; check current limits for your database mode. For larger workflows, use a backend process, task queue, or state machine rather than one long transaction.

## Contention and design

If many clients repeatedly update the same document, transaction retries can rise and throughput can suffer. Avoid one shared hot counter or inventory record for extremely high write rates without measuring. Consider sharded counters, partitioning, reservations, or a different domain workflow where suitable.

Do not use a transaction merely because a write feels important. Use it when several operations must be consistent based on current database values. For idempotent simple field changes, an update or atomic transform may be enough.

## Exercises with answers

### Exercise 1

When is a transaction appropriate?

**Answer:** When the write decision depends on current values read from Firestore and must remain correct under concurrent changes.

### Exercise 2

Can a transaction callback be invoked more than once?

**Answer:** Yes. Firestore may retry it after contention.

### Exercise 3

Should a transaction callback send a confirmation email?

**Answer:** No. A retry could send the email more than once. Trigger an idempotent external workflow after the database transaction or use an outbox design.

### Exercise 4

For a known task write and known audit write that must commit together, which is simpler: transaction or batch?

**Answer:** A batch, because no read is needed to decide the writes.

### Exercise 5

Can a client transaction reliably complete while fully offline?

**Answer:** No. Transactions need server coordination; they can fail offline. Offline writes are a different mechanism.

### Exercise 6

What happens if two buyers both read stock `1` and one transaction commits first?

**Answer:** The other transaction detects the conflicting change and may retry. On retry it sees stock `0` and should reject the purchase.

## Solved challenge: claim a limited seat

**Challenge:** A workshop has a `remainingSeats` field. Atomically claim one seat if at least one remains, and return the remaining count.

**Solution:**

    import { doc, runTransaction } from "firebase/firestore";

    async function claimSeat(db, workshopId) {
      const workshopRef = doc(db, "workshops", workshopId);

      return runTransaction(db, async (transaction) => {
        const snapshot = await transaction.get(workshopRef);
        if (!snapshot.exists()) throw new Error("Workshop not found.");

        const remaining = snapshot.data().remainingSeats;
        if (!Number.isInteger(remaining) || remaining <= 0) {
          throw new Error("No seats remain.");
        }

        const nextRemaining = remaining - 1;
        transaction.update(workshopRef, { remainingSeats: nextRemaining });
        return nextRemaining;
      });
    }

For a real booking, create a reservation document in the same transaction and use a stable request key to prevent duplicate claims on retry. Validate input and enforce access on a trusted backend or appropriate rules. Do not send a payment request from inside the callback.

## Chapter checklist

- [ ] I use transactions for read-dependent writes.
- [ ] I understand they can retry and must be short and side-effect-free.
- [ ] I distinguish a transaction from a write batch.
- [ ] I account for online coordination, contention, and current limits.
- [ ] I design idempotent handling for external actions after commit.

## References

- [Transactions](https://firebase.google.com/docs/firestore/manage-data/transactions)
