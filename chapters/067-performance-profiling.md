# Chapter 067: Performance Profiling

## What you will learn

Profiling means measuring where time and resources go, then changing the part that causes the actual problem. This chapter gives you a repeatable way to investigate slow Firestore operations instead of guessing, changing several things at once, or adding indexes without evidence.

## 1. Define the symptom

“Firestore is slow” is not precise enough to investigate. Start with the user-visible symptom:

- Does the first page load slowly, or do live updates lag?
- Does one query run slowly, or do all database operations?
- Is the problem limited to one location, device, tenant, or time of day?
- Does it happen after a new release or only at higher traffic?
- Is the issue latency, errors, high reads, high write contention, or cost?

Write a measurable statement, such as: “For the task-list endpoint, p95 latency increased from 300 ms to 1.4 s after release 42, while request volume stayed similar.” The exact target is specific to your application; the point is to compare a defined measure over comparable traffic.

## 2. Measure the whole request path

A database call is only one part of an operation. Time may be spent in:

1. The user's network connection.
2. Authentication and token refresh.
3. Application code before the database request.
4. Network round trips to Firestore.
5. Query execution and index lookup.
6. Deserializing documents and rendering the result.

Use application timing or distributed traces to separate these stages. If the backend call takes 100 ms but the page takes 2 seconds, the problem may be client rendering, sequential requests, or a slow service before Firestore.

Where two reads have no dependency, start them concurrently rather than waiting for one before starting the other. This reduces total waiting time without changing the data model.

## 3. Profile a query

For a slow query, record:

- the exact query filters and ordering;
- the number and size of documents returned;
- the number of results the screen actually needs;
- whether pagination is used;
- indexes used and query errors;
- latency from realistic client and server locations;
- reads and index-related costs where available.

Some Firestore server client libraries provide Query Explain for supported polled queries. It can report a plan and execution statistics that help identify inefficient index scans or an unexpectedly large result. Availability and output vary by API and edition, and analysis of one execution is not a substitute for aggregate monitoring or realistic load tests. Streaming queries may not be supported by the same explain tool.

For everyday diagnosis, reduce results, apply a limit, paginate with cursors, fetch only the fields or documents needed where the API supports projection, and avoid offsets for deep pagination. Confirm that a new index actually matches the query rather than assuming every index improves performance.

## 4. Find excessive reads

A query returning 20 documents might still read too much data if the application runs it repeatedly or each screen opens redundant listeners. Profile the workflow, not just one query.

Questions to ask:

- Is the same document fetched multiple times during one screen load?
- Does a listener get attached again on each re-render?
- Is a large collection loaded when only the first page is needed?
- Is the application re-reading data that could be reused safely from a cache?
- Are writes triggering a listener that causes unnecessary additional reads?

The best optimization may be removing a duplicate request rather than building a new index.

## 5. Find slow writes and contention

Writes update the document and any applicable index entries. Many indexes can increase write work. A high update rate to one document can create contention, and sequential IDs or indexed sequential fields can create hotspots under high traffic.

Measure write latency and errors alongside traffic. Check whether the workload concentrates on one document, a narrow ID range, or a monotonically increasing field. Reduce unnecessary indexing, distribute writes when the design permits, and avoid central counters when many workers update the same document. Test the exact workload because safe throughput depends on data shape and request patterns.

## 6. Control document and response size

Large documents increase transfer, parsing, and rendering time. If a screen needs a title and status, it should not have to download a huge history map or embedded content field. Consider separating data with different size or access patterns into different documents.

Keep result sets bounded. For a feed, request a page, render it, and fetch the next page when needed. A limit reduces response size, but it does not automatically solve a poor data model or a hotspot.

## 7. Build a controlled profiling test

To compare two implementations fairly:

1. Use the same dataset and query shape.
2. Run from the same or representative regions.
3. Keep client version, authentication, and network conditions as similar as possible.
4. Warm up the system if the measurement needs it, then collect multiple samples.
5. Record p50, p95, error rate, reads, writes, and cost-relevant operations.
6. Change one important factor at a time.
7. Repeat under realistic concurrent load before declaring a production win.

One fast run is not proof. Network variation and caches can make a single result misleading.

## 8. Example investigation

The “recent tasks” page loads slowly. Profiling reveals that the page performs three sequential reads: profile, workspace, and task page. The profile and workspace reads are independent, so they can start together. The task query is limited to 25 documents and ordered by `updatedAt`. A trace shows that the query takes 120 ms, but the sequential wait makes the initial data load 500 ms. Moving independent reads into parallel work reduces the total wait without changing the query or adding an index.

Later, under load, the same page sees high read counts. Logs show the task listener is registered on every component render and old listeners are not removed. Fixing listener lifecycle addresses the read growth. This demonstrates why profiling should separate latency from operation volume and examine the application workflow.

## Exercises with answers

### Exercise 1

Why should you write down a measurable symptom before profiling?

**Answer:** It defines what “slow” means, narrows the investigation, and gives you a baseline for checking whether a change helped.

### Exercise 2

An API trace shows Firestore takes 80 ms but total endpoint time is 1.8 seconds. Should you start by adding an index?

**Answer:** No. Investigate the other time in the request path first, such as sequential work, authentication, external calls, serialization, or application processing.

### Exercise 3

What can Query Explain help you understand?

**Answer:** For supported query APIs, it can reveal the query plan and execution statistics, helping identify inefficient scans or unexpected work. It does not replace aggregate monitoring or load testing.

### Exercise 4

Why might a page have high reads even when each individual query returns few documents?

**Answer:** It may repeat the query, attach duplicate listeners, fetch several pages unnecessarily, or re-read data in multiple components.

### Exercise 5

What metrics should you compare when testing a query optimization?

**Answer:** Compare latency percentiles, error rate, result count and size, reads or index work when available, and behavior under representative concurrency and locations.

### Exercise 6

Why is one latency measurement not enough to declare a performance improvement?

**Answer:** A single sample can be affected by network variation, caching, warm-up, or temporary load. Repeat measurements under consistent and representative conditions.

## Solved profiling challenge

**Challenge:** A live activity feed shows high read usage and occasional slow loads. Create a profiling plan before changing its data model.

**Solution:** Instrument the feed load with a request or screen correlation ID. Record end-to-end latency, Firestore query latency, result count, result size, read count, listener count, and errors. Confirm that the query has a page limit and cursor pagination. Inspect component lifecycle to ensure there is one listener per intended feed and that it is removed when the screen closes. Compare p50 and p95 from representative user regions. Use Query Explain if the query type and client library support it, and inspect index scans. Test one change at a time: remove duplicate subscriptions, reduce unnecessary fields or documents, then evaluate index changes only if the query plan shows a need. Run a load test with realistic activity volume, and compare latency, reads, and listener count before and after.

## Chapter checklist

- [ ] I define a measurable symptom and baseline before optimizing.
- [ ] I measure the whole request path, not only database latency.
- [ ] I inspect query result size, repeated reads, listeners, indexes, and write concentration.
- [ ] I use Query Explain only where the query API supports it.
- [ ] I compare repeated measurements under realistic conditions.
- [ ] I change one important factor at a time and verify user impact.

## References

- [Firestore performance](https://firebase.google.com/docs/firestore/best-practices)
