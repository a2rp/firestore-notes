# Chapter 083: Production Readiness and Incident Response

## What you will learn

This chapter turns earlier design topics into a launch checklist and a practical incident response plan. You will learn what to verify before production, how to respond to access, reliability, or cost incidents, and how to recover without making the situation worse.

## 1. Production readiness is a set of rehearsed capabilities

A production-ready application is not merely one that compiles. The team should be able to secure it, observe it, deploy it safely, recover data, and reach the people responsible when something breaks.

Before launch, confirm:

- separate development, staging, and production projects;
- Firestore Rules deny access by default and have tested allow/deny cases;
- indexes are version-controlled and ready for production queries;
- server IAM and secrets follow least privilege;
- App Check and authentication are configured where appropriate;
- usage, latency, errors, listener counts, and billing are monitored;
- budget alerts and operational owners are configured;
- backups or point-in-time recovery match recovery goals and have been tested;
- deletion, retention, and data residency processes are understood;
- production deployment and rollback steps are documented.

## 2. Define service goals

Choose service goals that describe the experience your product needs. Examples include:

- how quickly the task list should load;
- what fraction of writes should succeed;
- how long users can tolerate stale data;
- how much recent data may be lost after an incident;
- how long the team can take to restore a critical workflow.

Two useful recovery concepts are:

- **Recovery Point Objective (RPO):** how much recent data the business can tolerate losing.
- **Recovery Time Objective (RTO):** how long the service can remain impaired before recovery.

These goals should guide backup frequency and operational design. A backup feature that has never been restored in a test is not a complete recovery plan.

## 3. Prepare runbooks before launch

A runbook is a short set of steps for a known operational situation. It should state who owns the incident, what dashboard or logs to inspect, which project and database are affected, what safe actions are available, and how success is verified.

Useful Firestore runbooks include:

- permission-denied spike after a Rules deployment;
- unexpected read or write increase;
- a missing or building index;
- transaction contention or hot documents;
- suspected credential leak;
- accidental deletion or corrupted import;
- restore from backup or point-in-time recovery.

Include project IDs, database IDs, command examples, required permissions, and a “stop if uncertain” point. Do not store passwords or private keys in the runbook.

## 4. Incident response stages

### Detect

An alert, user report, billing spike, or security signal indicates a possible issue. Record the time, affected environment, symptoms, and recent deployments.

### Triage

Determine whether the incident is primarily security, data integrity, availability, performance, or cost. Check the error rate, latency, usage, affected paths, and whether the issue is still active. Assign one incident lead to coordinate communication and decisions.

### Contain

Choose the smallest action that reduces harm. Examples include disabling a faulty client release, revoking an exposed credential, pausing a runaway background job, or deploying a narrowly scoped Rules fix. Do not make data public or delete records just to make an alert disappear.

### Recover

Restore correct service and data. A database restore can overwrite newer data or reintroduce records that were intentionally removed, so follow a tested procedure. Verify indexes, Rules, functions, and related services after a restore or migration.

### Learn

After recovery, record the timeline, user impact, root cause, what worked, and concrete follow-up actions. Add tests, alerts, or automation so the same failure is detected earlier or cannot recur in the same way.

## 5. Example: accidental broad read rule

Suppose a release accidentally allows all signed-in users to read a private collection. A safe response is:

1. Confirm the affected project, database, rule version, and time window.
2. Restrict the rule with a tested targeted change or redeploy the last known safe Rules file.
3. Check access logs or available monitoring to understand likely exposure.
4. Preserve relevant evidence and coordinate privacy/security escalation according to the organization's process.
5. Review client and server paths, because privileged server access is separate from client Rules.
6. Add a regression test for the unauthorized read and verify it fails.
7. Document impact and follow-up actions.

Do not claim that data was not accessed just because a rule is now fixed. Investigate the available evidence and follow the organization's notification process.

## 6. Example: runaway reads or spending

If a listener loop or job causes a usage spike, identify the operation category and workload source. Stop or roll back the faulty release or job if safe, then confirm that usage falls. Budget alerts do not necessarily stop a service. Keep access controls and required records intact; reduce accidental work rather than opening rules or deleting unrelated data.

After containment, add a regression test, a listener lifecycle check, a rate safeguard where appropriate, and a monitoring alert that identifies the responsible workflow sooner.

## 7. Recovery and restore planning

Before an incident, document:

- which database features are enabled and their retention window;
- who can start a restore and who approves it;
- how to select a recovery point;
- how to isolate restored data before cutover;
- how to reconcile writes created after the recovery point;
- how to replay deletion requests or other later events;
- how to validate document counts, indexes, Rules, and application behavior.

Practice a restore in a non-production project. Restored data may not automatically include every related system, such as uploaded files, authentication users, event queues, or external billing records. Treat recovery as a coordinated workflow.

## 8. Release and rollback discipline

Deploy Rules, indexes, and application code through reviewed changes. Keep the last known good configuration. For a new index, deploy and wait for readiness before code depends on it. For a Rules change, verify both the intended access and the denial of unintended access.

Rollback does not always mean reverting every resource at once. If a new app depends on a new index, deleting the index during rollback may break another instance. The runbook should describe resource-specific rollback and compatibility.

## 9. Exercises with answers

### Exercise 1

What is the difference between RPO and RTO?

**Answer:** RPO describes how much recent data loss is acceptable. RTO describes how long recovery may take before service must be restored.

### Exercise 2

Why is an untested backup insufficient as a recovery plan?

**Answer:** You may not know whether it can be restored, how long restoration takes, or whether related indexes, rules, files, and application services are also recoverable.

### Exercise 3

An alert shows a large read spike. What should the team identify before taking action?

**Answer:** The affected project and time range, operation category, workload source such as a listener or job, and user impact. Then choose a safe containment action.

### Exercise 4

Why should incident responders avoid making a private collection public to clear permission errors?

**Answer:** It can expose sensitive data and make the security incident worse. Fix the narrow authorization condition instead.

### Exercise 5

Name the five incident stages described in this chapter.

**Answer:** Detect, triage, contain, recover, and learn.

### Exercise 6

Why can a restore bring back data that was intentionally deleted after the recovery point?

**Answer:** The restored database represents an earlier state. Later deletion events may need to be replayed or otherwise reconciled after restoration.

## Solved production readiness challenge

**Challenge:** A small team is about to launch a task manager. It has Firestore Rules, indexes, and a backup plan, but has never tested a restore and no one knows who receives usage alerts. What should it do before launch?

**Solution:** Run the Rules allow/deny suite in the emulator and CI, verify production indexes are deployed and ready, and confirm the production project is separate from staging. Conduct a restore exercise in a non-production project and document the RPO, RTO, recovery steps, post-restore validation, and how to replay later deletions. Assign alert recipients and an on-call owner, test the notification path, and add a runbook for usage spikes and permission errors. Confirm that privileged server identities and secrets are controlled. Launch only after the team can detect a failure, contain it, recover data, and verify the service.

## Chapter checklist

- [ ] I have measurable reliability and recovery goals.
- [ ] I have runbooks and clear incident owners.
- [ ] I test backup restoration before relying on it.
- [ ] I know how to contain security, cost, and availability incidents safely.
- [ ] I preserve evidence and follow organizational communication procedures.
- [ ] I verify rules, indexes, and dependent systems after recovery.

## References

- [Firestore monitoring](https://firebase.google.com/docs/firestore/monitor-usage)
