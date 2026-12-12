# Chapter 075: Inventory and Transaction-Safe Workflows

## What you will learn

This chapter uses inventory and checkout to explain when to use Firestore transactions, how to prevent overselling, why transaction code may run more than once, and how to make a request retry-safe. The same ideas apply to seat reservations, limited event tickets, and other workflows where a value must not go below zero.

## 1. The overselling problem

Suppose a product has one item left. Two customers read `stock = 1` at nearly the same time. Both decide they can buy the item, and each writes `stock = 0`. The database ends at zero, but the application accepted two orders for one item.

The problem is that “read the current value, decide, then write” must be atomic with respect to competing requests. A transaction groups the read and conditional writes so Firestore can detect a conflict and retry or reject one operation.

## 2. Basic inventory model

An inventory document might look like:

    products/{productId}
      name: "Blue Mug"
      available: 8
      active: true

An order document might look like:

    orders/{orderId}
      buyerUid: "user-17"
      productId: "mug-blue"
      quantity: 2
      status: "reserved"
      createdAt: Timestamp

The application must ensure that `available` never becomes negative and that each user action does not create duplicate orders when retried.

## 3. Transaction rules of thumb

A transaction typically:

1. Reads every document it needs to make a decision.
2. Checks the current values and business rules.
3. Performs writes only after the required reads.
4. Commits all writes atomically or commits none.

If a document read by the transaction changes concurrently, a client SDK may run the transaction callback again. Therefore, do not send an email, charge a card, mutate UI state, or call a third-party service from inside that callback. The callback should calculate intended database reads and writes only.

Transactions require a server connection and may fail offline. Keep them small and short. Do not read an entire product catalog or perform slow network calls inside a transaction.

## 4. Pseudocode for a safe reservation

The following pseudocode shows the decision; exact syntax differs by SDK:

    run transaction:
      read products/{productId}
      read orders/{idempotencyKey}

      if order already exists:
        return the existing order result

      if product is inactive:
        reject

      if available < requestedQuantity:
        reject as out of stock

      update product.available = available - requestedQuantity
      create orders/{idempotencyKey} with status "reserved"
      return reservation result

Because the product and order write commit together, the inventory decrement cannot succeed without its corresponding order record. If the same request is retried with the same idempotency key, the transaction can return the already-created order instead of decrementing again.

The idempotency key must be scoped to the user or checkout request and protected from collisions. Do not let one user choose another user's order path.

## 5. Reservation expiry and payment

Payment is an external side effect and should not run inside the Firestore transaction. A safer workflow separates inventory reservation from payment:

1. Transactionally reserve inventory and create an order with a unique request ID.
2. A trusted backend calls the payment provider.
3. Store the payment result and move the order to `paid` or `paymentFailed`.
4. If payment fails or the reservation expires, release inventory through another idempotent transaction.

This is a state machine, not one giant transaction. Example states:

    pending -> reserved -> paymentPending -> paid
                               |                 
                               +-> paymentFailed -> released

Use a transactional outbox or a reliable job record when the database state change must trigger external work. The worker should be safe to retry, and state transitions should reject invalid repeats.

## 6. Prevent duplicate requests

Mobile networks and clients may retry after a timeout even if the server committed the original request. A user may tap the purchase button twice. Use an idempotency key representing one logical checkout request, and store its outcome. Repeating the same key should return the same result rather than creating a second order.

If a request is retried with a new key each time, the backend cannot recognize it as the same action. Generate the key once per user action and reuse it for retries.

## 7. Validate every input

The trusted endpoint should verify:

- the caller is authenticated and allowed to purchase for the account;
- the product exists and is active;
- quantity is an integer in the allowed range;
- price comes from trusted product data, not a client-provided total;
- the idempotency key belongs to the caller and expected workflow;
- the inventory invariant remains true inside the transaction.

Security Rules can protect client-visible records, but a privileged server must perform its own authorization because server libraries bypass client rules.

## 8. Contention and scaling

Popular products may cause many transactions to read and update one inventory document. Transactions protect correctness, but heavy contention can cause retries and failures. Monitor transaction errors and latency. For extremely high-volume inventory, the data model may need reservations per shard or allocation buckets, while preserving the total-stock invariant.

Do not split inventory into arbitrary counters without a clear allocation rule. If every shard can independently claim the last unit, overselling can return. A scalable design must define how stock is partitioned and how the invariant is kept correct.

## 9. Exercises with answers

### Exercise 1

Why can two ordinary reads followed by two writes oversell the last item?

**Answer:** Both requests can read the same old stock value before either write commits, so both make a decision based on stale shared state.

### Exercise 2

Why must a transaction callback avoid charging a credit card directly?

**Answer:** The transaction callback may run more than once. Retrying it could charge the card repeatedly even though the database transaction commits only once.

### Exercise 3

What should a retry of the same checkout request do when the order already exists?

**Answer:** Use the same idempotency key to find and return the existing order result instead of decrementing inventory again.

### Exercise 4

Why should the server calculate the purchase price from trusted product data?

**Answer:** A client can tamper with its request. Accepting a client-supplied price could let a customer change the amount charged.

### Exercise 5

What happens if the transaction reads inventory, then another request changes it before commit?

**Answer:** The client library may rerun the transaction callback against the new value, or the transaction may eventually fail after finite retries. The application should handle the result safely.

### Exercise 6

Can the app assume payment and inventory writes belong in one Firestore transaction?

**Answer:** No. Payment is an external system. Use a staged state machine and idempotent processing, with compensating actions such as releasing a reservation if payment fails.

## Solved checkout challenge

**Challenge:** A customer taps “Buy” twice because the first response is slow. Ensure only one order is created and inventory decreases once.

**Solution:** The client creates one checkout idempotency key when the user begins the action and reuses it for both attempts. A trusted backend starts a Firestore transaction that reads the order document at that key and the product inventory. If the order already exists, it returns the stored status. Otherwise, it validates quantity and stock, decrements inventory, and creates the order with the same key in one atomic commit. After commit, the backend begins payment processing using a separate idempotent job keyed by the order ID. The transaction callback performs no external payment call. Repeated requests return the same order, and repeated job delivery cannot create a second charge if the payment provider also receives a stable idempotency key.

## Chapter checklist

- [ ] I use a transaction when a write decision depends on current database values.
- [ ] I keep transaction callbacks free from external side effects.
- [ ] I use one stable idempotency key per logical user action.
- [ ] I keep inventory, order, and reservation transitions consistent.
- [ ] I separate payment and other external calls from Firestore transactions.
- [ ] I monitor contention and preserve correctness while scaling.

## References

- [Firestore transactions](https://firebase.google.com/docs/firestore/manage-data/transactions)
