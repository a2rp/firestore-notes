# Chapter 086: Practice Exercises and Solutions

## How to use this chapter

Try each question before reading its solution. The exercises revisit the course's main ideas: modeling, reads and writes, queries, Rules, listeners, offline behavior, transactions, TTL, scaling, cost, testing, and releases. Use synthetic data in a development project or emulator.

## Part A: Data modeling

### Exercise 1: Pick a structure

A learning app stores courses, and each course can have thousands of lessons. Should every lesson be stored in one array on the course document or in a separate collection?

**Solution:** Store lessons as separate documents, for example `courses/{courseId}/lessons/{lessonId}`. A growing array makes the course document larger, harder to paginate, and more likely to be rewritten concurrently. Separate documents support focused queries and pagination.

### Exercise 2: Model many-to-many membership

Users can join multiple workspaces, and each workspace has many users. Where should role information live?

**Solution:** Store a membership document per user and workspace, such as `workspaces/{workspaceId}/members/{uid}` with a role field. This represents each user's role within that specific workspace. A global role on the user profile cannot represent different roles in different workspaces.

### Exercise 3: Choose a document ID

A service plans to create a large number of event records. It proposes IDs `event-00001`, `event-00002`, and so on. What is a safer default?

**Solution:** Use automatic scattered document IDs or another well-distributed ID strategy. Sequential IDs can concentrate writes on neighboring keys. If ordered retrieval is needed, use a timestamp field and design the index/query pattern for the expected rate.

## Part B: CRUD and queries

### Exercise 4: Patch one field

A user marks a task complete. Why is a targeted update safer than replacing the whole task document with a client copy?

**Solution:** A targeted update changes only `completed` and perhaps `updatedAt`. Replacing the whole document from a stale client copy could overwrite another user's newer title or other fields.

### Exercise 5: Paginate a feed

A feed has 20,000 posts. The first page shows 25. What should the next page request use?

**Solution:** Use a cursor based on the last document from the previous page, together with the same filters and ordering and a limit of 25. Avoid an offset that skips through thousands of earlier results.

### Exercise 6: Understand a rules/query mismatch

Rules permit users to read documents where `tenantId` equals their tenant. The app queries the entire `orders` collection and expects Rules to remove other tenants' orders. What is wrong?

**Solution:** Rules are not filters. The query must be constrained to the tenant's data, and the rules must verify that the authenticated user is authorized for that tenant. Test both a tenant-scoped query and a broad query.

### Exercise 7: Identify an index issue

A query filters orders by `status` and sorts by `createdAt`. It returns a missing-index error. What is the proper sequence?

**Solution:** Confirm the query is needed, add the matching composite index definition to version control, deploy it to the intended project/database, wait for it to become ready, and then test the query. Do not retry endlessly while the index is missing.

## Part C: Consistency, security, and real-time behavior

### Exercise 8: Prevent overselling

Two customers try to reserve the last ticket at the same time. What should the backend do?

**Solution:** Run a transaction that reads current inventory, checks availability, decrements stock, and creates a reservation/order atomically. Use an idempotency key so a retry of one checkout does not reserve twice. Perform payment outside the transaction and track the workflow as explicit states.

### Exercise 9: Protect comments

What should a comment write validate besides authentication?

**Solution:** Verify workspace or room membership, the user's role, that the author ID matches the authenticated UID, that the body has an allowed type and length, and that the client cannot alter protected fields such as moderation state or server timestamp.

### Exercise 10: Stop a listener leak

An app's snapshot-listener count grows every time a user opens and closes a screen. What should you inspect?

**Solution:** Make sure the listener's unsubscribe/dispose function runs when the screen or service lifecycle ends. Avoid creating a new listener during every render without removing the old one.

### Exercise 11: Handle stale data

An offline task list is visible, but the app is not sure whether it is current. What should the UI do?

**Solution:** Use snapshot metadata or connection state to label cached data, show when a write is pending, and update the UI after a server-backed snapshot arrives. Do not rely on stale cached data for critical permissions or inventory actions.

### Exercise 12: Separate TTL from access control

A temporary download record expires at 11:00. Firestore may delete it later. How can the download endpoint enforce expiry at 11:00?

**Solution:** The endpoint checks the record's trusted expiration timestamp on each request and refuses downloads after the deadline. TTL handles eventual cleanup; it is not the immediate authorization check.

## Part D: Cost, scale, operations

### Exercise 13: Estimate reads

600 users each open a 12-document page three times per day. What is the rough returned-document read count for those page loads?

**Solution:** `600 * 12 * 3 = 21,600` document reads per day for those returned task documents, before profile reads, retries, listener updates, index-entry charges or other edition-specific units.

### Exercise 14: Diagnose a hotspot

All users update `stats/global/likeCount` when they like a post. What is the issue and one possible solution?

**Solution:** The single shared document can become a contention hotspot. A distributed counter spreads increments across shard documents and sums them for display. It adds read/aggregation work, and a separate idempotency design may still be needed to prevent duplicate likes.

### Exercise 15: Understand a budget alert

The monthly budget sends an alert at 80%, but Firestore still accepts requests. Is that necessarily broken?

**Solution:** No. A budget alert usually notifies; it is not automatically a hard usage cap. The team needs a response plan to inspect billing and safely stop a runaway job or fix duplicate reads.

### Exercise 16: Recover safely

A backup is restored to a point before a user deletion request. What could happen?

**Solution:** The restored data may contain records that were deleted after that backup point. The recovery procedure may need to replay later deletion requests or reconcile changes before exposing the restored database.

## Part E: Security Rules mini-review

### Exercise 17: Spot the insecure rule

What is wrong with this rule for private user data?

    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null;
    }

**Solution:** Any authenticated user can read or write every user's data. At minimum, access should be tied to `request.auth.uid == userId`, with separate validation for allowed write fields and any shared access model. Deny by default and test cross-user denial.

### Exercise 18: Protect a role field

An owner document has `role: "viewer"`. The user should edit their display name but never grant themselves `owner`. What should the Rules enforce?

**Solution:** Permit only the intended profile fields to change, and require the role to remain equal to its existing value on self-service updates. Role changes should be performed through trusted owner-authorized logic and tested against direct client writes.

### Exercise 19: Test authorization

Name a minimal set of test actors for a workspace rule suite.

**Solution:** At least an owner, an editor, a viewer or commenter as applicable, a non-member, and a signed-out user. Test allowed and denied operations, direct document paths, and list queries.

## Part F: Solved coding/design challenges

### Challenge 1: Create an idempotent comment

**Task:** A mobile client retries a comment submission after a timeout. Prevent duplicate comments.

**Solution:** Generate one stable comment ID or request key when the user submits, and reuse it on retries. The write creates or checks the same document path. Validate `authorUid` against the authenticated user and verify workspace membership in Rules. If a trusted backend creates the comment, make its handler idempotent too. The UI can display pending state and later reconcile with the server result.

### Challenge 2: Model read receipts

**Task:** A chat app needs to know the last message each member has read.

**Solution:** Store a per-member read position under `rooms/{roomId}/members/{uid}`, such as `lastReadMessageId` or `lastReadAt`. Update only the current member's state. Do not update one shared room document for every member's read event. Rules verify room membership, and the message history remains in a paginated subcollection.

### Challenge 3: Reduce a repeated query

**Task:** A screen makes the same profile and workspace reads in three components during one load.

**Solution:** Profile the whole screen, then centralize or share the result within the appropriate app state/repository lifecycle. Start independent reads concurrently. Avoid a cache that crosses user or tenant boundaries, and refresh when the freshness policy requires it. Compare read count and latency before and after.

### Challenge 4: Delete a workspace

**Task:** A trusted owner requests deletion of a workspace with tasks, comments, activity, and file attachments.

**Solution:** Verify the owner's identity and permission, mark the workspace as pending deletion to block new writes, then run a restartable server-side job. Enumerate and delete task documents and their comments, activity records, and attachment objects in bounded batches. Track progress with an idempotent job record. Finally remove the workspace and memberships, retain only a minimal completion audit if policy allows, and verify no dependent records remain. Test the workflow in staging before production.

### Challenge 5: Release a new index-backed feature

**Task:** A dashboard query adds a status filter and `updatedAt` ordering. Plan the release.

**Solution:** Add the index definition and query tests to the pull request. Run Rules and application tests in the emulator. Deploy the index to staging, wait for readiness, and smoke-test the query. Deploy to production and wait for index readiness before releasing code that depends on it. Verify the project/database target, then monitor latency and query errors after release.

## Final practice checklist

- [ ] I can explain why document structure follows query and access patterns.
- [ ] I use bounded queries, cursors, and indexes deliberately.
- [ ] I secure paths and fields with Rules and server authorization.
- [ ] I use transactions for invariants and idempotency for retries.
- [ ] I understand listeners, offline cache, and stale-data tradeoffs.
- [ ] I can estimate usage and recognize hotspots.
- [ ] I can test with the emulator and deploy through staging.
- [ ] I have a deletion and restore plan for nested data.

## References

- [Firestore query documentation](https://firebase.google.com/docs/firestore/query-data/queries)
