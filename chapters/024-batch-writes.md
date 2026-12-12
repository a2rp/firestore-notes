# Chapter 024: Batch Writes

## Learning goal

A write batch groups multiple Firestore writes into one atomic commit. This chapter shows when to use batches, how to build one with the Web SDK, and why a batch is different from a transaction.

## What atomic means

For a committed batch, Firestore applies all included writes together or none of them. This is useful when a small set of related changes must not be partially applied.

Example: adding a task and an audit record together. If the batch succeeds, both appear; if the batch is rejected, neither write is committed.

Atomicity does not mean the batch can read current values and make decisions based on them. Use a transaction when your logic must read documents and conditionally write based on those reads.

## Create a batch with the modular Web SDK

    import { doc, writeBatch } from "firebase/firestore";

    const batch = writeBatch(db);

    const taskRef = doc(db, "tasks", "task-1");
    const auditRef = doc(db, "auditEvents", "event-1");

    batch.set(taskRef, {
      title: "Prepare release",
      done: false,
      ownerId: currentUser.uid
    });

    batch.set(auditRef, {
      type: "task-created",
      taskId: taskRef.id,
      actorId: currentUser.uid
    });

    await batch.commit();

Writes are queued in memory until `commit()`. Await that promise and handle failure. The batch is not committed merely because the `set`, `update`, or `delete` method was called.

## Supported operations

A batch can contain document sets, updates, and deletes. Build the operations first and commit once. A batch cannot perform reads that influence its operations.

Use merge options when a set should preserve fields. Use update when the document must exist. A failed update can reject the whole batch, so check whether every operation's semantics match the intended workflow.

## Batches versus transactions

Use a batch when:

- all writes are already known
- no read is needed to decide the result
- all writes should commit together

Use a transaction when:

- you must read current values
- a write depends on those values
- concurrent modifications should cause a retry or conflict-aware result

Example: creating an audit row and a known task update can be a batch. “If the inventory count is at least one, subtract one and create a purchase” requires a transaction or trusted server-side equivalent because the decision depends on current inventory.

## Batch size and bulk work

Batches have maximum operation and request-size limits. Do not create one enormous batch for an unbounded import. Check the current limits for your database mode, split work into bounded chunks, and make the overall job restartable. Multiple batches are not one global atomic operation: earlier chunks may have succeeded when a later chunk fails.

For large server-side imports, use an appropriate bulk-writing tool or API and measure throughput. Keep the batch size below current hard limits with a safety margin for serialized request size and index work.

## Security and failure behavior

For client SDK writes, security rules evaluate the batch operations. Design rules so allowed writes and related data invariants are protected. A batch should not be treated as a way to bypass authorization.

If `commit()` rejects, show a useful error and inspect which condition may have failed. Because the batch is atomic, it is not correct to tell the user that only some of its included writes succeeded. If a larger multi-batch job fails, track each committed chunk separately.

## Example: move a task between lists

If the application models a task as moving from one parent path to another document, it can create the destination and delete the source in one batch:

    const batch = writeBatch(db);
    batch.set(destinationTaskRef, taskData);
    batch.delete(sourceTaskRef);
    await batch.commit();

This prevents a committed state where only one of these two writes occurred. Ensure that IDs, ownership, and any referenced data remain correct after the move.

## Exercises with answers

### Exercise 1

What is the main benefit of an atomic write batch?

**Answer:** Its included writes commit together or none commit, avoiding partial application of that group.

### Exercise 2

Can a batch read a balance and decide whether to subtract money?

**Answer:** No. Use a transaction or trusted server workflow when writes depend on current values.

### Exercise 3

At what point are queued batch writes sent for commit?

**Answer:** When `await batch.commit()` is called.

### Exercise 4

If a batch contains an update to a missing document and that update fails, what happens to the other writes in that batch?

**Answer:** The batch does not partially commit; the atomic batch is rejected.

### Exercise 5

Can several separate batches form one atomic operation across all of them?

**Answer:** No. Each batch commits independently; a later failure does not roll back earlier committed batches.

### Exercise 6

What must you do before relying on a batch for a huge import?

**Answer:** Check current operation/request limits, split into bounded chunks, and design restart and progress handling.

## Solved challenge: publish an article and audit event

**Challenge:** Publish a draft article and create a corresponding audit event in the same atomic commit.

**Solution:**

    import { doc, serverTimestamp, writeBatch } from "firebase/firestore";

    const batch = writeBatch(db);
    const articleRef = doc(db, "articles", articleId);
    const eventRef = doc(db, "auditEvents", eventId);

    batch.update(articleRef, {
      status: "published",
      publishedAt: serverTimestamp()
    });

    batch.set(eventRef, {
      type: "article-published",
      articleId,
      actorId: currentUser.uid,
      createdAt: serverTimestamp()
    });

    await batch.commit();

If the article is missing or either write is denied, the batch fails as a group. Rules must authorize the actor and constrain allowed fields. Generate a unique audit event ID or use an idempotency key if the publishing request may be retried.

## Chapter checklist

- [ ] I use a batch for known writes that should commit together.
- [ ] I use a transaction when decisions depend on reads.
- [ ] I await the batch commit and handle its result.
- [ ] I know multiple batches are not globally atomic.
- [ ] I check current limits before bulk-writing large datasets.

## References

- [Batched writes](https://firebase.google.com/docs/firestore/manage-data/transactions#batched-writes)
