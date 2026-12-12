# Chapter 034: Aggregation Queries

## Learning goal

Aggregation queries calculate summary values such as a count, sum, or average without downloading every matching document to the client. You will learn the basic API, its limits, and when a maintained counter is a better choice.

## Why aggregate on the server?

Suppose a dashboard needs the number of open tasks. Downloading every task just to count them transfers unnecessary document data and makes the client do work. An aggregation query can return a summary result:

    matching task documents -> count: 24

The database calculates the result and sends the aggregate value rather than the full matching documents.

## Count a collection or filtered query

With the modular Web SDK, a count can be requested from a collection or query:

    import { collection, getCountFromServer, query, where } from "firebase/firestore";

    const openTasksQuery = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("done", "==", false)
    );

    const countSnapshot = await getCountFromServer(openTasksQuery);
    const openTaskCount = countSnapshot.data().count;

The aggregation respects the query's filters and limit. It runs against the server; it is not a live listener result from the local cache.

## Sum and average values

Where supported by your installed SDK and Firestore mode, aggregate numeric fields with `sum` and `average`:

    import { average, getAggregateFromServer, sum } from "firebase/firestore";

    const result = await getAggregateFromServer(
      collection(db, "orders"),
      {
        revenueCents: sum("totalCents"),
        averageCents: average("totalCents")
      }
    );

    console.log(result.data().revenueCents);
    console.log(result.data().averageCents);

Exact availability depends on SDK version and database mode, so verify the API used by your project. Sum and average operate on numeric field values; nonnumeric or missing values do not contribute to those calculations.

## Combine multiple aggregations

You can request multiple aggregate values over one query, such as count and total amount. Combined aggregation behavior may require documents to contain all fields involved, and index requirements can apply. Confirm how missing fields affect results and use consistent data shapes.

## Aggregations still have work and cost

The client receives only the summary, but the server still scans relevant index entries. Aggregation queries scale with the number of matching index entries; they are not automatically constant-time for an enormous dataset. Pricing is based on index entries read, according to current billing rules.

Use selective filters and indexes. For frequent dashboard totals at very high scale, a maintained counter or materialized summary may provide faster reads, but you must keep it correct under concurrent updates and retries.

## No realtime listener or local offline result

Read-time aggregation queries are direct server operations and do not provide a live listener or offline aggregation from local cache. If the UI needs a continuously updated total, options include listening to a bounded set of documents and calculating locally, or maintaining a summary document that changes with writes. Choose based on scale and correctness requirements.

## Rules apply to the aggregate query

Security rules for aggregation queries follow the access logic of document queries. If a user can only read their own tasks, the aggregation query must be constrained to the user's tasks and the rules must permit that query. An aggregate count must not reveal information the user could not otherwise access.

## Count versus maintained counter

Use read-time count when the query is occasional and the matching result size is manageable. Use a maintained counter when the value is needed frequently, the query would scan too many entries, or the product needs a quickly available dashboard summary. Counters require reliable write logic, idempotency, and sometimes sharding to avoid hotspots.

## Exercises with answers

### Exercise 1

Why use an aggregation query to count open tasks rather than downloading every task?

**Answer:** The server returns the count without transferring all task documents, reducing payload and client work.

### Exercise 2

What does `getCountFromServer(query)` return conceptually?

**Answer:** A snapshot whose data contains the count of documents matched by the query.

### Exercise 3

Does a read-time aggregation automatically update in realtime in the UI?

**Answer:** No. It is a server aggregation request, not a realtime listener.

### Exercise 4

Do aggregation queries perform no database work because the client receives one number?

**Answer:** No. The backend reads index entries to calculate the result, and cost/latency depends on the query and matching entries.

### Exercise 5

When might a maintained counter be preferable?

**Answer:** When totals are requested frequently over very large datasets and a reliable write-time summary can serve the value efficiently.

### Exercise 6

Can an aggregate query reveal a count of documents the user is not permitted to read?

**Answer:** It should not; security rules apply to the query. Shape the aggregate query to satisfy the user's access constraints.

## Solved challenge: count a user's incomplete tasks

**Challenge:** Use an aggregation query to count tasks where the owner is the current user and `done` is false.

**Solution:**

    import { collection, getCountFromServer, query, where } from "firebase/firestore";

    const q = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("done", "==", false)
    );

    const snapshot = await getCountFromServer(q);
    const count = snapshot.data().count;
    renderOpenTaskCount(count);

Handle network and permission errors. The combined query may need an index. Rules must permit only the current user's task query. If this value must update live, use a listener or a maintained summary instead of expecting the aggregation result to change automatically.

## Chapter checklist

- [ ] I can count filtered results without downloading every matching document.
- [ ] I know sum/average are for numeric values and depend on SDK/mode support.
- [ ] I understand aggregation still scans index entries and has cost/latency.
- [ ] I know read-time aggregation is not an offline realtime listener.
- [ ] I choose between read-time aggregate and maintained summary based on workload.

## References

- [Aggregation queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries)
