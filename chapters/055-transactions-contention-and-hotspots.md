# Chapter 055: Transactions, Contention, and Hotspots

## Learning goal

Transactions protect read-dependent updates, but frequent writes to the same documents can cause contention, retries, and latency. This chapter explains why hotspots happen and how to redesign high-contention data.

## What is contention?

Contention occurs when multiple operations compete to read or write the same data at the same time. A transaction reads a document, another client changes it, and the first transaction may need to retry or eventually fail.

For example, thousands of users incrementing one `globalLikes` document can compete on the same key. A single product inventory document can also become a bottleneck if a very popular item receives many purchases concurrently.

## Keep transactions small and short

Transactions should read only the documents needed for the decision and write the minimum required state. Avoid:

- network calls to external systems inside the callback
- user interaction or long computation inside the transaction
- reading a huge set of documents to make one update
- repeatedly updating unrelated fields on a shared document

Callbacks may retry, and transaction duration/size have limits. Keep the callback deterministic and side-effect-free.

## Identify hot documents and keys

Look for patterns where many clients write the same document or nearby sequential keys. Examples include:

- one global counter
- one “last activity” field for a busy workspace
- monotonically increasing IDs in a high-volume collection
- one shared document containing all user presence state

Use production metrics, logs, and load tests to confirm the hotspot. A low-volume prototype may hide the issue.

## Distribute writes

Depending on the requirement, distribute writes across multiple documents or partitions:

- sharded counters for high-rate increments
- one document per user reaction rather than one shared like array
- partitioned time-series paths
- random or generated IDs rather than a sequential write key
- queue-based processing for strict workflow coordination

The display total may then require aggregation or a periodic summary. More scalable write patterns often trade immediate simple reads for distributed state and aggregation.

## Inventory requires business semantics

Inventory cannot be safely handled by blindly decrementing a counter when overselling is unacceptable. Use a transaction or trusted reservation workflow to check availability and write the order/reservation atomically. For very popular inventory, design queueing, reservation expiry, or allocation strategies that fit the product rather than relying on one hot document indefinitely.

## Avoid overusing transactions

For a simple increment where no precondition is needed, an atomic `increment()` transform may be simpler than reading inside a transaction. For a conditional decrement, use a transaction. For very high volume, neither one hot transaction nor one hot increment may scale; shard or redesign.

## Index hotspots

A high write rate to sequentially indexed values can also concentrate index work. Exempt fields from indexing if they are never queried, and follow current Firestore guidance for high write rates and key distribution. Do not remove an index blindly if the app depends on it.

## Measure contention

Load-test realistic concurrency and inspect transaction aborts/retries, write latency, error rates, and document write distribution. Run tests against a staging environment with representative data shape and deployment region. A function placed far from the database adds latency that can amplify contention windows.

## Exercises with answers

### Exercise 1

What is a hotspot document?

**Answer:** A document that receives many concurrent reads/writes and becomes a contention or throughput bottleneck.

### Exercise 2

Why should a transaction callback avoid calling an external API?

**Answer:** The callback may retry, causing repeated external effects, and the network call lengthens the transaction.

### Exercise 3

When is `increment(1)` suitable instead of a transaction?

**Answer:** When the update is a simple unconditional increment and does not depend on reading a current value or checking a precondition.

### Exercise 4

Why might sharding a counter make reads more complicated?

**Answer:** The total is distributed across shard documents and must be aggregated or periodically summarized.

### Exercise 5

What is a safe pattern for preventing overselling inventory?

**Answer:** Use a transaction or trusted reservation workflow that checks current stock and atomically records the reservation/order.

### Exercise 6

What should a load test measure for a high-contention workflow?

**Answer:** Concurrent write latency, transaction retries/aborts, error rates, and how writes are distributed across documents/indexes.

## Solved challenge: redesign a viral post counter

**Challenge:** A post receives thousands of likes per minute. Today every like increments `posts/{postId}.likeCount`. Suggest a scalable and correct pattern.

**Solution:** Store each user's like as a separate document with a stable path such as `posts/{postId}/likes/{userId}` so duplicate likes are idempotent and users can unlike independently. Maintain a sharded counter for high-rate count updates, with shards selected across a bounded/randomized set. A trusted function updates the corresponding shard when a like document is created/deleted, and the handler is idempotent. The app can sum shards or read a periodically refreshed summary for display. Measure actual volume, protect membership writes, and avoid trusting a client-supplied total.

## Chapter checklist

- [ ] I recognize repeated writes to one document as a hotspot risk.
- [ ] I keep transactions small, short, and side-effect-free.
- [ ] I choose between transforms, transactions, and distributed writes based on invariants and volume.
- [ ] I consider index write patterns as well as document writes.
- [ ] I measure concurrency in a representative environment before redesigning.

## References

- [Transaction contention](https://firebase.google.com/docs/firestore/transaction-data-contention)
