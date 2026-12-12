# Chapter 056: Counters, Sharding, and High-Write Patterns

## Learning goal

A counter is easy to display but can become a hot document when many clients update it. This chapter compares direct counters, membership records, sharded counters, and read-time aggregation.

## Simple counter for modest traffic

For a low-write counter, an atomic increment can be sufficient:

    updateDoc(postRef, { viewCount: increment(1) })

This avoids a read-modify-write race, but every update still targets one document. It does not make the document infinitely scalable, and it does not stop clients from incrementing values they should not control unless rules or server code restrict it.

## Store the event, not just the total

If the app needs to know who liked a post, store a like record:

    posts/post-1/likes/user-7
      createdAt: timestamp

Using a stable ID per user makes the operation idempotent: repeated “like” writes target the same record. The set of documents represents the source of truth, while a displayed `likeCount` can be computed or maintained separately.

## Sharded counter design

A sharded counter divides writes among multiple shard documents:

    posts/post-1/counterShards/shard-0: count = 12
    posts/post-1/counterShards/shard-1: count = 9
    posts/post-1/counterShards/shard-2: count = 15

Each event chooses a shard, often randomly or deterministically from an operation ID. To display the total, sum shard values or read a cached summary. More shards distribute write load but increase the work for reading the total.

The shard count is a design choice informed by expected write rate, latency, and cost. Benchmark and use current scaling guidance; do not choose an enormous shard count without a read strategy.

## Make counter updates correct

If a trigger increments a shard for every like event, duplicate trigger delivery can overcount. Use idempotency. One approach combines each unique like record with a deduplication marker or uses a workflow that ensures one counter increment per unique event. If unlike operations decrement a counter, retries and out-of-order changes must also be handled.

Do not trust client-provided counts. A server trigger can maintain a counter from create/delete events, but it too must tolerate retries and failure recovery.

## Read-time aggregation alternative

When write traffic is low or totals are requested infrequently, an aggregation query may be simpler than a maintained counter. Aggregations read index entries and may become slow/expensive for very large sets. Compare read-time aggregation with a write-time summary based on the product's access pattern.

## Periodic summaries

For a dashboard that can tolerate slight delay, a scheduled process can compute shard totals and write a summary document. The UI reads one summary field quickly. Include `updatedAt`, define how stale the summary may be, and build a repair/recompute process.

## Other high-write patterns

- Use generated/distributed document IDs for independent events.
- Avoid a single sequential counter as the source of every document ID.
- Partition time-series data by device/date when scale and access patterns require it.
- Keep frequently changing presence state separate from relatively static profile data.
- Avoid indexing large unqueried payload fields.
- Locate backend functions near the database to reduce round-trip latency.

## Example: view counts

If a video has modest traffic, `increment(1)` on `videos/{videoId}.viewCount` may be adequate. If it becomes viral, write view events with deduplication rules or shard the counter and periodically summarize. Decide whether the count must be exact in real time or can be approximate/slightly delayed. Use rate limiting or abuse controls to avoid meaningless automated increments.

## Exercises with answers

### Exercise 1

Does using `increment(1)` distribute writes across documents?

**Answer:** No. It is atomic but still updates the same target document.

### Exercise 2

What does a sharded counter distribute?

**Answer:** Counter updates across multiple shard documents rather than one hot document.

### Exercise 3

What is one tradeoff of increasing the shard count?

**Answer:** Writes spread more broadly, but summing the total requires reading more shard documents.

### Exercise 4

Why is one like document per user helpful?

**Answer:** It records membership/identity and a stable path makes repeated like requests idempotent.

### Exercise 5

What can duplicate trigger delivery do to a counter?

**Answer:** It can increment the same logical event more than once unless the handler deduplicates it.

### Exercise 6

When might a periodic counter summary be acceptable?

**Answer:** When the UI can tolerate a small delay and a scheduled recomputation reduces frequent multi-shard reads.

## Solved challenge: maintain a comment count

**Challenge:** A post receives many comments. The app needs a quick count, but comments must remain individually queryable and duplicate event delivery must not inflate the total.

**Solution:** Store each comment as a document with a stable comment ID. Maintain a sharded count through a trusted backend trigger. The trigger uses the comment ID as an idempotency key so a repeated create event cannot increment twice; deletion decrements only if the comment's counter contribution has not already been reversed. Periodically reconcile the shard sum against the comment collection in a controlled job. If traffic is modest, use a simpler aggregation query instead and measure before adding sharding. Display a cached summary with its freshness timestamp if exact immediate totals are not required.

## Chapter checklist

- [ ] I know an atomic increment still targets one document.
- [ ] I choose direct, aggregate, or sharded counting based on measured traffic.
- [ ] I make trigger-based counter changes idempotent.
- [ ] I preserve event-level records when the product needs identity/history.
- [ ] I define freshness and reconciliation for maintained summaries.

## References

- [Distributed counters](https://firebase.google.com/docs/firestore/solutions/counters)
