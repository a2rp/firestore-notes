# Chapter 033: Pagination with Cursors

## Learning goal

Pagination loads a large result set in smaller pages. Firestore cursors such as `startAfter` mark where the next query should continue. This chapter shows document-snapshot pagination and explains why offsets are usually not the best choice.

## Why paginate?

A screen showing 20 recent messages should not download 20,000 messages just because they exist. Pagination improves startup time, controls request size, and lets users request older results when they need them.

Each page should use the same filters and ordering. The cursor marks the boundary after the last item returned on the previous page.

## First page with a limit

    import { collection, getDocs, limit, orderBy, query } from "firebase/firestore";

    const pageSize = 20;
    const firstPageQuery = query(
      collection(db, "messages"),
      orderBy("createdAt", "desc"),
      limit(pageSize)
    );

    const firstPage = await getDocs(firstPageQuery);
    const lastVisible = firstPage.docs[firstPage.docs.length - 1];

`lastVisible` is the cursor document for the next page. If the first page is empty, there is no last document and no next page.

## Load the next page

    import { startAfter } from "firebase/firestore";

    const nextPageQuery = query(
      collection(db, "messages"),
      orderBy("createdAt", "desc"),
      startAfter(lastVisible),
      limit(pageSize)
    );

    const nextPage = await getDocs(nextPageQuery);

When combining filters with pagination, repeat the same filter constraints on every page query. The cursor is interpreted relative to the query's ordering.

## Why use a document snapshot cursor?

Passing the last document snapshot gives Firestore the ordered field values needed for the boundary. If you instead pass only a field value, documents with duplicate values may be skipped or repeated unless you include enough cursor fields to uniquely identify the position.

For example, if many messages have the same `createdAt`, using only that timestamp can make page boundaries ambiguous. A snapshot cursor is often the simpler and safer option.

## Stable ordering

Choose an ordering that gives a predictable sequence. If the primary sort field can tie, add a stable second ordering field where the SDK and query support it. The cursor must contain values for all ordered fields. Fields used in orderBy should exist on every document expected in the results.

New documents inserted while a user pages can change which records appear on later pages. This is normal for a live dataset. If the product needs a fixed historical view, use a cutoff timestamp or another snapshot boundary in the query design.

## Store cursors in application state

Keep the last visible snapshot for each page request. Do not serialize a snapshot as ordinary JSON and expect it to remain a valid cursor across reloads. If the app needs to resume after navigation or restart, store the ordered field values and document path needed to reconstruct a cursor, or simply restart pagination from page one.

Reset pagination when filters or sort order change. A cursor from “open tasks” is not valid for a new “completed tasks” query.

## Offset versus cursor

Offsets skip a number of results, but the database may still need to process skipped records and charge for them according to the operation. Cursors identify a location in the ordered results and are generally a better fit for page-by-page navigation. Use the feature documented for your SDK and avoid deep offsets unless there is a clear reason.

## Detecting the final page

If a page contains fewer documents than `pageSize`, there are likely no more results at that moment. An empty next page is also a definitive signal. For exact UI state, fetch pages normally and use the returned count; do not assume every page is full.

## Example: paginated owned tasks

    const q = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      orderBy("createdAt", "desc"),
      startAfter(lastTaskSnapshot),
      limit(25)
    );

The first page omits `startAfter`; later pages include the last snapshot from the previous page. Reset the cursor when the owner or filters change, and make sure rules allow the exact owner-constrained query.

## Exercises with answers

### Exercise 1

What does `startAfter(lastSnapshot)` do?

**Answer:** It starts the query after that document's position in the query's ordering, excluding the cursor document.

### Exercise 2

What should the app use as the next-page cursor?

**Answer:** The last document snapshot from the current page, if the page is not empty.

### Exercise 3

Why can a cursor made from only a non-unique timestamp be ambiguous?

**Answer:** Several documents may have the same timestamp, so the boundary may not uniquely identify which document comes next.

### Exercise 4

What should happen to pagination state when the user changes filters?

**Answer:** Reset the cursor and begin at the first page, because the old cursor belongs to a different query ordering/result set.

### Exercise 5

Why are cursors usually preferable to deep offsets?

**Answer:** Cursors define a position in the ordered result set; offsets can require processing skipped results and are less efficient for deep pages.

### Exercise 6

How can the app infer that there may be no more pages?

**Answer:** If the returned page has fewer than the requested page size, there are likely no more results; an empty page confirms none at that moment.

## Solved challenge: load a feed in pages

**Challenge:** Load the newest 15 feed entries for one user, then load the next page after the user clicks “Older.”

**Solution:**

    import { collection, getDocs, limit, orderBy, query, startAfter, where } from "firebase/firestore";

    const pageSize = 15;

    async function loadFirstFeedPage(db, userId) {
      const q = query(
        collection(db, "feedEntries"),
        where("userId", "==", userId),
        orderBy("createdAt", "desc"),
        limit(pageSize)
      );
      return getDocs(q);
    }

    async function loadNextFeedPage(db, userId, lastSnapshot) {
      const q = query(
        collection(db, "feedEntries"),
        where("userId", "==", userId),
        orderBy("createdAt", "desc"),
        startAfter(lastSnapshot),
        limit(pageSize)
      );
      return getDocs(q);
    }

After each page, store its final document snapshot as the next cursor. If a page is empty or shorter than 15, disable the older-results control as appropriate. Reset the cursor when user or filters change. Add the required index and rules for the owner-constrained query.

## Chapter checklist

- [ ] I limit every page to a reasonable size.
- [ ] I use the last document snapshot as the next cursor.
- [ ] I keep ordering and filters identical across pages.
- [ ] I reset pagination when the query changes.
- [ ] I account for new records arriving while the user browses.

## References

- [Paginate query results](https://firebase.google.com/docs/firestore/query-data/query-cursors)
