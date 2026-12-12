# Chapter 060: Time-to-Live Policies for Expiring Data

## What you will learn

In this chapter, you will learn how Firestore can remove documents after a chosen time, how to model an expiration timestamp, where TTL helps, and why it must not be treated as an exact-time deletion or a complete privacy workflow. You will also practice deciding which records should expire and solve a small retention-design challenge.

## 1. The problem TTL solves

Some data is useful only for a limited time. Examples include a temporary sign-in code, an old notification, a short-lived upload session, or a temporary reservation. Without cleanup, old records keep taking up storage and make the application responsible for finding and deleting every expired item.

A time-to-live policy, usually shortened to **TTL**, lets Firestore mark documents for automatic deletion based on a timestamp field. For example, a document can contain an `expireAt` field. When its time has passed, Firestore's background TTL process makes that document eligible for deletion.

TTL is asynchronous. An expired document can still be returned by reads and queries until Firestore processes its deletion. Deletion commonly happens within about a day, but that is not a deadline or a promise for a particular document. Use application logic to hide expired data immediately when the user experience or security policy requires that behavior.

## 2. Store a real timestamp

The expiration field must use the timestamp type supported by the database edition and configured policy. In a typical client SDK, use a timestamp value rather than a date string such as `"2026-12-31"`.

Example document in a `temporaryCodes` collection:

    {
      "codeHash": "hash-of-code",
      "createdAt": "server timestamp",
      "expireAt": "timestamp for 15 minutes from now",
      "used": false
    }

The strings above describe values for readability. In real data, `createdAt` and `expireAt` should be Firestore timestamp values. Compute the expiration when creating the document, using the client or trusted backend according to your threat model. For security-sensitive tokens, create and validate them on a trusted server; a client must not be allowed to invent a later expiration to extend its own access.

An illustrative JavaScript client-side calculation is:

    const now = Date.now();
    const expiresAt = new Date(now + 15 * 60 * 1000);

Convert that date into the timestamp type expected by the SDK before saving. The exact conversion method differs among SDKs. Avoid storing a timestamp as a formatted string: string comparisons and timezone formatting can produce confusing behavior, and TTL does not interpret arbitrary text as a timestamp.

If the TTL field is absent or has an unsupported value, TTL does not expire that document. A value in the past makes it eligible for deletion. Changing the field to a later timestamp before deletion can change the expiration decision, so protect updates to that field.

## 3. Enable a TTL policy

Creating the `expireAt` field alone does not turn on automatic deletion. A database administrator must configure a TTL policy for the appropriate collection group and field. The policy identifies the collection group (for example, `temporaryCodes`) and the expiration field (for example, `expireAt`). Policy setup takes time; do not assume it is active immediately after starting the operation.

Before enabling a policy, inspect existing documents. If many already have past timestamps, enabling the policy can cause a large set of old records to become eligible for deletion. Confirm the field name, collection group, intended data scope, and retention rules first. Use the database console or supported command-line tooling for your Firestore edition and project.

You can use one TTL field per collection group in the standard TTL model. Other editions and interfaces can have different limits, so check the configuration options for the database you use. A TTL policy is a database-level setting; it is not created by adding a field to one document.

## 4. What TTL does and does not do

TTL is good for eventually removing data that no longer needs to be stored. It is not a scheduler that runs at the exact expiration second. It also does not filter expired documents from queries. If the screen should stop showing a record at its deadline, query or check its timestamp in application logic and omit it once the deadline has passed.

Deleting a parent document does not automatically delete its subcollections. If a temporary record has child documents, design a separate cleanup strategy for those descendants. TTL-driven deletions are not a multi-document transaction, and records with the same expiration time need not disappear together or in timestamp order.

TTL deletion is a real delete operation and can count toward applicable delete charges. Deletions can notify active listeners and invoke configured Firestore triggers. Trigger handlers must be written to handle retries and repeated or delayed events safely. If you need an audit record, create it deliberately before deletion or use an approved audit system; the deleted document cannot serve as its own permanent audit trail.

## 5. Choose data that is safe to expire

Good candidates often have a clear retention rule and no continuing business purpose after expiration:

- one-time verification attempts after their short validity window;
- temporary upload or checkout sessions after the workflow ends;
- old ephemeral notifications after a product-defined period;
- transient diagnostic records when retention requirements allow it.

Poor candidates include invoices, legal records, user-owned content, or data that must be retained for a contractual period unless the retention policy explicitly permits deletion. TTL is a technical mechanism; your product and organizational retention rules decide whether a record should expire.

When an expired record must become inaccessible immediately, enforce that in authorization and application logic. Do not rely on the background deletion to be the access-control boundary. For example, a download endpoint should check both the caller's permission and the record's expiration timestamp before serving a file.

## 6. Keep TTL fields from becoming a hotspot

Timestamp fields often receive automatic single-field indexes. If a large number of documents are created with nearby expiration timestamps, writes and deletions can concentrate in a narrow index range. For a TTL field used only to trigger expiration and never queried, consider an index exemption where supported. If the application also queries by that field, measure the workload and design the necessary index carefully rather than assuming TTL itself creates a query index.

For a high-volume system, spread write patterns where appropriate and monitor write latency, index behavior, deletion activity, and cost. A TTL policy is convenient cleanup, but it does not remove the need for capacity planning.

## 7. A safe application pattern

Imagine temporary invitation documents:

    invitations/{inviteId}
      recipientEmail: "learner@example.test"
      status: "pending"
      createdAt: Timestamp
      expireAt: Timestamp

The application should:

1. Create `expireAt` using a trusted rule, such as a fixed number of days after creation.
2. Permit only trusted code to change that field.
3. When listing invitations, ignore documents whose `expireAt` is already in the past if they should no longer appear.
4. Enable TTL on the `invitations` collection group and `expireAt` field.
5. Clean up descendants separately if this document has subcollections.
6. Monitor deletion activity and verify that the chosen retention period matches policy.

TTL then handles eventual storage cleanup, while the application controls what users can see and do right now.

## 8. Common mistakes

- **Expecting deletion exactly at the timestamp:** TTL runs in the background. Hide expired data immediately in application logic when required.
- **Forgetting to configure the policy:** A timestamp field alone does not activate TTL.
- **Using a string instead of a timestamp:** Store the supported timestamp type.
- **Letting clients extend protected retention:** Security rules and trusted backend logic must restrict edits to expiration fields.
- **Assuming child records disappear:** Subcollections need their own cleanup plan.
- **Using TTL as a privacy workflow:** Account deletion, legal holds, backups, exported copies, and dependent systems may need additional handling.
- **Testing with important production records:** First verify the field and policy against disposable test data or an isolated environment.

## Exercises with answers

### Exercise 1

A document has `expireAt: "tomorrow"` as plain text. Will a timestamp-based TTL policy recognize it?

**Answer:** No. Store the expiration as a supported timestamp value, not descriptive text.

### Exercise 2

A document is past its `expireAt` time, but a query still returns it. Is TTL necessarily broken?

**Answer:** No. TTL deletion is asynchronous, so expired documents can remain readable until processed. Filter them in the application when they must stop appearing immediately.

### Exercise 3

You delete `projects/p1`, which has `projects/p1/tasks/t1`. Should you expect TTL or ordinary parent deletion to remove `tasks/t1` automatically?

**Answer:** No. Parent deletion does not automatically remove its subcollection documents. Plan and execute descendant cleanup separately.

### Exercise 4

Which is safer for a one-time code: allowing any signed-in user to update `expireAt`, or having trusted code set it and denying client edits?

**Answer:** Have trusted code set it and deny unauthorized client edits. Otherwise a user might extend the code's lifetime.

### Exercise 5

Your screen must stop showing a temporary invitation at 10:00, even if background deletion has not run yet. What should the read path do?

**Answer:** Compare the invitation's timestamp with the current time and exclude it after 10:00. TTL can later remove it from storage.

### Exercise 6

You are about to enable TTL for `events.expireAt`. What should you inspect first?

**Answer:** Confirm the collection group and field name, ensure the field contains supported timestamps, inspect already-expired records, verify retention requirements and descendant cleanup, and test with disposable data before enabling it broadly.

## Solved coding and design challenge

**Challenge:** Design a temporary upload-session record that expires after two hours. It must stop being usable exactly when the expiration time passes, while Firestore can clean up the old record later.

**Solution:** Store a timestamp field and have trusted code calculate it at creation. The API checks the timestamp on every operation and rejects a session after expiry. Enable a TTL policy for the session collection group and expiration field for eventual cleanup. If sessions have child chunks or metadata documents, delete those separately. A simplified record might be:

    uploadSessions/{sessionId}
      ownerUid: "user-123"
      status: "open"
      createdAt: Timestamp
      expireAt: Timestamp(createdAt + 2 hours)

The API accepts an operation only when the caller owns the session, the status allows it, and the current time is earlier than `expireAt`. Client rules prevent changing `ownerUid` or `expireAt`. TTL eventually deletes the parent record; a cleanup task or explicit workflow handles child documents. This separates immediate access control from delayed storage cleanup.

## Chapter checklist

- [ ] I understand that TTL uses a configured timestamp field and collection group.
- [ ] I know that TTL deletion is asynchronous and expired documents may still be readable.
- [ ] I can explain why application logic must enforce immediate expiry.
- [ ] I will protect expiration fields and handle subcollections separately.
- [ ] I will check retention policy, costs, indexes, and deletion triggers before enabling TTL.

## References

- [TTL policies](https://firebase.google.com/docs/firestore/ttl)
