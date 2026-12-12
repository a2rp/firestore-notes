# Chapter 063: Privacy, Consent, Retention, and Deletion

## What you will learn

This chapter shows how to design a practical data lifecycle: collect only what the application needs, record consent where appropriate, retain data for a defined reason, and remove it reliably when the retention rule or a valid deletion request requires it. The examples are engineering guidance, not a substitute for legal or organizational review.

## 1. Think about data from collection to deletion

Privacy work begins before a document is written. For each kind of data, ask:

1. Why does the product need this data?
2. Which user or organization does it describe?
3. Who can read or change it?
4. How long does the application need it?
5. What happens when the account is closed or the purpose ends?
6. Which other systems receive a copy?

For example, a task application may need a user's display name and task list. It may not need a birth date, precise location, or full device contact list. Avoid collecting fields just because the database makes adding them easy.

## 2. Make a data inventory

An inventory is a map of where personal or sensitive data lives. Include Firestore collections, subcollections, Authentication profiles, file storage, logs, analytics, exports, support tools, backups, and external services. Note the identifier that links the data to a person, such as a user ID, tenant ID, or email address.

Example inventory entry:

    Data: user-created tasks
    Firestore path: users/{uid}/tasks/{taskId}
    Owner key: uid
    Purpose: task management
    Access: owner and approved workspace members
    Retention: while account is active, subject to product policy
    Deletion action: delete matching tasks and related attachments

This map helps you build a deletion workflow that can find records even when the user ID is nested in a field instead of appearing in the path.

## 3. Consent and purpose

Some products need a record that a person agreed to a specific use, or that a preference was changed. Store only the evidence needed for the product's purpose. A consent record may include a purpose identifier, policy version, decision, and timestamp. Do not assume that a single `accepted: true` field covers every purpose forever.

Example:

    userPreferences/{uid}
      productUpdates: false
      updatedAt: Timestamp

    consentEvents/{eventId}
      uid: "user-123"
      purpose: "product-updates"
      policyVersion: "2026-04"
      choice: "declined"
      recordedAt: Timestamp

Whether the event should be retained, and for how long, depends on the product's policy and applicable obligations. Use rules or trusted backend checks to ensure a user can change their preference without rewriting historical audit events that the application is meant to preserve.

## 4. Retention schedules

Retention means keeping data only for a defined purpose and period, subject to applicable requirements. A schedule can be simple:

- short-lived verification attempts: expire after their validity window;
- abandoned drafts: remove after a documented inactivity period;
- active user content: retain while the account and purpose remain active;
- financial or audit records: follow the required retention policy before deletion.

Avoid arbitrary durations. For every schedule, record the owner, reason, start point, deletion method, exceptions, and verification method. A legal hold or investigation may require pausing ordinary deletion; model that exception explicitly and restrict who can set it.

TTL can eventually delete documents with configured timestamps, but it is not an instant access-control mechanism. If a record must stop being usable at a precise time, check its expiration in the application or rules where supported. TTL also does not automatically remove subcollections or copies in other services.

## 5. Account deletion is a workflow

Removing an Authentication account does not automatically remove every document that contains that user's ID. Build an account deletion process that follows the data inventory. It may need to:

1. Verify the request and the identity of the requester.
2. Disable or mark the account as pending deletion to prevent new writes.
3. Enumerate records owned by the user across known paths and collections.
4. Remove or anonymize Firestore documents according to the policy.
5. Remove related files and records in connected systems.
6. Handle shared content, audit records, legal holds, and retention exceptions.
7. Delete or disable the Authentication account at the appropriate point.
8. Record a minimal completion event without recreating unnecessary personal data.
9. Retry failed steps safely and report unresolved work to an operator.

The order matters. For example, if Authentication is removed first, a client may no longer be able to authenticate and finish deleting its own data. A trusted server-side workflow is usually more suitable for large, recursive, or cross-service deletion.

## 6. Firestore deletion details

Deleting one document does not automatically remove documents in its subcollections. A profile at `users/{uid}` can be gone while documents under `users/{uid}/tasks` remain. Deleting a collection requires enumerating and deleting its documents; large jobs should be performed in controlled batches by trusted code or appropriate management tooling.

Before a destructive job, validate the target paths and counts, test it against disposable data, and use a dry run or preview where available. Track progress and make the job restartable. A process that stops halfway should be able to continue without restoring deleted data or duplicating side effects.

Deletion may generate Firestore trigger events. If a cleanup trigger itself deletes more data, design it to avoid loops and handle retries. If you need evidence that deletion was completed, use a separate minimal job record or audit system with access controls and a retention period of its own.

## 7. Delete, anonymize, or retain?

Deletion removes a record from the active database. Anonymization removes or transforms identifiers so that the remaining information cannot reasonably be connected back to a person for the intended use. Pseudonymization replaces direct identifiers with another key but may still be re-identifiable; it should not be casually described as full anonymization.

The correct action depends on purpose, product behavior, and applicable obligations. A shared task might need to remain visible to a team after its creator leaves, while the former member's profile and private attachments are removed. Decide these cases when designing ownership and sharing, not during a last-minute deletion incident.

## 8. Copies, backups, and caches

Data can persist outside its primary document:

- local offline caches on user devices;
- exported files or scheduled exports;
- backups and point-in-time recovery windows;
- logs and error reports;
- search indexes and analytics datasets;
- email, payment, or messaging providers.

Document the lifecycle for each copy. Some backup systems retain data for a defined recovery period even after an active record is deleted. A deletion procedure should state when a record is removed from the live database and how retained backups age out or are handled during restoration. Do not promise immediate removal from every backup unless the configured product behavior supports that promise.

If a backup is restored, deletion requests that occurred after the backup time may need to be replayed. One robust approach is a separate, protected deletion ledger containing only the identifiers and timestamps needed to reapply those removals, with its own strict access and retention policy.

## 9. Security controls support privacy

Use least-privilege access. Client Security Rules should restrict users to the data they are allowed to see and modify. Trusted deletion jobs should use a dedicated service identity with only the permissions required. Do not put service account keys in a mobile app, browser bundle, or public repository.

Avoid logging full document bodies, authentication tokens, private messages, or uploaded file contents. Logs should contain enough context to debug a failed workflow without becoming another copy of sensitive data.

## 10. Exercises with answers

### Exercise 1

Does deleting a Firebase Authentication user automatically remove every Firestore document whose `ownerUid` equals that user?

**Answer:** No. The application must configure or implement deletion for the relevant Firestore paths and other connected services. A data inventory helps identify those copies.

### Exercise 2

A document under `users/u1/tasks/t1` remains after deleting `users/u1`. Why?

**Answer:** Firestore document deletion does not automatically delete documents in subcollections. The task subcollection needs explicit recursive cleanup.

### Exercise 3

Why is `userId` in a document field sometimes harder to clean up than storing user data under `users/{uid}/...`?

**Answer:** The deletion job must discover every collection that may contain that field and query or scan each one. A consistent path or owner index makes discovery and access patterns easier to reason about, though both designs still require a complete inventory.

### Exercise 4

Does TTL guarantee that expired private data becomes unreadable at the expiration second?

**Answer:** No. TTL deletes asynchronously. The read path or authorization logic must enforce immediate expiry if that is required.

### Exercise 5

Name two places to check besides the primary Firestore document when honoring an account deletion request.

**Answer:** Possible answers include subcollections, file storage, offline caches, exports, backups, logs, analytics, or connected external services.

### Exercise 6

What is the benefit of a restartable deletion job?

**Answer:** It can resume after a timeout or transient failure without requiring unsafe manual replay. Idempotent steps prevent repeated attempts from causing incorrect side effects.

## Solved coding and design challenge

**Challenge:** Design a deletion workflow for a user who owns tasks, uploaded attachments, and comments in shared workspaces. The workspace should keep useful comments, but the former user's personal data should be removed where policy allows.

**Solution:** Begin with a data map that lists the user's profile, owned tasks, attachment objects, and comments. Block new writes by marking the account `deletionPending` and checking that state in trusted write paths. A server job processes bounded batches, records progress, deletes owned tasks and attachments, and handles comments according to an explicit policy: delete them, or remove direct identifiers and retain only content the workspace is entitled to keep. Treat pseudonymization carefully because a separate mapping may still identify the author. Process subcollections and external storage explicitly. Remove the Authentication account only after required identity verification and cleanup steps are safely queued or complete. Make each step idempotent, retain a minimal protected completion record, and report failures for retry. State separately how backups and device caches expire; do not imply that active-database deletion instantly erases every copy.

## Chapter checklist

- [ ] I can explain why a data inventory is necessary for deletion.
- [ ] I know account removal and Firestore document deletion are separate tasks.
- [ ] I will explicitly account for subcollections and external copies.
- [ ] I can distinguish deletion, anonymization, and pseudonymization.
- [ ] I will make large deletion workflows secure, observable, and restartable.
- [ ] I will align retention and consent behavior with reviewed product requirements.

## References

- [Firebase privacy and security](https://firebase.google.com/support/privacy)
