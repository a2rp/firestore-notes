# Chapter 087: Final Review Quiz and Answer Key

This chapter checks the main ideas from the course. Try answering each question before opening the answer. The examples use a fictional study app with users, courses, lessons, and progress records.

## Part A: Core concepts

### 1. What is a Firestore document?

**Answer:** A document is a record made of named fields and values. For example, `courses/course-7` might contain `title: "Web Basics"`, `published: true`, and `createdAt: timestamp`. Documents are stored inside collections.

### 2. When should a related item be a separate document instead of an array field?

**Answer:** Use a separate document when the list can grow, needs independent updates, must be queried or paginated, or many people may update different items at once. A small, fixed set of values can be an array.

### 3. What is the difference between a collection and a document path?

**Answer:** A collection contains documents. A document path names one document. For example, `courses` is a collection; `courses/course-7` is a document path.

### 4. Why are automatic document IDs often a good default for high write rates?

**Answer:** They distribute writes across document key space. Sequential IDs may concentrate nearby writes and cause hotspots. Keep an explicit timestamp field when the app needs chronological ordering.

### 5. What does a query index do?

**Answer:** An index stores an organized view of selected fields so Firestore can locate matching documents efficiently. A query with multiple filters or ordering may require a composite index.

### 6. What is the difference between client security Rules and server authorization?

**Answer:** Firestore Rules protect requests made through client SDKs. Trusted server libraries use server credentials and do not rely on those client Rules in the same way, so server endpoints must authenticate and authorize requests themselves.

### 7. Is hiding a button enough to protect a write?

**Answer:** No. A user can send requests without using the interface. Enforce permissions in Firestore Rules for client access and in trusted server code for server access.

### 8. When should you use a transaction?

**Answer:** Use a transaction when a write depends on the latest value and must preserve an invariant, such as preventing inventory from becoming negative. The transaction may retry, so keep its callback free of external side effects.

### 9. When is a batched write appropriate?

**Answer:** Use a batch when you already know all writes and they should succeed or fail together, without reading current values to decide what to write.

### 10. What does a real-time listener do?

**Answer:** It keeps a client informed as matching data changes. Stop the listener when its screen or owner is no longer active, and handle loading, error, and empty states.

### 11. What should an app remember about offline cached data?

**Answer:** Cached data can be useful but may be old. The interface should communicate pending writes or stale information where it matters. Never treat a value read from a client cache as trusted authorization evidence.

### 12. What is a safe way to paginate a long list?

**Answer:** Order by a stable field, fetch a limited page, and use the last document as the next cursor. Avoid repeatedly skipping a large number of documents with offsets.

### 13. Why does deleting a parent document require care?

**Answer:** Removing a document does not necessarily remove documents in its subcollections or related files in object storage. Design a complete, restartable deletion process that finds and removes dependent data.

### 14. What is TTL useful for?

**Answer:** Time-to-live policies can automatically remove documents after a designated expiration timestamp. TTL cleanup is asynchronous, so an expired document may remain for some time. Enforce access rules based on expiration if immediate inaccessibility is required.

### 15. Name two causes of unexpectedly high cost.

**Answer:** Unbounded reads, broad listeners, repeated polling, duplicated queries, large result sets, and excessive index entries can all raise cost. Measure actual usage and design queries around the screen's needs.

## Part B: Read the code

### 16. What is the risk in this query?

    const snapshot = await getDocs(collection(db, "orders"));

**Answer:** It can read every order in the collection. Add the necessary filters, an order, and a limit; paginate when the user needs more results.

### 17. What is wrong with checking only `request.auth != null` for a private workspace?

**Answer:** It permits any signed-in user unless the path also checks that this authenticated user is a member and has the needed role. Authentication identifies the user; authorization decides what that user may do.

### 18. Why can this transaction be called more than once?

    await runTransaction(db, async (transaction) => {
      const snap = await transaction.get(counterRef);
      transaction.update(counterRef, { count: snap.data().count + 1 });
    });

**Answer:** Firestore may retry a transaction when a concurrent change conflicts with its read. Do not send emails, charge cards, or perform other non-repeatable side effects inside the callback.

### 19. How should an application handle a missing composite index error?

**Answer:** Confirm the query fields and ordering are intentional, add the required index definition to the project's index configuration, deploy it to the intended environment, wait for it to build, and retry the query. Do not silently remove a needed filter merely to avoid the index.

### 20. What should be checked before starting a listener?

**Answer:** Confirm the query is bounded and indexed, decide what should happen on permission or network errors, and tie the listener's lifetime to the screen or component. Stop it during cleanup.

## Part C: Short design questions

### 21. Design a user's course progress record.

**Answer:** A possible path is `users/{uid}/courseProgress/{courseId}` with fields such as `completedLessonIds`, `lastLessonId`, `updatedAt`, and a bounded progress summary. If the completed list can grow greatly or needs querying by lesson, store progress records as separate documents instead of a growing array.

### 22. Model workspace membership with roles.

**Answer:** Store membership under `workspaces/{workspaceId}/members/{uid}`. A membership document can hold `role`, `joinedAt`, and `status`. Use that record for workspace-specific authorization; do not put a single workspace role on the global user profile.

### 23. A product has quantity 3. Two customers each try to buy 2. What should happen?

**Answer:** Use a transaction to read the current quantity and decrement only if at least 2 remain. One transaction succeeds; the other retries and sees insufficient stock. The quantity must never go below zero.

### 24. How would you safely delete a user and their data?

**Answer:** Verify the request and applicable retention requirements. Block new writes or mark the account as deleting. Use a trusted, restartable job to remove owned documents, nested data, and related files in bounded batches. Track progress, handle retries, and verify completion before removing the authentication account where appropriate.

### 25. Which checks should run before a production release?

**Answer:** Run unit and integration tests, Rules tests in the emulator, query and index checks, migration or deletion checks, and a staging smoke test. Confirm project IDs, secrets, Rules, indexes, backups, budget alerts, and rollback procedures. Monitor errors and usage after release.

## Part D: Solved coding challenges

### Challenge 1: Add one lesson safely

**Task:** Write a JavaScript helper that creates a lesson with a title and server timestamp. Assume authentication and authorization are checked by Rules.

**Solution:**

    import { addDoc, collection, serverTimestamp } from "firebase/firestore";

    async function addLesson(db, courseId, title) {
      const cleanTitle = title.trim();
      if (!cleanTitle) throw new Error("A lesson title is required.");

      return addDoc(collection(db, "courses", courseId, "lessons"), {
        title: cleanTitle,
        createdAt: serverTimestamp(),
        updatedAt: serverTimestamp(),
      });
    }

The client validates basic input for a helpful message. Rules must still enforce allowed fields and permissions because client validation can be bypassed.

### Challenge 2: Fetch a bounded page

**Task:** Fetch the first 20 published courses ordered by most recently updated.

**Solution:**

    import {
      collection, getDocs, limit, orderBy, query, where
    } from "firebase/firestore";

    const coursesQuery = query(
      collection(db, "courses"),
      where("published", "==", true),
      orderBy("updatedAt", "desc"),
      limit(20)
    );

    const page = await getDocs(coursesQuery);
    const courses = page.docs.map((item) => ({ id: item.id, ...item.data() }));

This query may need a composite index. Use a cursor based on the last document to load the next page.

## Final self-check

- [ ] I can choose document boundaries based on how data is read and changed.
- [ ] I can distinguish authentication from authorization.
- [ ] I know when to use a batch, transaction, listener, or cursor.
- [ ] I keep queries bounded and understand index requirements.
- [ ] I account for nested data, retention, retries, and offline state.
- [ ] I can test Rules and client behavior in a safe environment.
- [ ] I can explain the cost and production risks of a feature before release.

## References

- [Firestore documentation](https://firebase.google.com/docs/firestore)
