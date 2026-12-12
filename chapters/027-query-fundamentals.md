# Chapter 027: Query Fundamentals

## Learning goal

Firestore queries select documents from a collection or collection group using filters, ordering, and limits. This chapter teaches a repeatable way to think about query shape before writing SDK code.

## A query has a source and constraints

A basic query answers: “Which documents should I return?” It starts with a collection (or collection group), may filter by field values, can specify sort order, and should often limit the number of results.

Example request in plain language:

    From tasks, return this user's incomplete tasks,
    newest first, with at most 20 results.

Possible modular Web SDK shape:

    import { collection, limit, orderBy, query, where } from "firebase/firestore";

    const tasksQuery = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("done", "==", false),
      orderBy("createdAt", "desc"),
      limit(20)
    );

Read the query with `getDocs` for a one-time result, or `onSnapshot` for ongoing updates.

## Queries are built from indexed fields

Firestore queries are served by indexes. Simple queries may work with automatically maintained single-field indexes. Some combinations require a composite index. If the SDK reports a missing-index error, review the requested fields and ordering, create the intended index, and include the index configuration in deployment workflow.

Do not add every possible index without a reason. Indexes consume storage and make writes do more work. Exempt large fields from indexing when they never need to be queried, where supported and appropriate.

## Filter, order, and limit

Filters select matching documents:

    where("status", "==", "open")
    where("score", ">=", 80)

Ordering sorts the returned results:

    orderBy("createdAt", "desc")

Limit bounds the result count:

    limit(20)

Use field types consistently. A string status and a Boolean status do not represent the same query value. An ordered query also has behavior around documents missing the ordered field; ensure required sort fields exist for every expected result.

## Query results are not relational joins

A query returns documents in its source collection. It does not automatically fetch referenced user profiles or parent documents. If the UI needs related information, perform additional reads or maintain an intentional denormalized read model.

## Security rules and query shape

Rules evaluate whether the query's possible results are allowed; they do not remove unauthorized documents from a broad result. If a user's access is limited to documents with `ownerId` matching their UID, constrain the query with that owner ID. Test both the rules and the exact query in the emulator.

## Plan a query from a screen

For each list screen, write down:

    collection or collection group:
    filters:
    sort field and direction:
    maximum first-page size:
    cursor for next page:
    security rule conditions:
    expected composite index:
    fields the screen actually displays:

This gives you an implementation and a test plan. It also helps estimate reads and index requirements before the screen is built.

## One-time query versus listener

`getDocs(query)` reads a result once. A listener initially returns matching documents and then updates as the result changes. Listeners can keep connections active and incur reads as documents enter, change within, or leave the result. Use listeners where live updates improve the experience and unsubscribe when no longer needed.

## Exercises with answers

### Exercise 1

What four common building blocks can shape a query?

**Answer:** A collection or collection-group source, filters, ordering, and a result limit (pagination adds cursors for later pages).

### Exercise 2

Does a Firestore query automatically join a `users` document referenced by each task?

**Answer:** No. Related documents need separate reads or a deliberate denormalized model.

### Exercise 3

What should you do if the SDK reports that a composite index is missing?

**Answer:** Review the query's intended fields, create the needed index, and manage/deploy its configuration consistently.

### Exercise 4

Will security rules remove unauthorized documents from an otherwise broad query?

**Answer:** No. The query must be constrained so all possible results satisfy the rules.

### Exercise 5

Why include `limit(20)` on a large activity feed query?

**Answer:** It bounds the initial result, improves responsiveness, and provides a basis for cursor pagination.

### Exercise 6

What should you verify about an `orderBy("createdAt")` field?

**Answer:** Documents expected in the result should have a consistently typed `createdAt` field; ordering behavior and missing fields should match the data design.

## Solved challenge: query open assignments

**Challenge:** A student should see their open assignments, due soonest first, limited to 15. Assume each record stores `studentId`, `status`, and `dueAt`.

**Solution:**

    import { collection, limit, orderBy, query, where } from "firebase/firestore";

    const assignmentsQuery = query(
      collection(db, "assignments"),
      where("studentId", "==", currentUser.uid),
      where("status", "==", "open"),
      orderBy("dueAt", "asc"),
      limit(15)
    );

Use `getDocs` or `onSnapshot` based on whether the screen needs live changes. Rules should verify the student identity, and the query may need a composite index. Add a cursor using the final document when the student requests older results.

## Chapter checklist

- [ ] I describe query needs in terms of source, filters, ordering, and page size.
- [ ] I understand indexes support queries and affect storage/write work.
- [ ] I do not expect joins from document references.
- [ ] I constrain queries to satisfy security rules.
- [ ] I choose intentionally between a one-time read and a listener.

## References

- [Query data](https://firebase.google.com/docs/firestore/query-data/queries)
