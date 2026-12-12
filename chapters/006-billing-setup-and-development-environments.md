# Chapter 006: Billing Setup and Development Environments

## Why billing deserves a chapter

Firestore charges depend on the selected edition, operation types, stored data, network transfer, and current pricing rules. Other Firebase and Google Cloud services in the same project may have their own charges.

Do not memorize an old price from a tutorial. Check the current pricing information for your database edition, region, and expected workload before a production release.

## 1. Know the development and production projects

Create separate projects when you need to separate real data, access, configuration, or billing:

    notes-dev      -> fake users and experiments
    notes-staging  -> release candidate checks
    notes-prod     -> real user data

This separation makes it easier to notice whether a cost spike comes from test activity or real traffic. It also limits the consequences of a wrong project configuration.

## 2. What can contribute to Firestore cost

Depending on the edition and operation, usage can include:

- document reads, writes, and deletes;
- index entries or query execution;
- stored database and index bytes;
- data transferred to clients or other services;
- export, import, backup, or related operations;
- function invocations or other connected services.

The exact billing unit and included allowances can change. Verify the current pricing page and billing reports for the database you use.

## 3. Estimate read volume

Start with a screen and count the work it performs.

Example:

    1,200 daily users
    each opens the task list 3 times
    each list returns 18 task documents
    estimated reads = 1,200 × 3 × 18 = 64,800 document reads per day

This is a rough estimate. It excludes listener changes, reconnects, retries, related documents, and other app screens. Measure a test session to check whether the estimate matches actual behavior.

For a realtime listener, estimate its initial result set and the changes delivered while it remains active. A listener that stays open all day may produce a different pattern from a one-time query.

## 4. Estimate writes and storage

Suppose 400 users each create 2 tasks per day. The simple estimate is:

    400 × 2 = 800 task-document writes per day

If each task averages 1.2 KB, raw task payload growth before index and metadata overhead is approximately:

    800 × 1.2 KB = 960 KB per day

This is only a planning approximation. Real storage accounting includes database-specific metadata and indexes. Measure actual project usage.

## 5. Use emulators for development

The Emulator Suite lets supported Firestore operations and rules tests run locally. It is useful for repeated experiments because you can reset test data without changing the remote database.

The emulator helps with development, but it does not remove the need to understand the production billing model. Some integrations and production behaviors differ. Keep local configuration explicit so a test cannot silently point at production.

## 6. Budgets and alerts

Set a budget for each billable project and choose alert thresholds that give time to investigate. Route alerts to a mailbox or team that someone actively checks.

A budget is a visibility and notification tool. It may not stop usage automatically and billing data can be delayed. If the product needs a hard usage control, design and test a separate application policy—for example, rate limits or disabling an expensive feature after a trusted threshold.

## 7. Reduce unnecessary reads

Cost improvements often begin with query design:

- fetch only the records a screen needs;
- paginate long lists;
- do not attach duplicate listeners during rerenders;
- unsubscribe when leaving a screen;
- avoid fetching a document repeatedly when a cached value is acceptable;
- avoid loading a large nested object when the screen needs only a few fields;
- avoid repeated retries for permanent errors.

Do not weaken access rules to reduce cost. Security and cost both depend on a well-designed data path.

## 8. A simple monthly estimate

For each feature, estimate:

    expected users × operations per user × visits per day × days

Then add likely storage, network, exports, indexes, functions, and other connected services. Use low, typical, and peak scenarios rather than one precise guess.

Example scenario table:

| Scenario | Daily users | List opens/user | Documents/open | Approx. reads/day |
| --- | ---: | ---: | ---: | ---: |
| Low | 100 | 2 | 10 | 2,000 |
| Typical | 1,000 | 3 | 15 | 45,000 |
| Peak | 5,000 | 5 | 20 | 500,000 |

This table is an operation estimate, not a bill. Convert it using current pricing and measured index, storage, and network behavior.

## Exercises with answers

### Exercise 1

Two hundred users each open a page twice daily. Each open reads 12 documents. Estimate reads per day.

**Answer:** 200 × 2 × 12 = 4,800 document reads per day, excluding listener updates and other app operations.

### Exercise 2

Does a budget alert guarantee that the project stops spending at the budget amount?

**Answer:** No. It notifies when measured spend crosses configured thresholds; it is not necessarily an automatic shutoff.

### Exercise 3

Why are development and production projects useful for billing?

**Answer:** They separate test activity from real usage and make it easier to identify which environment caused a change in cost.

### Exercise 4

Name two changes that can reduce unnecessary reads without weakening security.

**Answer:** Paginate results and remove duplicate/unused listeners. Other good answers include avoiding repeated fetches and requesting only the needed records.

### Exercise 5

Is multiplying estimated reads by a price enough to forecast a bill?

**Answer:** No. Include the current pricing model, index/query behavior, storage, network, exports/backups, and other services; compare estimates to measured usage.

## Solved challenge: build a usage estimate

**Challenge:** A study app expects 900 daily users. Each user opens a list 4 times a day. Each list returns 12 documents. Each user also creates 1 task daily. Calculate rough daily reads and writes.

**Solution:**

    list reads = 900 × 4 × 12 = 43,200 reads per day
    task writes = 900 × 1 = 900 writes per day
    add separate estimates for detail screens, listeners, retries, and metadata
    run a representative test session and compare measured operations
    use current pricing and storage/index/network estimates to model cost
    add project budgets and alert recipients before launch

## Chapter checklist

- [ ] I know the current billing model for the chosen edition and region.
- [ ] I separate development and production usage.
- [ ] I estimate reads, writes, storage, and network by feature.
- [ ] Budget alerts reach someone who can respond.
- [ ] I understand that an alert is not automatically a hard spending cap.
- [ ] My app avoids unnecessary reads without relaxing authorization.

## References

- [Firestore pricing](https://firebase.google.com/docs/firestore/pricing)
