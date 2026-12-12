# Chapter 018: Document Size, Query Limits, and Quotas

## Learning goal

Firestore has limits on individual documents, requests, indexes, and operations. You do not need to memorize every quota, but you should know how to design around limits and where to verify the current numbers before launch.

> Limits and quotas can vary by Firestore edition, database mode, billing configuration, and product updates. The figures below refer to the commonly used Firestore Native mode limits checked for these notes. Always verify the current quota page for the exact database you operate.

## A document has a maximum size

In Firestore Native mode, a document is limited to 1 MiB. The counted size includes document name, field names, values, and overhead; it is not just the visible characters in the console. Large nested maps and arrays contribute to the document size.

Keep documents focused. Instead of adding thousands of messages to a room document, store messages as individual documents:

    rooms/room-1
      title: "Study group"

    rooms/room-1/messages/message-1
      text: "Hello"
      createdAt: timestamp

Subcollection documents have their own size limit and are not added to the parent document's size.

## A query result should be bounded

A query can return many documents. A production screen should usually use `limit` and pagination rather than downloading an entire collection:

    query tasks ordered by createdAt descending, limit 25

The first page is predictable in size. A cursor can request the next page based on the last document from the current page. Avoid using offsets for deep pagination when cursors are available, because offsets can still require work and may incur reads for skipped documents depending on the operation.

## Indexes also have limits and cost

Firestore uses indexes to serve queries. A document's indexed fields contribute index entries and storage. Large arrays or many composite indexes can create excess index entries. Disable indexing for fields that never need to be queried if your data model and SDK support the appropriate field configuration.

If a query needs a composite index, the error often provides a direct creation flow in the console. In a team project, save index definitions as configuration and deploy them consistently rather than relying only on manual console changes.

## Requests and transactions have limits

Writes, batches, and transactions are bounded by request size, operation count, time, and field-transform limits. The exact limits depend on the API and database mode. Do not assume that one enormous batch can process an unlimited import. Chunk bulk work, make operations retryable, and consult current limits before choosing chunk sizes.

Transactions also have time limits and can retry when concurrent writes affect the documents they read. Keep transaction callbacks short, avoid user interaction or external API calls inside them, and make callback work safe to run more than once.

## Quotas and billing thresholds

Some projects have free quotas, while other operations or higher usage require billing. Quotas may apply per day or per database and can change. A quota is not the same as a performance recommendation: staying below a hard limit does not guarantee the app is efficient or affordable.

Estimate expected usage from actions:

    one task-list refresh -> number of documents read
    one task creation -> document writes plus any counter or feed writes
    one realtime listener -> initial result reads plus later updates

Then measure usage in a development environment and add budgets/alerts for production. A billing alert warns you; it may not automatically stop charges.

## Design to avoid hitting limits

- Keep a document's fields small and bounded.
- Put growing records in subcollections or top-level collections.
- Paginate large lists and use cursors.
- Avoid giant arrays of relationships or event history.
- Review index entries and exempt large unqueried fields where appropriate.
- Break large imports into manageable, retry-safe chunks.
- Monitor quotas, errors, reads, writes, storage, and listener activity.

## Example: a document that grows without control

Problem design:

    users/user-7
      allNotifications: [ ... thousands of notification maps ... ]

This grows with every notification, is awkward to paginate, and every update targets the same parent document.

Improved design:

    users/user-7/notifications/notification-1
      message: "Your report is ready"
      createdAt: timestamp
      read: false

The app can query the newest notifications, mark one as read, and delete old entries independently.

## Exercises with answers

### Exercise 1

What is the common maximum size of one Firestore Native mode document?

**Answer:** 1 MiB, including the document name, field names, values, and overhead. Verify current mode-specific limits before production.

### Exercise 2

What is a better home for a growing list of chat messages: a room document array or a messages subcollection?

**Answer:** A messages subcollection (or another collection of message documents), so records can be paginated and updated independently.

### Exercise 3

Why should a mobile list use `limit` and cursors?

**Answer:** They bound each read, improve responsiveness, and allow the app to load more data in manageable pages.

### Exercise 4

Does an alert budget necessarily stop a project from incurring additional charges?

**Answer:** No. A budget alert notifies; it is not automatically a hard spending cap unless a separate control is configured.

### Exercise 5

Why should a transaction callback avoid sending an email?

**Answer:** The callback may run more than once due to retries. Sending an external side effect there could send duplicate emails.

### Exercise 6

When should you verify exact quota values?

**Answer:** Before designing production batch sizes, large data models, billing estimates, or scaling plans, and again when the database mode or product configuration changes.

## Solved challenge: redesign oversized profile data

**Challenge:** A profile document contains basic user fields, 6,000 saved articles, and every notification ever received. Propose a safer model for showing the 20 newest notifications and searching saved articles by article ID.

**Solution:**

    users/{userId}
      displayName: "Mina"

    users/{userId}/savedArticles/{articleId}
      savedAt: timestamp

    users/{userId}/notifications/{notificationId}
      message: "New comment on your post"
      createdAt: timestamp
      read: false

Query notifications ordered by `createdAt` descending with a limit of 20, then paginate older pages if needed. Use the article ID as the saved document ID if each article can be saved only once. Rules should enforce the path owner. Decide on retention for old notifications and indexes for any filters or sort order.

## Chapter checklist

- [ ] I know that individual documents have a size limit and arrays/maps count toward it.
- [ ] I put growing records in separate documents and paginate results.
- [ ] I understand indexes, requests, transactions, and quotas have limits too.
- [ ] I treat billing alerts as notifications rather than automatic caps.
- [ ] I verify current limits for my database mode before production.

## References

- [Firestore quotas and limits](https://firebase.google.com/docs/firestore/quotas)
