# Chapter 021: Get Documents

## Learning goal

You will read a single known document and a collection query using the modular Firebase Web SDK. You will learn to check existence, handle empty results, and avoid assuming a snapshot is always current.

## A read returns a snapshot

Firestore SDKs return a snapshot object that describes the document at the time of the read. A snapshot is not the same thing as the raw data. Check existence before accessing fields, then use its data method.

## Read one document

Use `doc` to create a reference and `getDoc` to read it:

    import { doc, getDoc } from "firebase/firestore";

    const userRef = doc(db, "users", "user-7");
    const userSnapshot = await getDoc(userRef);

    if (userSnapshot.exists()) {
      const userData = userSnapshot.data();
      console.log(userData.displayName);
    } else {
      console.log("No profile exists at this path.");
    }

The document may be missing or the caller may not have permission. Handle both expected absence and errors appropriately; a permission failure is not the same as “not found.”

## Read a collection query

Use `collection` and `getDocs` for a one-time query:

    import { collection, getDocs, limit, orderBy, query } from "firebase/firestore";

    const tasksQuery = query(
      collection(db, "tasks"),
      orderBy("createdAt", "desc"),
      limit(20)
    );

    const tasksSnapshot = await getDocs(tasksQuery);

    tasksSnapshot.forEach((taskSnapshot) => {
      console.log(taskSnapshot.id, taskSnapshot.data().title);
    });

If the query matches no documents, `forEach` runs zero times. You can also inspect `tasksSnapshot.empty` and `tasksSnapshot.size` to render an empty state or result count.

## Use the document ID with the data

The ID is available as `snapshot.id`, even if you did not store an `id` field in the document:

    const rows = tasksSnapshot.docs.map((taskSnapshot) => ({
      id: taskSnapshot.id,
      ...taskSnapshot.data()
    }));

If you also store an `id` field, ensure it matches the actual path. Prefer the snapshot's ID as the authoritative location identifier.

## Handle errors and loading states

Reads are asynchronous. While waiting, show a loading state; if the operation fails, show a useful error and record details for debugging:

    try {
      const snapshot = await getDoc(userRef);
      if (!snapshot.exists()) {
        showEmptyProfileMessage();
      } else {
        renderProfile(snapshot.data());
      }
    } catch (error) {
      console.error("Could not load profile", error);
      showMessage("The profile could not be loaded. Please try again.");
    }

Do not display raw internal error details to end users if those details reveal sensitive information.

## One-time read versus realtime listener

`getDoc` and `getDocs` perform one-time reads. If the data changes later, the returned snapshot does not automatically update. Use listeners such as `onSnapshot` when the interface needs ongoing updates, and unsubscribe when the view no longer needs them. Listeners have their own read and lifecycle implications.

## Freshness and offline behavior

Client SDKs can use local cache and queued writes depending on platform and configuration. A successful UI render from local data does not always mean the server has just confirmed it. For sensitive flows, communicate pending/sync state and use the SDK's metadata or server-read options where appropriate. Exact cache behavior varies by platform and setup.

## Query shape and security

Security rules do not filter a broad query's results. If rules allow a user to read only documents where `ownerId` matches their UID, issue a query constrained to that owner rather than asking for every document and expecting the server to remove unauthorized results.

For example, query `where("ownerId", "==", currentUser.uid)` and verify that the rules permit exactly that query pattern. Add required indexes if the combination of filters and ordering needs one.

## Common mistakes

- Calling `.data()` without checking whether a document exists.
- Treating an empty query result as an error.
- Forgetting that a one-time snapshot does not update itself.
- Reading an entire collection when the page needs only a small first page.
- Assuming a client-side filter makes an unauthorized query safe.
- Losing the document ID when converting snapshots to plain objects.

## Exercises with answers

### Exercise 1

What should you check before reading the data of a document snapshot?

**Answer:** Check `snapshot.exists()` to confirm the document exists.

### Exercise 2

What does `getDocs` return when no documents match?

**Answer:** A valid query snapshot with zero documents; inspect `empty` or `size` and show an empty state.

### Exercise 3

Does `getDoc` update automatically after another user changes the document?

**Answer:** No. It is a one-time read. Use a listener for ongoing updates.

### Exercise 4

Where can you get a document's ID if it is not stored as a field?

**Answer:** From `snapshot.id` (or the platform SDK's equivalent document ID property).

### Exercise 5

If rules require `ownerId` to equal the signed-in UID, should the app query every task then filter locally?

**Answer:** No. Query only tasks for that owner and make sure the query constraints satisfy the rules.

### Exercise 6

Why should a mobile screen limit and paginate a large collection query?

**Answer:** To bound data transfer and reads, improve response time, and load more only when needed.

## Solved challenge: load a user's latest tasks

**Challenge:** Write a one-time Web SDK query for the current user's 10 newest tasks, ordered by `createdAt`. Return an array with each document ID and its data.

**Solution:**

    import { collection, getDocs, limit, orderBy, query, where } from "firebase/firestore";

    async function loadLatestTasks(db, user) {
      const tasksQuery = query(
        collection(db, "tasks"),
        where("ownerId", "==", user.uid),
        orderBy("createdAt", "desc"),
        limit(10)
      );

      const snapshot = await getDocs(tasksQuery);
      return snapshot.docs.map((taskSnapshot) => ({
        id: taskSnapshot.id,
        ...taskSnapshot.data()
      }));
    }

    try {
      const tasks = await loadLatestTasks(db, currentUser);
      renderTasks(tasks);
    } catch (error) {
      showTaskLoadError();
      console.error(error);
    }

The combined filter and ordering may require a composite index. Security rules must permit only the caller's own tasks. Add an empty-state message when the returned array has length zero.

## Chapter checklist

- [ ] I can read one document and a query result.
- [ ] I check existence and handle empty results separately from errors.
- [ ] I preserve document IDs when mapping results into UI data.
- [ ] I know one-time reads do not keep the screen synchronized.
- [ ] I constrain queries to match the security rules and screen needs.

## References

- [Get data from Cloud Firestore](https://firebase.google.com/docs/firestore/query-data/get-data)
