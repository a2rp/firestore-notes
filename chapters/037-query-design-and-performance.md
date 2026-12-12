# Chapter 037: Query Design and Performance

## Learning goal

Fast Firestore queries start with a model that matches the screen. This chapter covers selective filters, indexes, bounded reads, denormalized read models, and a practical way to investigate slow queries.

## Design the query from the screen

Before implementing a screen, write its query in plain language:

    Show 20 newest open tasks owned by the signed-in user.

Translate that into a source collection, filters, ordering, limit, cursor, and access rule. This prevents a common problem: downloading a huge collection and hoping the client can filter it cheaply.

## Filter early with useful fields

Fields such as `ownerId`, `workspaceId`, `status`, and `createdAt` can make queries specific to a user's scope. Choose fields that align with common screens and security rules. Consistent field presence and types make indexes and application logic predictable.

For multiple range filters, the order/selectivity of indexed fields can affect how much index data is scanned. Use realistic data and current query-performance guidance rather than guessing. Query Explain and profiling tools may be available for supported editions and APIs.

## Keep result sets bounded

Use `limit` and cursors for large lists. Load a first page, show it promptly, then fetch more only when requested. Avoid deep offsets when cursor pagination works. Do not attach realtime listeners to unbounded collections without a product reason.

## Reduce unnecessary reads

- Request only the screen's logical dataset rather than an entire collection.
- Avoid repeated reads of the same document when a short-lived app cache is appropriate.
- Consider a summary/read model when many screens repeatedly assemble the same display data.
- Be deliberate about listeners and unsubscribe when no longer needed.
- Avoid a pattern that reads each list row's related profile one by one without considering batching or denormalization.

Caching must balance freshness and privacy. Never reuse cached data across accounts without clearing or scoping it appropriately.

## Understand indexes and write tradeoffs

Indexes help queries find data, but they take storage and require maintenance when documents are written. An overly broad index configuration can increase write cost and index size. Exempt large fields that are never queried where appropriate, and keep only indexes needed by actual query patterns.

## Denormalize for repeated read patterns

If every feed row needs an author's display name, you might copy the name into a feed-entry document to avoid an extra read per row. This improves read simplicity but adds synchronization work. Decide whether copies are snapshots or must update, and build an idempotent repair process for backend-maintained views.

Do not denormalize blindly. Measure which reads dominate and identify the consistency requirement first.

## Avoid hotspots

Many writes to one document can contend, especially for global counters, sequential records, or highly popular shared state. Use distributed IDs, partitioning, or sharded counters when a measured workload requires them. The right approach depends on write rates and consistency needs; benchmark with representative patterns.

## A practical slow-query investigation

1. Record the exact query, target database, and a representative time range.
2. Check whether it returns too many documents or uses a deep offset.
3. Confirm the index exists and matches the query.
4. Verify filters and ordering select the intended documents.
5. Measure result count, latency, reads, and bytes transferred using available tools.
6. Compare with a bounded query or revised model in a test environment.
7. Recheck security rules and behavior before deploying the change.

An index error and a slow-but-valid query are different problems. Adding indexes does not fix an unbounded result or unnecessary repeated reads.

## Example: task dashboard

Inefficient approach:

    read every task in the database
    filter by owner and done state in the browser
    fetch each owner profile individually

Improved approach:

    query tasks where ownerId == current UID and done == false
    order by createdAt descending
    limit 20 and paginate
    use a small copied ownerName or cached profile if the consistency policy allows

The improved design bounds work and aligns the query with access rules. Evaluate the index and any copied name update policy.

## Exercises with answers

### Exercise 1

What should you define before implementing a query for a screen?

**Answer:** The collection, filters, ordering, page size/cursor, fields needed, access rule, and expected index.

### Exercise 2

Why is reading an entire collection and filtering in the browser often inefficient?

**Answer:** It transfers and reads records the screen does not need, increases latency/cost, and may conflict with security rules.

### Exercise 3

Does adding more indexes always make an application faster overall?

**Answer:** No. Indexes take storage and add work to writes; use indexes that support actual queries.

### Exercise 4

What is one tradeoff when copying an author's display name into feed entries?

**Answer:** Reads become simpler, but name changes may require updates or the app must accept historical/stale copies.

### Exercise 5

What is one way to make an unbounded feed query safer for a mobile screen?

**Answer:** Add ordering, a reasonable limit, and cursor pagination.

### Exercise 6

Why measure with representative data instead of only a tiny development collection?

**Answer:** Index scanning, result size, contention, and latency can behave differently at production-like scale.

## Solved challenge: speed up a dashboard

**Challenge:** The dashboard reads all tasks, filters locally, then reads each task's project and owner documents separately. Propose a more efficient design.

**Solution:** Add consistent `ownerId`, `projectId`, `done`, and `createdAt` fields to task documents. Query only the current user's open tasks, order by creation time, and limit the first page. If the row needs project title and owner display name, either maintain a compact denormalized display snapshot on the task/read model or batch/cache those related reads where supported. Paginate additional tasks, deploy the required composite index, and make security rules require ownership or workspace membership. Measure reads and latency before and after; clear user-scoped cache on sign-out.

## Chapter checklist

- [ ] I design queries from actual screens and user actions.
- [ ] I use selective filters, limits, and cursor pagination.
- [ ] I balance read efficiency against index write overhead.
- [ ] I make deliberate, repairable denormalization choices.
- [ ] I measure real query behavior and verify security after tuning.

## References

- [Firestore best practices](https://firebase.google.com/docs/firestore/best-practices)
