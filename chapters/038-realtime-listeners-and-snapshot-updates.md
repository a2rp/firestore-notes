# Chapter 038: Realtime Listeners and Snapshot Updates

## Learning goal

Firestore listeners let a screen respond to document or query changes without repeatedly asking for a one-time read. This chapter introduces `onSnapshot`, its initial result, and the difference between a document listener and a query listener.

## One-time read or listener?

Use `getDoc` or `getDocs` when the screen needs a result once. Use `onSnapshot` when it adds value for the interface to update as matching data changes, such as a chat room or collaborative task board.

Realtime updates add lifecycle and read considerations. Do not listen to every collection by default. Listen to the smallest query that supports the visible screen and stop the listener when the screen no longer needs it.

## Listen to one document

    import { doc, onSnapshot } from "firebase/firestore";

    const taskRef = doc(db, "tasks", "task-1");

    const unsubscribe = onSnapshot(taskRef, (snapshot) => {
      if (!snapshot.exists()) {
        showDeletedTask();
        return;
      }

      renderTask(snapshot.data());
    });

The listener immediately provides an initial snapshot, then calls the callback again when the document changes. The first result may come from local cache while the SDK also contacts the server, depending on platform and configuration.

## Listen to a query

    import { collection, onSnapshot, orderBy, query, where } from "firebase/firestore";

    const q = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      orderBy("createdAt", "desc")
    );

    const unsubscribe = onSnapshot(q, (querySnapshot) => {
      const tasks = querySnapshot.docs.map((taskSnapshot) => ({
        id: taskSnapshot.id,
        ...taskSnapshot.data()
      }));
      renderTasks(tasks);
    });

The callback receives a query snapshot representing the current matching result set. You can rebuild the UI from all `docs`, or inspect `docChanges()` to process additions, modifications, and removals incrementally.

## Understand snapshot changes

A task may be added to the result because it now matches the filters, modified while it remains in the results, or removed because it no longer matches or was deleted. A `removed` change does not necessarily mean the underlying document was deleted; it may simply no longer satisfy the query.

Example: if the query listens to `done == false` and someone marks a task done, that task leaves the result set. The UI should remove it from the open-task list.

## Render local writes and pending state

Client SDKs can notify listeners about local writes before the server acknowledges them (latency compensation). Snapshot metadata can indicate pending writes or whether data came from cache. Use these signals when the UI needs to show “saving” versus “confirmed.” Do not tell the user an important server-side action completed merely because a local optimistic change appeared.

## Unsubscribe when the view closes

`onSnapshot` returns an unsubscribe function. Call it when the component unmounts or the user leaves the view:

    const unsubscribe = onSnapshot(q, handleSnapshot, handleError);

    // Later, during cleanup:
    unsubscribe();

In a React effect, return the unsubscribe function from the effect callback. In other UI frameworks, use their lifecycle cleanup mechanism. If the user changes account, also stop listeners scoped to the previous user before starting new ones.

## Handle listener errors

Pass an error callback to handle permission errors, invalid queries, or other failures:

    const unsubscribe = onSnapshot(
      q,
      (snapshot) => renderTasks(snapshot.docs),
      (error) => {
        console.error("Task listener failed", error);
        showTaskError();
      }
    );

After a listener receives an error, it does not continue delivering normal events. Show an appropriate UI state and decide whether a deliberate retry is needed.

## Listener cost and scope

The initial result and later changes can generate reads according to Firestore's current pricing rules. A broad, long-lived listener may be costly and consume bandwidth. Filter by the current user or workspace, use limits, unsubscribe promptly, and avoid duplicating listeners for the same view.

## Exercises with answers

### Exercise 1

What function does the modular Web SDK use to listen for changes?

**Answer:** `onSnapshot`.

### Exercise 2

What does `onSnapshot` return in the Web SDK?

**Answer:** An unsubscribe function used to stop receiving future updates.

### Exercise 3

If a task leaves a `done == false` query after it becomes done, does `removed` prove it was deleted?

**Answer:** No. It may simply no longer match the query.

### Exercise 4

Should an app keep a private user listener active after that user signs out?

**Answer:** No. Unsubscribe and clear user-scoped state during sign-out/account changes.

### Exercise 5

Can the initial listener snapshot involve local cache?

**Answer:** Yes. Client listeners can use local cache and synchronize with the server, depending on platform/configuration; inspect metadata when freshness matters.

### Exercise 6

Why limit a listener query?

**Answer:** It reduces the live result set and can control initial data, ongoing bandwidth, and read work.

## Solved challenge: live open-task list

**Challenge:** Listen to the signed-in user's incomplete tasks, ordered newest first, render them, show an error if listening fails, and stop listening when the screen closes.

**Solution:**

    import { collection, limit, onSnapshot, orderBy, query, where } from "firebase/firestore";

    const q = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("done", "==", false),
      orderBy("createdAt", "desc"),
      limit(25)
    );

    const unsubscribe = onSnapshot(
      q,
      (snapshot) => {
        renderTasks(snapshot.docs.map((item) => ({ id: item.id, ...item.data() })));
      },
      (error) => {
        console.error(error);
        showTaskError();
      }
    );

    // Call unsubscribe() when this screen is disposed or the user changes.

The query may need a composite index. Rules must permit only the user's tasks. The interface should also represent loading, empty, and pending-write states as appropriate.

## Chapter checklist

- [ ] I choose a listener only when live updates benefit the screen.
- [ ] I handle document and query snapshots correctly.
- [ ] I understand a removed query result may merely stop matching.
- [ ] I unsubscribe on view disposal and account changes.
- [ ] I handle listener errors and monitor read/bandwidth impact.

## References

- [Listen to realtime updates](https://firebase.google.com/docs/firestore/query-data/listen)
