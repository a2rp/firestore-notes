# Chapter 029: Order, Limit, and Select Results

## Learning goal

You will sort query results, bound the number of documents, and understand what “select fields” means across Firestore SDKs. Examples use the modular Web SDK for ordering and limits.

## Order results

Without an explicit order, do not rely on an order that matters to your application. Use `orderBy` with a field and direction:

    import { collection, orderBy, query } from "firebase/firestore";

    const newestTasksQuery = query(
      collection(db, "tasks"),
      orderBy("createdAt", "desc")
    );

Use `"asc"` for ascending or `"desc"` for descending. You can add secondary ordering to break ties:

    query(
      collection(db, "tasks"),
      orderBy("priority", "desc"),
      orderBy("createdAt", "asc")
    );

The database may need a composite index for combined filters and orderings. A stable tie-breaker can be useful for predictable pagination; document ID can be part of a cursor strategy where supported.

An `orderBy` clause also requires the ordered field to exist in the returned documents. If some documents lack `createdAt`, they may not appear in that ordered query. Give required sort fields a consistent value during creation.

## Limit the result count

Use `limit` to bound a query:

    import { collection, limit, orderBy, query } from "firebase/firestore";

    const recentTasksQuery = query(
      collection(db, "tasks"),
      orderBy("createdAt", "desc"),
      limit(20)
    );

This is a maximum count, not a promise that exactly 20 documents exist. If fewer match, fewer return. A limit is a useful first step for feeds, search results, dashboards, and mobile lists.

## Filter, sort, and limit together

    import { collection, limit, orderBy, query, where } from "firebase/firestore";

    const myRecentTasksQuery = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      orderBy("createdAt", "desc"),
      limit(20)
    );

The filter chooses the owner, the order chooses newest first, and the limit bounds this page. Index requirements depend on the combination; save the required index definition for deployment.

## Page through more results

A limited first page is not the entire result set. Use a cursor based on the last document from the previous page for the next page. Cursor pagination is the focus of a later chapter. Avoid loading every matching document just to show a “load more” button.

## What does “select fields” mean?

In database terminology, projection means asking the database to return only selected fields. This can reduce payload in APIs or server libraries that support field masks/projections. Support and semantics differ across Firestore editions and SDKs.

For common mobile and Web client SDK query examples, assume a query snapshot contains the matching document data and metadata; do not assume you can add a SQL-style `select("title", "createdAt")` to every SDK query. Verify your exact SDK and database-mode capabilities. If client screens repeatedly need a small subset, you can model a compact summary document or create an appropriate read model.

Even when you retrieve a full document, the UI can select which fields it renders:

    const task = snapshot.data();
    renderTaskRow({ title: task.title, done: task.done });

This is application-level selection; it is not necessarily a reduction in database response bytes.

## Example: top-scoring students

    const topStudentsQuery = query(
      collection(db, "students"),
      orderBy("score", "desc"),
      limit(10)
    );

To show the top ten students, ensure every eligible record has a numeric score. If ties need deterministic ordering, add a second field such as `studentId` or `createdAt` and design the cursor accordingly.

## Exercises with answers

### Exercise 1

How do you sort tasks by `createdAt` newest first?

**Answer:** Add `orderBy("createdAt", "desc")` to the query.

### Exercise 2

If a query uses `limit(20)` but only 7 documents match, how many can it return?

**Answer:** Seven. `limit` sets a maximum, not a minimum.

### Exercise 3

What happens to a document missing the field used by `orderBy`?

**Answer:** It is not included in that ordered result set. Ensure the field exists for documents that should appear.

### Exercise 4

Can you assume every Firestore SDK has the same projection/select feature?

**Answer:** No. Projection support and behavior vary by SDK and mode; verify the exact API.

### Exercise 5

Does rendering only `title` and `done` after retrieving a full snapshot prove that only those fields crossed the network?

**Answer:** No. The application is selecting which fields to display; the database may still have returned the document's full data.

### Exercise 6

Why should a large activity feed use both a limit and pagination?

**Answer:** The limit bounds each request, while pagination lets users request additional results incrementally.

## Solved challenge: newest public announcements

**Challenge:** Load at most 5 public announcements, newest first, and render only title and created time in each row.

**Solution:**

    import { collection, getDocs, limit, orderBy, query, where } from "firebase/firestore";

    const announcementsQuery = query(
      collection(db, "announcements"),
      where("isPublic", "==", true),
      orderBy("createdAt", "desc"),
      limit(5)
    );

    const snapshot = await getDocs(announcementsQuery);
    const rows = snapshot.docs.map((item) => {
      const data = item.data();
      return { title: data.title, createdAt: data.createdAt };
    });

`rows` contains only fields used by the UI, but the query may have retrieved the complete documents. A composite index may be needed. Rules must permit the public results and every public document should have `createdAt`.

## Chapter checklist

- [ ] I use explicit ordering and correct sort direction.
- [ ] I understand ordered fields must exist on returned documents.
- [ ] I use limits to bound result pages.
- [ ] I distinguish UI-level field selection from database projection.
- [ ] I verify projection support for the exact SDK and database mode.

## References

- [Order and limit data](https://firebase.google.com/docs/firestore/query-data/order-limit-data)
