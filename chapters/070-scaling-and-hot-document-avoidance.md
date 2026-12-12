# Chapter 070: Scaling and Hot-Document Avoidance

## What you will learn

This chapter introduces hotspots: places where too many reads, writes, or deletes target the same document or a narrow range of document or index keys. You will learn how to distribute work, ramp up traffic safely, and recognize when a shared counter or sequential timestamp index needs a different design.

## 1. What does scaling mean?

Scaling means the database can continue to serve more data and operations while maintaining acceptable latency and reliability. Firestore can distribute data and workload, but the application must avoid patterns that concentrate too much activity in one place.

Think of a library with many service desks. If every visitor queues at one desk while the others are empty, adding more desks does not solve the bottleneck. A database hotspot is similar: most operations pile onto one document or a small key range.

## 2. Hot documents

A document that every user updates can become a bottleneck. A common example is one global counter:

    stats/global
      totalLikes: 120000

If each new like updates this same document, all writes compete for one location. You may see increased latency, transaction retries, or contention errors. The maximum practical rate depends on workload and cannot be summarized by one safe number for every document.

Other examples include:

- one chat-room document updated for every message;
- one inventory record receiving many concurrent purchases;
- one “last activity” document used by all users;
- one shared queue head updated by many workers.

Ask whether the shared value must be exact and updated synchronously. If not, an eventually aggregated design may distribute writes more evenly.

## 3. Hot key ranges

Firestore stores documents and index entries in ordered key spaces. Sequential document IDs such as `event-000001`, `event-000002`, and so on can direct many new writes to neighboring keys. Automatic document IDs use a scattered pattern, which helps distribute new-document writes.

An indexed field can also be sequential. For example, every new event may have a timestamp later than the previous event. If a high write rate targets that monotonically increasing indexed range, the index may become a hotspot even when document IDs are random. If the field is not queried, consider exempting it from indexing. If it is needed for a query, design and test an appropriate scalable query pattern rather than removing a required index blindly.

## 4. Distributed counters

To reduce contention on a counter, divide it into multiple shard documents. Each increment updates one shard, selected in a distributed way. To read the total, sum the shard values.

Conceptual structure:

    counters/likes/shards/0
      count: 41
    counters/likes/shards/1
      count: 38
    counters/likes/shards/2
      count: 44

The displayed total is `41 + 38 + 44 = 123`. More shards can spread writes, but they make reads more expensive and require a shard-count decision. A periodic aggregation or cached total can reduce read work, but then the cached value may be temporarily stale.

Use a trusted, appropriate update operation for increments. If a request may retry, ensure the same user action does not increment twice unintentionally. Sharding reduces contention; it does not make duplicate business events safe by itself.

## 5. Ramp up gradually

When launching a new collection or moving traffic to a new key range, do not immediately send a massive burst if the design is not already tested for it. Firestore adjusts distribution based on load, and that adaptation takes time. Gradual traffic ramp-up gives the system time to split and distribute work.

A rollout can begin with a small, deterministic percentage of users, then increase in stages while monitoring latency and errors. For a data migration, copy small batches, avoid sequential document IDs, track per-user or per-tenant migration state, and compare old and new records before switching traffic. Keep a rollback plan, noting that dual-writing during migration can add cost and complexity.

## 6. Reduce index fanout

Every indexed field can create index entries that must be updated on a write. Large maps, arrays, and fields the application never queries can add unnecessary work and storage. Review single-field and composite indexes and exempt unused fields when appropriate.

Do not disable indexing for a field that a query depends on. Test the real query set after every indexing change. The goal is to maintain only the indexes the application needs.

## 7. Queue and feed design examples

### Work queue

A single document named `queue/current` that every worker edits can be a hotspot. Instead, represent work as separate documents with distributed IDs and explicit status. Workers claim items using an appropriate atomic workflow and process independent documents in parallel. If strict global ordering is required, acknowledge that the coordination point is part of the workload and test it carefully.

### Activity feed

Store each activity item as its own document rather than rewriting one large feed document on every event. Use appropriate owner or tenant paths, cursor pagination, and indexes. At high write rates, investigate sequential timestamp indexing and key distribution.

### Inventory

An inventory item may legitimately need a transaction or atomic check to prevent selling more than available. Do not remove correctness controls just to improve write throughput. Measure contention, consider partitioning inventory only if the business can handle it, and keep the invariant explicit.

## 8. Observe hotspot symptoms

Look for:

- rising write latency while overall traffic is distributed;
- repeated transaction retries on one shared resource;
- deadline or contention errors around one document;
- a heatmap showing activity concentrated in a narrow key range;
- sudden issues after a rapid traffic ramp or sequential batch import.

Correlate these signals with the document paths, indexes, and workload. Changing the ID format will not fix a single-document hotspot; sharding a counter will not fix a sequential index field; removing an index will not fix contention on a document. Diagnose the specific concentration first.

## Exercises with answers

### Exercise 1

Why might a global counter become a hotspot?

**Answer:** Every update targets the same document, forcing concurrent writes to contend on one location.

### Exercise 2

Do automatic document IDs guarantee that every query or index is free of hotspots?

**Answer:** No. They help distribute document keys for new writes, but an indexed sequential field or a shared hot document can still concentrate work.

### Exercise 3

When is an index exemption for a sequential timestamp appropriate?

**Answer:** When the application does not query or order by that field through the index. If queries need it, retain a valid index strategy and address the workload another way.

### Exercise 4

What is one tradeoff of a distributed counter with many shards?

**Answer:** Writes spread across more documents, but reading the total requires reading and summing more shards or maintaining an aggregate that may be temporarily stale.

### Exercise 5

Why should traffic to a new collection be ramped gradually?

**Answer:** It gives load-based distribution time to adapt and helps avoid latency or errors caused by a sudden concentrated spike.

### Exercise 6

Would sharding a global counter solve the problem of all users updating one inventory document?

**Answer:** Not automatically. Inventory correctness may require a coordinated atomic check. Counter sharding addresses additive totals, not every shared-document invariant.

## Solved scaling challenge

**Challenge:** A popular post stores `likeCount` on one document, and a viral event causes write contention. Design a safer counter approach and explain its tradeoffs.

**Solution:** Keep the post document for stable post metadata, but distribute increments across a set of shard documents associated with the post. Choose a shard using a uniform random or stable distributed method, and use an atomic increment on that shard. To display the count, sum shards or maintain a periodically refreshed aggregate. If duplicate likes are not allowed, also record a unique like per user or use an idempotency design; sharding alone does not prevent duplicate increments. More shards can reduce write concentration but increase read and maintenance work. Load-test the shard count and aggregation approach, monitor latency and read cost, and adjust based on measured traffic.

## Chapter checklist

- [ ] I can identify a hot document and a hot key range.
- [ ] I understand random document IDs do not solve every hotspot.
- [ ] I can explain distributed counters and their read/write tradeoffs.
- [ ] I will review sequential indexed fields and unnecessary index fanout.
- [ ] I will ramp traffic and migrations gradually.
- [ ] I will preserve data correctness while optimizing contention.

## References

- [Firestore best practices](https://firebase.google.com/docs/firestore/best-practices)
