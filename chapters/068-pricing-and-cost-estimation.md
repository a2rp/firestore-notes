# Chapter 068: Pricing and Cost Estimation

## What you will learn

This chapter gives you a practical way to estimate Firestore costs. You will identify the main billing categories, estimate operations from user behavior, understand why queries and indexes affect cost, and set up a process for catching surprises. Exact prices and free quotas change and may differ by edition and region, so use the current pricing information for your selected configuration before making a budget commitment.

## 1. What can contribute to cost?

Depending on your Firestore edition and enabled features, cost can include:

- document reads, writes, and deletes, or the applicable operation units;
- index entries processed by queries;
- stored documents, metadata, and index entries;
- network data transfer;
- optional features such as backups, point-in-time recovery, imports, exports, TTL, or managed operations;
- related services used by the application, such as functions, storage, logging, and authentication.

The billing model can differ between Firestore editions. Do not apply a Standard edition per-document estimate to an Enterprise workload without checking that edition's units and rules. Location also affects prices.

## 2. Estimate from user journeys

Begin with the actions a user performs rather than a guess about total database size. For each journey, count reads, writes, deletes, listener updates, and response size.

Example journey: a user opens a task screen, loads one profile, reads a first page of 25 tasks, then creates one task.

    Per open: 1 profile read + up to 25 task document reads
    Per create: 1 task write

If 1,000 users each open the screen twice per day, a rough initial document-read estimate is:

    1,000 users * 2 opens * (1 + 25 documents)
    = 52,000 document reads per day

This is only a model. It excludes retries, listener changes, additional queries, index-entry billing where applicable, and implementation details that may change the count. Use real usage metrics after launch to replace assumptions.

## 3. Reads are not always just returned documents

A query can incur charges for documents it returns and, depending on the pricing model and query, index entries it reads. Listener behavior also matters: initial results and later changes can produce reads according to the product's billing rules. Reconnecting, refreshing, or changing a query may cause additional work.

Use Query Explain where supported to understand query execution and potential index reads. Measure how often the application runs the query. A query that returns 10 documents is inexpensive per execution but can become significant if a screen reruns it hundreds of times per user.

Practical ways to reduce unnecessary reads include:

- use cursor pagination instead of loading every matching document;
- limit each screen to what it displays;
- avoid duplicate queries and duplicate listeners;
- unsubscribe listeners when no longer needed;
- cache data only when freshness requirements permit;
- keep document payloads focused on the screen's needs.

## 4. Writes, indexes, and data size

Writes and deletes have a cost under the applicable billing model. A document update can also maintain associated indexes. Extra indexes consume storage and can add write work. In some editions, index writes can have separate usage-unit implications.

Storage is more than the visible characters in your document. It can include document names, field names, metadata, and index entries. A large nested map or many indexes can cost more than a simple count of application fields suggests.

Avoid storing data that the application does not need. Exempt fields from indexing when they are not queried and the configuration supports that choice. Keep large attachments in a file-storage service designed for binary data and store a reference in Firestore.

## 5. Network transfer

The size of returned documents and the distance between services can affect network transfer cost. Large responses, repeated downloads, or cross-region traffic can add to cost and latency.

For example, a feed that downloads a 300 KB embedded history field for every row may use far more bandwidth than a feed that fetches small summary documents and loads details only when selected. Keep common read paths small and predictable.

## 6. Free quotas and feature charges

Some configurations include no-cost usage allowances, but eligibility can depend on project, database count, edition, region, or feature. Optional capabilities may require billing even when basic operations have a free allowance. Always check current terms for your exact database.

Do not treat a free quota as a production budget. A growing audience, repeated listeners, automated retries, backups, or a bulk job can exceed it. Estimate a normal month and a peak month, then decide how much unexpected growth the team can tolerate.

## 7. Build a simple estimate

Create a spreadsheet or table with one row per user journey:

    Journey | Users/day | Runs/user/day | Reads/run | Writes/run | Deletes/run
    Open task list | 1,000 | 2 | 26 | 0 | 0
    Create task     | 1,000 | 1 | 0  | 1 | 0
    Archive task    | 100   | 1 | 1  | 1 | 0

Then add assumptions for:

1. query index entries or edition-specific read units;
2. average stored bytes and index overhead;
3. network egress and location;
4. listener reconnects and updates;
5. backups, TTL, import/export, or other enabled features;
6. related service costs.

Use the current regional pricing calculator or billing tools to turn usage into money. Keep the assumptions next to the estimate so another person can review them.

## 8. Monitor actual cost

After launch, compare the model with actual usage and billing. Usage dashboards help reveal spikes; billing reports are the financial source of truth when the two differ. Use budget alerts to notify the team before spending reaches a chosen threshold.

A budget alert usually notifies; it does not automatically stop all database operations. Design an operational response: who checks the alert, what graphs they inspect, and what safe actions they can take. Avoid emergency changes that disable access controls or delete important data to reduce a bill.

## 9. Cost-control example

Suppose a dashboard loads 100 tasks every time a user opens a screen, though it displays only 20. The first improvement is to query a page of 20, then use a cursor to fetch more when requested. Next, verify that the page does not attach duplicate listeners. Then inspect index requirements and remove unnecessary indexing from large fields that are never queried. Measure reads, response size, and latency before and after. The correct optimization is the one that meets the product requirement at lower total cost without breaking data freshness or functionality.

## Exercises with answers

### Exercise 1

Name four possible Firestore cost categories.

**Answer:** Examples include document or operation-unit reads/writes/deletes, index-entry reads or writes, stored data and indexes, network transfer, and optional managed features.

### Exercise 2

If 800 users each load 15 task documents three times a day, what is the rough returned-document read count for those task pages?

**Answer:** `800 * 15 * 3 = 36,000` task document reads per day, before retries, other queries, listener updates, and any edition-specific index charges.

### Exercise 3

Why can a query returning only 10 documents still create significant usage?

**Answer:** It may run many times, have index-entry work, be reissued by multiple components, or generate listener reads and reconnect activity.

### Exercise 4

Does setting a monthly budget alert automatically shut off Firestore when the budget is reached?

**Answer:** No. Budget alerts notify configured recipients; they do not necessarily stop usage. The team needs a documented response plan.

### Exercise 5

Why can two equally sized visible documents have different storage costs?

**Answer:** Field names, metadata, index entries, and index configuration contribute to storage, not just the visible field values.

### Exercise 6

What should you do if usage dashboard totals differ from a bill?

**Answer:** Use the billing report as the financial source of truth and investigate the difference using the billing details and operation patterns.

## Solved cost-estimation challenge

**Challenge:** Estimate the daily task-list reads for 2,000 users. Each opens the list four times daily and each first page returns 20 tasks. State the estimate and at least three omitted factors.

**Solution:** The simple returned-document estimate is `2,000 * 4 * 20 = 160,000` task document reads per day. This excludes any profile or workspace reads, query index-entry charges or edition-specific units, listener updates and reconnects, retries, duplicate requests, and reads caused by pagination or background jobs. It also says nothing about stored data, indexes, or network transfer. Validate the model with production-like metrics and the current pricing rules for the selected region and edition.

## Chapter checklist

- [ ] I know cost can include operations, index work, storage, transfer, and optional features.
- [ ] I estimate from user journeys and operation counts.
- [ ] I include duplicate queries, listeners, indexes, and related services in the model.
- [ ] I check current pricing for the actual edition and location.
- [ ] I use billing reports for financial totals and usage charts for trends.
- [ ] I understand budget alerts notify but do not automatically stop all usage.

## References

- [Firestore pricing](https://firebase.google.com/docs/firestore/pricing)
