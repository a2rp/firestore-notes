# Chapter 066: Logging, Monitoring, and Metrics

## What you will learn

This chapter teaches you how to observe a Firestore-backed application: what metrics to inspect, how application logs differ from database metrics, how to create useful alerts, and how to avoid leaking private data into logs. Monitoring turns a production issue from a guess into something you can investigate.

## 1. Logs, metrics, and traces

These three signals answer different questions:

- **Logs** are individual events: a write failed, a job retried, or a request was denied.
- **Metrics** are measurements over time: reads per minute, request latency, or listener count.
- **Traces** show how one request moved through multiple services and how long each step took.

Example: a dashboard loads slowly. A metric might show that p95 latency increased. A trace could show that the API spent most of its time waiting for Firestore. Logs may reveal that a query repeatedly failed and fell back to a slower path.

## 2. Database usage metrics

Firestore usage views and Cloud Monitoring can help track document reads, writes, deletes, active connections, snapshot listeners, latency, and other database behavior. These metrics can reveal sudden growth, an unexpectedly chatty screen, or listener leaks.

For example, opening one mobile app session with several live subscriptions may create one active SDK connection and multiple listeners. If your listener count keeps rising long after users leave a screen, inspect whether your application unsubscribes correctly.

Use the current database and project dashboards to find the metrics available for your edition and configuration. Metrics may be sampled and take time to appear, so do not expect every chart to update immediately after an operation.

## 3. Usage charts are not the billing statement

Usage dashboards are helpful for spotting trends and spikes, but their numbers may differ from billed usage. Some operations, no-op writes, imports, exports, or other workflows may be accounted for differently in dashboard charts and billing reports. Use the billing report as the financial source of truth and use usage metrics for operational diagnosis.

Example: the dashboard shows a stable number of reads, but the bill is higher than expected. Inspect billing data and the exact operation patterns instead of assuming the usage chart is a precise invoice.

## 4. Log useful context safely

Application logs should help answer: what operation failed, which workflow was involved, when it happened, and how it can be correlated with a request. They should not include secrets or unnecessary personal data.

A structured log event might contain:

    event: "task_write_failed"
    requestId: "req-abc123"
    operation: "update"
    collection: "tasks"
    errorCode: "permission-denied"
    retryable: false

Avoid logging the full document body, access token, private message, or service-account credential. If an identifier is needed for debugging, use a restricted log destination and a minimum identifier or a non-reversible correlation token where suitable.

## 5. Monitor the application path, not only Firestore

A Firestore dashboard cannot tell the whole user story. Instrument the application and backend too:

- end-to-end page or API latency;
- Firestore operation latency and error rate;
- retries and timeouts;
- authentication and authorization failures;
- queue depth for background work;
- active listener count and screen lifecycle;
- cost and usage trends;
- freshness of critical data.

Use percentiles such as p50 and p95 for latency. An average can hide the slow experience of a smaller group of users. Pair latency with an error rate: a fast endpoint that rejects most requests is not healthy.

## 6. Alerts should lead to action

An alert is useful when someone knows what to do after it fires. Prefer alert conditions that indicate a real user impact or a sustained risk. Examples include:

- p95 API latency above a service target for several minutes;
- permission-denied errors rising sharply after a rules deployment;
- database write failures or quota errors above a threshold;
- projected spending or usage approaching a budget boundary;
- a cleanup queue that has stopped making progress;
- snapshot listeners or active connections growing unexpectedly.

Avoid paging on every isolated timeout. Use a duration, threshold, and notification path appropriate to the urgency. A warning can go to a dashboard or ticket; a severe outage may page an on-call person. Test that alerts reach the right person and include a runbook.

## 7. Build a dashboard for one question

Do not put every available metric on one huge chart. Group a dashboard around a question, such as “Are users able to load their task list?” Show a small set of related signals:

1. Request volume.
2. Success and error rate.
3. p50 and p95 latency.
4. Firestore reads per request or operation class.
5. Recent deploy markers.

Then add a separate cost and capacity view for operations, index storage, connections, and billing. A useful dashboard makes a change visible and suggests where to investigate next.

## 8. Compare before and after changes

When changing a query or adding a listener, record a baseline first. After release, compare the same time windows and traffic patterns. For example, a new live search might reduce manual refreshes but increase reads and listener activity. You need both measures to judge whether the design improved the product overall.

Annotate dashboards with deployment versions or release times. Without that context, a spike may look unrelated to the code change that caused it.

## 9. Exercises with answers

### Exercise 1

What is the difference between a log and a metric?

**Answer:** A log is an individual event with context; a metric aggregates measurements over time, such as requests per minute or p95 latency.

### Exercise 2

The Firestore usage chart and billing report show different totals. Which one should be used as the billing source of truth?

**Answer:** The billing report. Usage dashboards are useful estimates for monitoring and can differ from billed usage.

### Exercise 3

Your listeners count continues to rise after users navigate away. What code behavior should you inspect?

**Answer:** Check that each listener subscription is unsubscribed or disposed when its owning screen, component, or service lifecycle ends.

### Exercise 4

Name three useful fields for a structured database-error log that do not expose document contents.

**Answer:** Examples include request ID, operation name, collection name, error code, timestamp, retryability, application version, or environment.

### Exercise 5

Why can p95 latency be more useful than average latency?

**Answer:** An average can hide a slow tail. p95 shows the latency below which 95% of requests complete and helps reveal poor experiences for slower requests.

### Exercise 6

What should an operational alert include besides a threshold?

**Answer:** A duration or evaluation window, severity, notification target, context, and a runbook or clear next action.

## Solved monitoring challenge

**Challenge:** After a release, users report that task lists are slow. Propose a short investigation using metrics, logs, and traces.

**Solution:** Compare end-to-end p50 and p95 task-list latency before and after the release, and check error rate and request volume. Inspect traces for one slow request to see whether time is spent in application code, network calls, or Firestore. Check Firestore read counts and query latency for the task-list operation. Review structured logs by request ID for retries, index errors, or permission failures, without logging the task contents. Check whether the release added extra listeners or duplicate reads. Correlate the time window with the deployment marker, then roll back or fix the responsible query or lifecycle behavior. Keep an alert on sustained latency or error-rate regression and document the remediation.

## Chapter checklist

- [ ] I can distinguish logs, metrics, and traces.
- [ ] I know usage dashboards can differ from billing reports.
- [ ] I can monitor reads, writes, deletes, latency, listeners, and application outcomes.
- [ ] I will keep secrets and unnecessary personal data out of logs.
- [ ] I will create actionable alerts with clear owners and runbooks.
- [ ] I will compare metrics before and after releases.

## References

- [Monitor Firestore activity](https://firebase.google.com/docs/firestore/monitor-usage)
