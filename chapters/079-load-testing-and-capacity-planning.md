# Chapter 079: Load Testing and Capacity Planning

## What you will learn

This chapter explains how to estimate workload, design a safe load test, ramp traffic gradually, and interpret results. Load testing helps answer whether a Firestore-backed application can meet its user and latency goals under realistic traffic.

## 1. Capacity planning starts with a workload model

“We expect many users” is not a workload. Describe what users and background jobs actually do:

- reads, writes, deletes, and query shapes per user journey;
- documents returned and average document size;
- listener count and update frequency;
- concurrent users and burst patterns;
- shared documents or sequential fields;
- region of clients and backend services;
- retries, scheduled jobs, and batch imports.

For example, 5,000 users who each read one small document per hour create a different workload from 500 users who each open a live dashboard with several listeners and write to the same counter.

## 2. Define success criteria

Set measurable goals before the test. Examples:

- p95 task-list response time below the product target;
- write success rate above the agreed target;
- no sustained contention errors;
- listener updates visible within an acceptable interval;
- cost per active user within the budget model.

The actual values depend on the product. Include both latency and correctness. A test that responds quickly but loses inventory updates is a failure.

## 3. Use a safe test environment

Run most load tests against a dedicated staging project or a controlled test database. Use synthetic data and protect live customers from generated test traffic. Verify the active project, region, indexes, rules, and database edition before the test.

If production testing is necessary, schedule and approve it, cap the workload, use a clear test identity and data namespace, and define an abort condition. Avoid load scripts that can delete or overwrite real user records.

## 4. Build realistic data and request patterns

The test dataset should resemble expected production size and distribution. Include popular and rarely used records, real query filters, indexes, and document sizes. If every test user writes to one product document, that test will create a hotspot that may not match normal usage—or it may reveal exactly the shared-resource bottleneck you need to address.

Test different scenarios:

1. Normal steady traffic.
2. Peak traffic after a notification or campaign.
3. A user journey with active listeners.
4. Many concurrent writes to a shared document.
5. A migration or import that creates many records.
6. A region or service dependency becoming slow.

Use a script that sends the same kinds of requests the application sends, rather than generating arbitrary database calls that no real user would make.

## 5. Ramp traffic gradually

Firestore automatically distributes load, but new key ranges and collections need time to adapt. A sudden large traffic jump can produce elevated latency or errors before load-based splitting catches up.

The current Firestore best-practice guidance describes a gradual ramp for new collections, commonly called the “500/50/5” approach: begin around 500 operations per second and increase by up to 50% every five minutes, while distributing operations across the key range. Treat this as a recommended ramp pattern from current guidance, not a guarantee of capacity or a universal safe limit for a single document, index, database edition, or workload. Recheck current official guidance and your own measurements before applying it.

During a ramp, pause or roll back if latency, error rates, or contention cross the predefined abort threshold. Do not continue increasing traffic simply because the script can send more requests.

## 6. Measure the right things

Collect:

- request rate and concurrent users;
- p50, p95, and p99 latency;
- success, timeout, quota, permission, and contention errors;
- document operations and query result counts;
- active connections and snapshot listeners;
- CPU and memory for your own backend workers;
- cost-relevant usage and data transfer;
- hotspot indicators by document and index key range.

Add request IDs and test run labels so you can separate test traffic from other usage. Compare the generated workload to the configured rate; the client load generator itself can be the bottleneck.

## 7. Avoid misleading tests

Common test mistakes include:

- using an empty database when production has millions of documents;
- testing only one query shape;
- generating perfectly uniform data when real traffic is skewed;
- sending a burst instantly instead of ramping;
- testing from a region unlike the actual user or backend region;
- ignoring listeners and reconnect behavior;
- counting only successful responses and hiding errors;
- using one load-generator machine that saturates before Firestore;
- assuming emulator results predict production capacity.

Repeat the test with realistic distributions and enough duration to observe warm-up, steady state, and recovery.

## 8. Analyze and improve

If latency rises while one document receives most writes, redesign that shared resource or use a distributed pattern. If a sequential timestamp index is hot, inspect whether it is needed and whether the data model can distribute writes. If reads rise unexpectedly, inspect repeated queries, listener lifecycles, and result size. If the database remains healthy but the API slows, profile application compute and network hops.

Change one major design factor at a time and rerun the same scenario. Record the result and configuration so another engineer can reproduce it.

## 9. Capacity is not just peak operations per second

Capacity planning also includes headroom, regional failure behavior, scheduled jobs, index builds, backup and export windows, and cost. A system that survives a short peak but exceeds its monthly budget is not ready. A system that performs well in one region but has unacceptable latency for most users also needs a design decision.

Revisit the model after major product changes, user growth, a new listener-heavy feature, or a database migration. Capacity assumptions become stale as the product evolves.

## Exercises with answers

### Exercise 1

Why is “5,000 users” not enough information to define a load test?

**Answer:** Users may perform very different numbers and types of operations. You need their read/write/query patterns, concurrency, document sizes, listeners, regions, and hotspots.

### Exercise 2

What does p95 latency tell you?

**Answer:** It is the latency at or below which 95% of measured requests complete, helping expose slow-tail experiences hidden by averages.

### Exercise 3

Why should traffic to a new collection be increased gradually?

**Answer:** Load-based splitting takes time to adapt. A sudden burst can create high latency or errors before the service distributes the work.

### Exercise 4

Does the 500/50/5 ramp pattern guarantee a particular write rate for one document?

**Answer:** No. It is a gradual ramp recommendation for new collections/key ranges, not a universal per-document capacity guarantee. Workload-specific testing is still required.

### Exercise 5

Why should load tests use realistic data distribution?

**Answer:** Uniform synthetic data may hide hot documents or skewed indexes that occur when real users concentrate on popular records.

### Exercise 6

What should be an abort condition in a load test?

**Answer:** A predefined threshold such as sustained p95 latency above target, a rising error or contention rate, unexpected cost, or impact on non-test traffic.

## Solved load-test challenge

**Challenge:** A new activity-feed feature will use Firestore listeners. Design a staged load test that checks performance and cost without risking production.

**Solution:** Create a dedicated staging project with the intended database location, rules, indexes, and realistic synthetic feed data. Model users opening a bounded recent page, keeping a listener active, receiving new events, navigating away, and reconnecting. Start at low traffic, then ramp gradually while checking current Firestore guidance for new key ranges. Measure p50/p95/p99 latency, initial read count, update reads, listener counts, errors, data transfer, and estimated cost. Verify listener cleanup when users leave. Use skewed data with a popular workspace to test hot-feed behavior. Define abort thresholds before starting. After changing query scope, page size, or fanout strategy, repeat the same test and compare results. Do not point the generator at production unless a separately approved, bounded production test is necessary.

## Chapter checklist

- [ ] I model real user and background-job behavior before testing.
- [ ] I define latency, correctness, error, and cost goals in advance.
- [ ] I use synthetic data and a safe staging environment.
- [ ] I ramp traffic gradually and monitor abort conditions.
- [ ] I measure tail latency, errors, listeners, hot keys, and cost.
- [ ] I repeat tests after changes and record reproducible results.

## References

- [Firestore best practices](https://firebase.google.com/docs/firestore/best-practices)
