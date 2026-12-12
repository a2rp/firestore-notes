# Chapter 017: Common Data Modeling Patterns

## Learning goal

This chapter brings together recurring Firestore modeling choices: parent-child data, feed records, membership, counters, snapshots, and read models. Patterns are tools, not rules; choose one only after matching it to your application's queries and access model.

## Pattern 1: user-owned records

For private personal records, use a user-scoped path:

    users/{userId}/notes/{noteId}

This makes the ownership relationship visible in the path. A rule can compare `{userId}` with the authenticated UID. If administrators need to query all notes across users, consider a top-level `notes` collection with an `ownerId` field or a collection-group query, depending on the desired operations.

## Pattern 2: shared records with membership

For a workspace shared by members:

    workspaces/{workspaceId}
    workspaces/{workspaceId}/members/{userId}
    workspaces/{workspaceId}/documents/{documentId}

The membership document can contain a role and join time. Rules can check membership before allowing reads and writes. For a member's personal workspace list, maintain a reverse membership index such as `users/{userId}/workspaceMemberships/{workspaceId}` when that query is needed. Define how both copies are kept consistent.

## Pattern 3: unbounded child records

Comments, messages, audit events, and uploads may grow indefinitely. Give each record a document path and query a limited page:

    posts/{postId}/comments/{commentId}

Add a timestamp and a stable ordering field. Use pagination rather than loading every child at once. If users need to search across all comments, use a collection-group query or a dedicated search service.

## Pattern 4: feed entries as snapshots

A feed item may copy a small amount of source data to make the feed fast to render:

    users/{userId}/feed/{entryId}
      postId: "post-9"
      authorName: "Mina"
      preview: "A short excerpt"
      createdAt: timestamp

This is a materialized view: data is prepared for a read pattern. Decide whether old feed entries update when the source changes, whether deleted source records remove feed entries, and how background retries avoid duplicates.

## Pattern 5: counters

A `likeCount` field is convenient for display, but incrementing one document for every high-volume event can create contention. For low traffic, a trusted transaction or server-side atomic increment may be sufficient. For high write rates, consider sharded counters and calculate/aggregate the displayed value. Use membership documents to represent which user liked an item; do not trust a client-provided count.

## Pattern 6: singleton and configuration documents

For one known configuration object, choose a stable path such as:

    appConfig/public

Stable paths make reads and updates idempotent. Restrict write permission carefully. Separate public configuration from secrets; client-readable Firestore data is not a place for private credentials.

## Pattern 7: time-series and event data

For events, store an event timestamp and fields needed to filter or display:

    devices/{deviceId}/readings/{readingId}
      measuredAt: timestamp
      temperatureC: 21.8

Define retention, query windows, and write distribution. If event volume is large, consider partitioning by time or another scalable strategy after evaluating current platform guidance. Do not use a single document as an ever-growing event log.

## Pattern 8: read models and summary documents

When a screen needs information from several sources, a summary document can store the fields needed for that screen. For example:

    users/{userId}/dashboard/summary
      openTaskCount: 4
      latestTaskTitle: "Review API notes"

Summary fields make reads simple but must be maintained when source records change. Build the summary transactionally when possible for small coordinated changes, or with an idempotent backend workflow and reconciliation for asynchronous processing.

## Pattern 9: soft deletion and archival

Instead of immediately deleting a record, an application may set `deletedAt` or `archived: true`. Queries must filter archived records out, rules should define whether they are readable, and retention policy should decide when permanent deletion occurs. Soft deletion does not itself satisfy privacy erasure or data-retention requirements.

## Pattern 10: stable idempotency keys

For operations that may be retried (payment callbacks, imports, event handlers), create a deterministic document ID from a validated operation key when appropriate:

    processedEvents/{eventId}

Then the handler can check or write the same record on retry rather than create duplicates. Ensure the chosen key is unique within its scope and does not expose secrets.

## Compare a pattern against requirements

For every pattern, ask:

    Which screen does it optimize?
    What query reads it?
    Which updates can make copies stale?
    What is its growth limit?
    How do rules verify access?
    How are retries and deletion handled?

If these questions have no clear answers, the data model is not ready to implement.

## Exercises with answers

### Exercise 1

Where might private personal notes live when ownership is naturally user-scoped?

**Answer:** A path such as `users/{userId}/notes/{noteId}`, with rules that verify the authenticated user matches the path owner.

### Exercise 2

Why might a feed entry copy an author's display name?

**Answer:** It can render a feed in fewer reads, but the app must decide whether old entries keep the historical name or are updated after a rename.

### Exercise 3

Why can one frequently updated counter become a bottleneck at high volume?

**Answer:** Many writes contend on the same document. A sharded counter or another aggregation strategy can distribute writes.

### Exercise 4

How can an event handler avoid writing duplicate records on retry?

**Answer:** Use an idempotency key and write to the same deterministic processing record or transactionally check for prior completion.

### Exercise 5

Does `archived: true` automatically delete sensitive data?

**Answer:** No. It only marks a record. Retention, access, and permanent deletion policies remain necessary.

### Exercise 6

What must be planned for a summary document such as `openTaskCount`?

**Answer:** Which writes update it, how retries avoid double counting, how concurrency is handled, and how to reconcile or repair errors.

## Solved challenge: design a team activity feed

**Challenge:** Members need a newest-first feed of activity in a team workspace. Activities should remain readable after the actor changes their profile name. The feed can grow without bound.

**Solution:**

    workspaces/{workspaceId}/activity/{activityId}
      actorId: "user-7"
      actorNameAtEvent: "Mina"
      type: "task-completed"
      taskId: "task-11"
      createdAt: timestamp

Create one activity document for each event, with an indexed timestamp and pagination. Store `actorNameAtEvent` as an intentional historical snapshot. Rules should verify workspace membership. If the app must remove activity on account deletion, implement a cleanup policy; a subcollection does not cascade automatically. Event creation should be idempotent if retried by a backend trigger.

## Chapter checklist

- [ ] I can choose a pattern based on actual screens and queries.
- [ ] I separate unbounded records from fixed-size documents.
- [ ] I recognize feed copies and summaries as denormalized read models.
- [ ] I account for counter contention and retry idempotency.
- [ ] I include access, retention, and deletion behavior in the design.

## References

- [Firestore data structure](https://firebase.google.com/docs/firestore/manage-data/structure-data)
