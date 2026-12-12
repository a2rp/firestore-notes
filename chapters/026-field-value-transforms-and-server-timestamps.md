# Chapter 026: Field Value Transforms and Server Timestamps

## Learning goal

Field value transforms let a write ask Firestore to calculate a common value atomically, instead of the client reading and recomputing it first. This chapter covers increments, array transforms, server timestamps, and their limits.

## Why use a transform?

Suppose two users both read `likes: 10`, add one, and write `11`. One update can overwrite the other. An atomic increment tells Firestore to add one to the stored value as part of the write:

    import { doc, increment, updateDoc } from "firebase/firestore";

    await updateDoc(doc(db, "posts", postId), {
      likes: increment(1)
    });

This avoids the simple client-side read-modify-write race. It does not make one extremely hot document infinitely scalable or prove that the caller is allowed to increment it.

## Server timestamps

Use `serverTimestamp()` when a field should represent the server's commit time:

    import { doc, serverTimestamp, updateDoc } from "firebase/firestore";

    await updateDoc(doc(db, "tasks", taskId), {
      updatedAt: serverTimestamp()
    });

The sentinel is a write instruction. After the server resolves it, the stored value is a timestamp. While a write is pending, a client snapshot may expose a pending estimate or unresolved value according to SDK settings; use snapshot metadata or the documented options when the UI needs to distinguish pending from committed data.

Typical uses include `createdAt`, `updatedAt`, `lastSeenAt`, and event times. For `createdAt`, avoid overwriting it on every edit; set it only on creation and update `updatedAt` later.

## Array union and remove

Use `arrayUnion()` to add values if they are not already present, and `arrayRemove()` to remove matching values:

    import { arrayRemove, arrayUnion, updateDoc } from "firebase/firestore";

    const userRef = doc(db, "users", userId);
    await updateDoc(userRef, {
      favoriteTopics: arrayUnion("firestore", "security")
    });

    await updateDoc(userRef, {
      favoriteTopics: arrayRemove("old-topic")
    });

These transforms are convenient for small tags or preferences. Array values are still embedded in one document; use subcollection documents for large independently managed lists.

## Delete a field with a transform

The SDK provides a field-delete sentinel for removing a field from an existing document:

    import { deleteField, updateDoc } from "firebase/firestore";

    await updateDoc(userRef, {
      temporaryLabel: deleteField()
    });

Deleting a field is different from setting it to `null`. Choose based on whether the field should be absent or explicitly present with no value.

## Transforms are not full business rules

`increment(-1)` does not automatically prevent a value from dropping below zero. `arrayUnion` does not confirm that the caller may add a member. `serverTimestamp` does not validate that a record is allowed to exist. Pair transforms with security rules or trusted server logic that enforces business constraints.

For conditions such as “decrement inventory only if stock is positive,” use a transaction or server workflow. For high-rate counters, investigate sharded counters or aggregation patterns rather than routing all writes to one document.

## Transform in a batch or transaction

Transforms can be included in supported writes in a batch or transaction. This can atomically combine a known event record and a counter update, provided the application understands the concurrency and authorization requirements. A transform does not turn a batch into a transaction that can read values.

## Exercises with answers

### Exercise 1

What transform adds one to a numeric field without the client reading its old value?

**Answer:** `increment(1)`.

### Exercise 2

When would you use `serverTimestamp()`?

**Answer:** When a timestamp should reflect the server commit time, such as `createdAt` or `updatedAt`.

### Exercise 3

Does `increment(-1)` ensure inventory stays nonnegative?

**Answer:** No. A transaction or trusted backend condition must check the current stock before decrementing.

### Exercise 4

What is the difference between `arrayUnion("x")` and replacing an array with `["x"]`?

**Answer:** `arrayUnion` adds the value without replacing other existing values; assigning a new array replaces the whole array field.

### Exercise 5

Is a missing field the same as a field set to `null`?

**Answer:** No. Use a delete-field transform to remove the field; `null` leaves it present with a null value.

### Exercise 6

Does a server timestamp sentinel immediately mean the client has a confirmed server timestamp?

**Answer:** Not necessarily. The write may be pending; use snapshot metadata or documented SDK behavior when the UI must distinguish pending from committed data.

## Solved challenge: update a task safely

**Challenge:** Mark a task complete, set `updatedAt` from the server, and increment a `completionEvents` value by one.

**Solution:**

    import { doc, increment, serverTimestamp, updateDoc } from "firebase/firestore";

    await updateDoc(doc(db, "tasks", taskId), {
      done: true,
      updatedAt: serverTimestamp(),
      completionEvents: increment(1)
    });

This is appropriate if the counter is for simple event tracking and its authorization is correct. If the count has business meaning or becomes a high-write hotspot, redesign it with a transaction, server-side event log, or sharded counter as needed.

## Chapter checklist

- [ ] I can use atomic increments and array transforms for suitable updates.
- [ ] I use server timestamps for authoritative commit-time fields.
- [ ] I distinguish field deletion from a null value.
- [ ] I know transforms do not enforce full business rules or authorization.
- [ ] I use transactions for conditional read-dependent updates.

## References

- [Add data to Firestore](https://firebase.google.com/docs/firestore/manage-data/add-data)
