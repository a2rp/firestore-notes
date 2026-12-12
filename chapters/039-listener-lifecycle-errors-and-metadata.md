# Chapter 039: Listener Lifecycle, Errors, and Metadata

## Learning goal

Realtime listeners are long-lived resources. This chapter focuses on their lifecycle, cleanup, error handling, and snapshot metadata such as `fromCache` and `hasPendingWrites`.

## A listener has a start and a stop

Starting `onSnapshot` begins receiving snapshots and returns an unsubscribe function. The listener should live only as long as the screen or feature needs it.

    const unsubscribe = onSnapshot(taskRef, handleSnapshot, handleError);

    // When the view is disposed:
    unsubscribe();

If the app opens the same screen repeatedly without cleanup, it can accidentally keep several listeners active and render duplicate updates. Track ownership of each listener and clean it up in the corresponding lifecycle hook.

## Tie listeners to account and route state

When a user signs out or switches accounts:

1. Unsubscribe from listeners scoped to the old user.
2. Clear sensitive old-user data from view state and caches as appropriate.
3. Start new listeners using the new user's UID and access scope.

Do not rely on a rules error to clean up app state. Also avoid listeners using stale route parameters after a user navigates to a different record.

## Handle errors explicitly

    const unsubscribe = onSnapshot(
      q,
      (snapshot) => showData(snapshot),
      (error) => {
        console.error("Firestore listener error", error);
        showRecoverableError();
      }
    );

Errors may come from permissions, invalid queries, network conditions, or other service failures. After the listener reports an error, it stops delivering normal snapshots. The returned unsubscribe function does not need to be called just to stop an already-failed listener, but calling cleanup remains safe as part of the component lifecycle.

Do not retry endlessly. Classify expected permission failures, show a useful message, and retry only under a clear condition such as a user action or connectivity recovery.

## `fromCache` metadata

Snapshot metadata includes `fromCache`. It indicates whether the snapshot's data is from the local cache rather than guaranteed current server data. A cached result can support a fast or offline experience, but it may be stale.

    const unsubscribe = onSnapshot(q, (snapshot) => {
      if (snapshot.metadata.fromCache) {
        showOfflineOrCachedIndicator();
      }
      render(snapshot.docs);
    });

The exact interaction between cache, server, and persistence depends on platform and configuration. Use the metadata for the intended UX, not as a security check.

## `hasPendingWrites` metadata

Document snapshot metadata can report whether local writes are pending server acknowledgement:

    const unsubscribe = onSnapshot(taskRef, (snapshot) => {
      renderTask(snapshot.data());
      showSaving(snapshot.metadata.hasPendingWrites);
    });

For query snapshots, inspect document metadata when per-document pending state matters. Listener callbacks may also include metadata-only changes if you configure the listener to include metadata changes; otherwise some metadata updates may not trigger callbacks.

If the user only needs to know whether a particular write completed, awaiting the write promise is often simpler. Metadata is useful for a general syncing state across local changes.

## Listener options

Some SDKs let you request metadata changes or cache-only events. These options differ by platform and SDK version. Use the option that matches the screen and verify the current API in your installed SDK. A cache-only listener deliberately does not wait for server results and should not be mistaken for a fresh authoritative read.

## React lifecycle example

Conceptual React pattern:

    useEffect(() => {
      if (!user) return;

      const q = query(
        collection(db, "tasks"),
        where("ownerId", "==", user.uid),
        limit(25)
      );

      const unsubscribe = onSnapshot(q, setTasks, setError);
      return unsubscribe;
    }, [user?.uid]);

When dependencies change, React runs the cleanup before establishing the new listener. Follow your framework's lifecycle rules and avoid capturing stale user values.

## Exercises with answers

### Exercise 1

What function stops a Web SDK listener?

**Answer:** The unsubscribe function returned by `onSnapshot`.

### Exercise 2

What does `fromCache` tell the application?

**Answer:** Whether the snapshot is based on local cache rather than confirmed current server data.

### Exercise 3

What does `hasPendingWrites` indicate?

**Answer:** The snapshot contains local changes not yet acknowledged as committed by the server.

### Exercise 4

Should `fromCache == false` be used as an authorization check?

**Answer:** No. It is freshness/source metadata, not an access-control decision.

### Exercise 5

What should happen to user-specific listeners when the account signs out?

**Answer:** Unsubscribe them and clear old-user data as appropriate before displaying another account's content.

### Exercise 6

Why might a metadata update not invoke a callback by default?

**Answer:** Some listener configurations omit metadata-only changes unless the option to include metadata changes is enabled.

## Solved challenge: show sync and cache state

**Challenge:** Listen to one profile, show the profile data, show “cached” when reading from cache, and show “saving” while local writes are pending. Clean up on screen exit.

**Solution:**

    const unsubscribe = onSnapshot(
      profileRef,
      { includeMetadataChanges: true },
      (snapshot) => {
        if (!snapshot.exists()) {
          showNoProfile();
          return;
        }

        renderProfile(snapshot.data());
        showCachedIndicator(snapshot.metadata.fromCache);
        showSavingIndicator(snapshot.metadata.hasPendingWrites);
      },
      (error) => {
        console.error(error);
        showProfileError();
      }
    );

    // On screen exit or account change:
    unsubscribe();

The overload/options shape should match the installed SDK version. Do not treat cache metadata as a security signal; rules still enforce access.

## Chapter checklist

- [ ] I bind each listener to a clear UI lifecycle.
- [ ] I unsubscribe when routes or users change.
- [ ] I handle errors without endless retry loops.
- [ ] I use `fromCache` and `hasPendingWrites` only for sync UX.
- [ ] I enable metadata events only when the screen needs them.

## References

- [Detach a listener](https://firebase.google.com/docs/firestore/query-data/listen#detach_a_listener)
