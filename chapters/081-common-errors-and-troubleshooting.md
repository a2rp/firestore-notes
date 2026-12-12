# Chapter 081: Common Errors and Troubleshooting

## What you will learn

This chapter teaches you to diagnose Firestore errors from the message and context, instead of repeatedly retrying or loosening Security Rules. You will learn a step-by-step troubleshooting flow and common meanings of authentication, permission, index, contention, quota, and connectivity failures.

## 1. Start with evidence

When an operation fails, record the error code, operation type, environment, project and database, request ID, and relevant query shape. Do not log document bodies, passwords, tokens, or private content.

Then ask:

1. Is this local emulator, staging, or production?
2. Is the caller authenticated?
3. Is the request authorized by the rules or IAM?
4. Is the document path and database ID correct?
5. Does the query need an index or violate a query constraint?
6. Is this error transient, a quota issue, or deterministic bad input?
7. Did a recent release, rule change, index change, or data migration cause it?

SDKs can present different error names or wording from the REST API. Inspect the code and details provided by the SDK you use.

## 2. Common error guide

| Error | Common meaning | First response |
| --- | --- | --- |
| `UNAUTHENTICATED` | Credential is missing, invalid, or expired | Check sign-in state, token refresh, and expected token type |
| `PERMISSION_DENIED` | Rules or IAM rejected the request | Check the user, exact path, operation, rules, membership, and server IAM |
| `FAILED_PRECONDITION` | Request state is not ready; a query may need an index | Read the message, create/deploy the required index, or correct the precondition |
| `INVALID_ARGUMENT` | Invalid value, parameter, or request shape | Validate types, paths, field names, and REST value encoding |
| `NOT_FOUND` | Document or requested resource is absent | Verify path, ID, database, and whether update requires an existing document |
| `ALREADY_EXISTS` | A create operation collided with an existing resource | Use the intended ID or treat the existing record idempotently |
| `ABORTED` | Conflict, contention, or transaction abort | Retry the whole safe transaction or reduce contention |
| `RESOURCE_EXHAUSTED` | Quota or capacity/resource limit | Inspect quota and usage; fix the cause before retrying |
| `UNAVAILABLE` | Temporary service or network issue | Retry with bounded exponential backoff and jitter when safe |
| `DEADLINE_EXCEEDED` | Operation exceeded its deadline | Check network, workload, and whether a write may have committed before retrying |

The exact code, retry guidance, and behavior can differ across client libraries and API versions. Use the error details and current API documentation for the specific operation.

## 3. Permission denied

Do not “fix” a permission error by making a collection public. Check:

- the user is signed in and the expected `uid` is present;
- the path contains the correct user, tenant, or workspace ID;
- the rule matches the path and operation;
- the user has the required membership and role;
- the query is constrained so all possible results are authorized;
- the write does not change protected fields or add invalid fields;
- trusted server code has the needed IAM permissions and performs its own authorization.

Use Rules tests or the emulator to reproduce the request with the same user context. Client Security Rules do not protect privileged server SDK requests.

## 4. Missing index or failed precondition

A compound query may require a composite index. Read the full error and verify the collection group, fields, order, and query scope. Add the index definition to source control, deploy it to the correct project and database, wait until it is ready, and then retry the query.

Do not repeatedly retry while the index is missing; the request is deterministic and will continue to fail. Also confirm that the query is using the intended SDK and database edition, because query capabilities can differ.

## 5. Transaction aborted or contention

A transaction can retry when documents it read change concurrently. If it fails after its retry limit, inspect whether many operations update the same document, whether a transaction is long-running, or whether the data model has a hotspot.

Keep transaction callbacks short and free of external side effects. A payment call or email sent inside a callback might run multiple times. Use a stable idempotency key and perform external work after the transaction commits through a retry-safe job.

If contention persists, reduce the number of writers sharing one document, shorten the transaction, or redesign the resource using a distributed pattern that preserves correctness.

## 6. Resource exhausted or quota error

Check which limit was reached: API quota, index limit, transaction/request limit, billing feature requirement, or capacity issue. Inspect current usage and project configuration. Do not assume every `RESOURCE_EXHAUSTED` means “too many reads”; the server details matter.

Retry only after the cause is understood. If the issue is a temporary rate limit, use backoff and jitter. If a hard quota or invalid request is the cause, repeated attempts will not resolve it.

## 7. Unavailable or deadline exceeded

These errors can arise from temporary service or network conditions. A request may have succeeded on the server even if the response did not reach the client before a deadline. Therefore, for writes, check the record or use an idempotent operation before sending a duplicate create.

Use exponential backoff with a maximum delay and a retry limit. Add jitter so many clients do not retry at the exact same moment. Provide a clear user message and preserve pending state when the SDK supports offline writes.

## 8. Emulator and configuration problems

If the app unexpectedly hits production or cannot connect to the emulator, check:

- the emulator is running on the expected host and port;
- SDK connection code ran before the first Firestore request;
- app and CLI project IDs match;
- the active CLI project is not accidentally production;
- container networking uses a reachable host name;
- firewall or local proxy settings are not blocking the connection.

When tests return permission errors unexpectedly, confirm that the emulator loaded the intended `firestore.rules` file. A test context with Rules disabled can also make an unsafe operation appear to pass.

## 9. Slow queries and missing listener updates

For a slow query, inspect result count, document size, index configuration, location, duplicate reads, and pagination. Use query profiling tools where supported and compare p95 latency, not only one request.

If a listener stops updating, check whether an error callback fired, whether the listener was detached, whether the query includes the changed document, and whether the UI replaced the listener state. Check `fromCache` metadata when the app may be offline. Always clean up listeners when their owner is no longer active.

## 10. A practical troubleshooting loop

1. Reproduce the failure with a small, controlled request.
2. Capture the error code and sanitized context.
3. Classify it as authorization, invalid input, index, contention, quota, or transient.
4. Check the corresponding rules, index, quota, trace, or network evidence.
5. Apply one focused fix in a test environment.
6. Add a regression test for the failure.
7. Deploy gradually and monitor whether the error rate falls.

This loop prevents changing multiple unrelated settings and losing track of what fixed the issue.

## Exercises with answers

### Exercise 1

An unauthenticated client gets `PERMISSION_DENIED`. Should you automatically retry it?

**Answer:** No. The client needs valid authentication or a rules change if the operation should be allowed. Repeating the same unauthenticated request will not help.

### Exercise 2

A query error says an index is required. What should be done before retrying?

**Answer:** Add and deploy the correct index to the intended project/database, then wait for it to finish building.

### Exercise 3

Why can retrying a write after `DEADLINE_EXCEEDED` create a duplicate?

**Answer:** The server may have committed the first write even though the response was delayed or lost. Use an idempotent key or check for the existing result before repeating.

### Exercise 4

What is a common cause of repeated transaction `ABORTED` errors?

**Answer:** High contention on documents the transaction reads or writes, such as many requests updating one shared record.

### Exercise 5

Why is exponential backoff with jitter useful for `UNAVAILABLE`?

**Answer:** It spaces out retries and randomizes them, reducing synchronized request bursts while the service or network recovers.

### Exercise 6

What should you verify if a local test unexpectedly reaches production?

**Answer:** Check the app's emulator connection guard and startup order, project ID, active CLI project, host/port, and CI environment configuration. Make the test fail closed.

## Solved troubleshooting challenge

**Challenge:** After a release, task queries return `PERMISSION_DENIED` for workspace editors, but the owner still succeeds. Outline a safe investigation.

**Solution:** Capture a sanitized request context: editor UID, workspace ID, task path, operation, app version, and environment. Confirm the user is authenticated and the request targets the intended database. Inspect the rule's membership lookup and editor role condition, then compare it with the owner branch. Reproduce the editor, owner, non-member, and guest cases in the Firestore emulator using the deployed Rules file. Verify the editor's membership document path and role value match the data schema. Add a regression test, update the smallest necessary rule condition, and deploy to staging. Check that the editor succeeds while non-members remain denied, then release to production and monitor denial rates. Do not broaden access to every signed-in user as a quick fix.

## Chapter checklist

- [ ] I classify the error before deciding whether to retry.
- [ ] I do not weaken rules to mask a permission issue.
- [ ] I understand missing indexes and invalid arguments need a fix before retry.
- [ ] I use safe idempotency for writes with uncertain outcomes.
- [ ] I use bounded backoff for retryable transient errors.
- [ ] I add regression tests for resolved production failures.

## References

- [Firestore troubleshooting](https://firebase.google.com/docs/firestore/enterprise/troubleshoot-query)
