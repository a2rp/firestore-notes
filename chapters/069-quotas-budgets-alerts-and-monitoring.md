# Chapter 069: Quotas, Budgets, Alerts, and Monitoring

## What you will learn

This chapter helps you distinguish a quota from a budget, understand the limits that can affect Firestore, and build an operating plan for usage and spending. Exact limits and pricing can change and may depend on edition, location, project, or feature, so check the current values for your database before launch.

## 1. Quota versus budget

A **quota** limits or governs how much of a particular technical resource can be used, such as API requests, indexes, or a database feature. Some limits are fixed; others may be adjustable through a supported request. Reaching a quota can cause requests to fail or require a capacity change.

A **budget** is a financial monitoring target. A budget alert tells you that spending has reached a threshold. An alert-only budget does not automatically stop Firestore or cap the bill. Treat it as a signal that needs a human or automated response.

Do not confuse a free usage allowance with a hard quota. A free allowance describes the no-cost portion under current terms; after it, usage may become billable if billing is enabled. A hard technical limit can reject operations regardless of how much budget remains.

## 2. Know which limits apply

Firestore publishes limits for areas such as document and request sizes, transaction behavior, field transformations, indexes, and databases. Some settings are edition-specific. There may also be project-wide API quotas and billing-plan constraints.

Create a small operational table:

    Limit or quota | Current value | Scope | Alert or test | Owner
    Composite indexes | verify current docs | database | CI config check | backend team
    API request rate | verify project quota | project/API | quota dashboard | platform team
    Monthly spending | team budget | billing account/project | budget alert | owner

Keep the source of each limit and the date it was checked in your internal runbook. Avoid copying numeric quotas into a long-lived application design without a review date.

## 3. Common symptoms

Different problems can look similar from the application:

- **Permission denied:** a Security Rule or IAM policy rejected the request.
- **Resource exhausted or quota error:** a service limit or request rate may have been reached.
- **Billing or feature restriction:** a feature may require a billing plan or project setting.
- **Index required:** the query needs an index configuration change.
- **Deadline exceeded or unavailable:** a transient service or network issue may need a bounded retry.
- **Budget alert:** spending crossed a threshold; requests may still succeed.

Read the error code and response details before changing billing or rules. A quota issue will not be fixed by making a document public, and a budget notification is not itself a database error.

## 4. Set spending alerts

Create budgets that are scoped to the relevant billing account, project, and service where the billing system supports that scope. Useful thresholds might be early-warning, review, and urgent levels. Choose values based on normal expected usage and the team's response time.

For each alert, define:

1. Who receives it?
2. Which dashboard or report should they inspect?
3. What is the normal explanation for a spike?
4. What safe actions are available?
5. Who can approve a production change?

Test the notification path. An alert that reaches an unmonitored mailbox is not operational protection.

## 5. Monitoring process

Review different time windows:

- near real time for sudden read/write/error spikes;
- daily for changing user behavior and automation;
- monthly for billing and storage trends.

Useful signals include document operations, latency percentiles, permission denials, active connections, snapshot listeners, index status, storage, network transfer, and billing trends. Compare metrics to user traffic and release times so you can tell whether growth is expected.

Usage dashboards may be estimates and can differ from the billing report. Use the billing report for actual charges. Use operational metrics to locate which workflow is creating the usage.

## 6. Prepare for quota errors

Application code should classify errors. Retry only errors that are transient and safe to retry. Use exponential backoff with jitter to avoid sending a burst of retries. Do not endlessly retry an invalid request, permission denial, or missing index.

For writes, use stable IDs, idempotency keys, or transaction logic so retrying does not create duplicate business records. For user-facing features, define a graceful fallback: show cached data, queue a supported offline write, or explain that the operation can be retried later.

## 7. Spend response playbook

If usage or a bill rises unexpectedly:

1. Confirm the time range, project, service, and billing details.
2. Compare actual billed usage to normal traffic and recent releases.
3. Find the operation category that grew: reads, writes, deletes, storage, transfer, or another feature.
4. Identify the user journey, job, listener, or data model behind that category.
5. Apply a safe mitigation: stop a runaway job, reduce duplicate reads, or roll back a faulty release.
6. Preserve required security controls and data; do not solve cost by opening rules or deleting needed records.
7. Update the estimate, tests, and alert thresholds after the incident.

Disabling billing or a service can interrupt the whole application, so treat it as a deliberate emergency action with known consequences.

## 8. Exercises with answers

### Exercise 1

What is the difference between a quota and a budget?

**Answer:** A quota is a technical resource limit or allowance. A budget is a financial monitoring target; an alert usually tells you that spending crossed a threshold.

### Exercise 2

Does a normal budget alert-only configuration automatically pause Firestore when it reaches the budget?

**Answer:** No. Alert-only budgets notify people or systems so they can take action. They do not automatically stop all Firestore usage.

### Exercise 3

An application gets `permission-denied`. Should the first response be to raise an API quota?

**Answer:** No. Inspect Security Rules, IAM, authentication state, and the request path. A quota increase does not fix an authorization failure.

### Exercise 4

Why should retry logic use backoff and jitter?

**Answer:** It reduces synchronized retry bursts that can worsen an outage or quota pressure and gives a transient problem time to recover.

### Exercise 5

Which source should be used to confirm the actual financial charge when a usage graph differs?

**Answer:** The billing report. Usage charts are operational indicators and can differ from billing totals.

### Exercise 6

Name two safe mitigations for a sudden read spike.

**Answer:** Examples include stopping a runaway scheduled job, removing duplicate queries or listeners, reducing unnecessary page size, or rolling back a release that introduced repeated reads.

## Solved quota and budget challenge

**Challenge:** Your dashboard shows rising reads, and an email says the monthly budget has reached 70%. The app still works. What should you do?

**Solution:** Treat the email as a spending alert, not proof that Firestore is blocked. Check the billing report for the project and service, then compare the read trend with the usage dashboard, traffic, and recent releases. Break down which user journey or listener is producing reads. If a scheduled job or duplicate subscription is responsible, stop or fix that source safely. Confirm that required rules remain restrictive. Update the estimate and alert response record. If the behavior is expected growth, adjust the budget with the responsible owner rather than silently ignoring the alert.

## Chapter checklist

- [ ] I can distinguish a technical quota, a free allowance, and a financial budget.
- [ ] I know budget alerts do not necessarily stop usage.
- [ ] I check the exact error before changing rules, billing, or quotas.
- [ ] I use bounded retries only for retryable operations.
- [ ] I monitor both operational trends and billing reports.
- [ ] I have owners and safe actions for quota and spending alerts.

## References

- [Firestore quotas and limits](https://firebase.google.com/docs/firestore/quotas)
