# Chapter 074: Chat and Activity Feed Patterns

## What you will learn

This chapter designs two common features: chat rooms with messages and activity feeds with recent events. You will learn where to store messages, how to keep room summaries small, how to load history, and how to balance real-time reads with write fanout.

## 1. Keep room metadata separate from messages

A chat room can have a small document for stable metadata and a subcollection for messages:

    rooms/{roomId}
      name: "Design team"
      memberIds: ["user-1", "user-2"]
      lastMessageText: "Review the new draft"
      lastMessageAt: Timestamp

    rooms/{roomId}/messages/{messageId}
      authorUid: "user-1"
      body: "Review the new draft"
      createdAt: Timestamp

Do not keep every message in one array inside the room document. The array grows without bound, makes every room update larger, and creates contention when many people send messages. Individual message documents can be queried, paginated, and listened to independently.

Subcollections are useful for hierarchical content, but parent deletion does not automatically remove messages. Include room cleanup in your deletion plan.

## 2. Load the newest messages first

When a user opens a room, load a bounded page of recent messages ordered by timestamp and document ID as a tie-breaker when needed. Use a cursor to fetch older messages as the user scrolls.

Example query idea:

    collection: rooms/{roomId}/messages
    order by: createdAt descending
    limit: 30

The application can reverse the page for chronological display. Do not fetch the room's entire history just to show the latest messages.

A live listener can watch a small, recent window. If older history is loaded separately, keep that history as a one-time page or update it deliberately. Listening to an unbounded message collection creates unnecessary initial reads and client work.

## 3. Use stable message writes

Create a message as a separate document with a trusted author ID and timestamp. Validate that the sender is a room member and that the body has an acceptable shape and size. Avoid allowing a client to write a fabricated `authorUid` or a timestamp far in the past or future if those fields affect security or ordering.

Use a document ID that is unique enough to prevent accidental replacement. Automatic IDs are a practical default for messages. If the client needs retry-safe creation, use a stable idempotency key or message ID associated with one user action, while ensuring the key cannot overwrite another user's message.

## 4. Room summaries and unread counts

The room list often needs a preview of the last message. Storing `lastMessageText` and `lastMessageAt` on the room document can avoid reading every message just to render the list. Update this summary as part of a trusted workflow and consider write contention if many users send messages to one popular room.

Unread counts have more complex semantics. A per-user read position can be stored as `lastReadAt` or `lastReadMessageId` under room membership. Derive unread state by comparing messages after that position, or maintain a carefully designed aggregate if the product requires it. Avoid incrementing one shared unread counter document for every room member and every message without considering contention and correctness.

## 5. Secure room membership

Before allowing a message read or write, verify room membership. A member list stored on the room document can be convenient for a small group. For larger groups, a membership subcollection is easier to manage and can support roles:

    rooms/{roomId}/members/{uid}
      role: "member"
      lastReadAt: Timestamp

Rules should prevent non-members from reading messages and validate message authorship. Server-side message processing must repeat authorization checks because privileged server libraries bypass client Security Rules. Test direct document reads, collection queries, membership removal, and attempts to spoof authorship.

## 6. Activity feed data model

An activity feed is a sequence of small events:

    workspaces/{workspaceId}/activity/{eventId}
      type: "task-completed"
      actorUid: "user-7"
      targetId: "task-91"
      createdAt: Timestamp
      summary: "Completed a task"

Create one event document per meaningful action rather than repeatedly rewriting a large workspace document. Keep event fields small and avoid copying sensitive content into a notification preview.

Query the newest bounded page, then paginate older records with a cursor. If an event is written frequently and `createdAt` is indexed, very high write rates can concentrate on a sequential index range. Measure the workload and use the appropriate index or sharding design if necessary.

## 7. Fanout-on-read and fanout-on-write

There are two common feed strategies:

- **Fanout on read:** store one activity event and query it for each viewer when the feed is opened. This keeps writes simple but may require more complex reads.
- **Fanout on write:** copy an event into each recipient's personal feed. This makes reading fast but multiplies writes, can create large jobs, and needs retry-safe delivery.

For a small workspace, querying workspace activity may be enough. For a personalized home feed, fanout-on-write can help at read time but should be processed with idempotent jobs and bounded batches. A very large audience can make copying one event to every recipient expensive.

## 8. Real-time listeners and costs

A listener receives an initial result set and updates when matching documents change. A long-lived listener on a small recent query can be more efficient than polling repeatedly when updates are moderate. But listeners still incur reads as results are delivered, and reconnects can reload data according to current billing behavior.

Monitor active connections, listener count, initial page size, update volume, and query latency. Detach listeners when a room screen closes. Do not listen to every room's messages for a user who is not viewing those rooms.

## 9. Attachments and message deletion

Store file contents in an object-storage service and place a file reference and safe metadata in the message document. Validate authorization for both the message and the attachment; a hidden Firestore URL alone is not necessarily an access-control design.

If a room or user is deleted, plan cleanup for messages, attachments, thumbnails, and any feed copies. If a message is edited or deleted, decide how activity previews and notification copies are updated. Retention and legal requirements may change whether a message can be removed or must be retained under a policy.

## 10. Exercises with answers

### Exercise 1

Why should messages usually be separate documents instead of one growing array on a room document?

**Answer:** Separate documents avoid an ever-growing parent, allow pagination and individual queries, reduce contention, and make real-time listening more focused.

### Exercise 2

How many messages should the initial chat query generally load for a screen that shows only the latest portion of the conversation?

**Answer:** A bounded page, such as the most recent few dozen messages, sized for the UI and tested in the app. Older history can be fetched with a cursor.

### Exercise 3

What must a message write prove besides having a signed-in user?

**Answer:** The user must be a member with permission to send in that room, and the message fields such as author and body must be valid.

### Exercise 4

What is one benefit and one cost of fanout-on-write feeds?

**Answer:** Reads can be fast because the personalized feed is precomputed; writes and maintenance jobs multiply by the number of recipients.

### Exercise 5

Should a chat screen listen to every message ever sent in a room?

**Answer:** Usually no. Load a bounded recent page and paginate older history. Keep the live listener's result window small.

### Exercise 6

If a message contains an image, where should the image bytes normally live?

**Answer:** In object storage designed for files. Firestore should store a reference and limited metadata, with access control enforced for both resources.

## Solved design challenge

**Challenge:** Design a team chat that shows a recent message preview in the room list and streams new messages while the room is open.

**Solution:** Store room metadata and a small `lastMessageText`/`lastMessageAt` preview in `rooms/{roomId}`. Store each message at `rooms/{roomId}/messages/{messageId}` with `authorUid`, `body`, and a trusted timestamp. The room list listens to a bounded set of room summary documents for rooms the user belongs to. When one room opens, query the newest 30 messages and attach a listener to a bounded recent window or a carefully scoped query for new messages. Use a cursor for older history and detach the listener when leaving. Rules and backend endpoints verify membership and authorship. A trusted write workflow updates the room preview, with idempotency and contention behavior considered. If attachments are added, store them separately and include them in deletion and access-control workflows.

## Chapter checklist

- [ ] I store messages and activity events as separate, small documents.
- [ ] I load a bounded recent page and paginate older history.
- [ ] I protect room reads and writes with membership checks.
- [ ] I understand personalized feed fanout trades more writes for faster reads.
- [ ] I scope and clean up listeners.
- [ ] I plan attachment access and recursive deletion explicitly.

## References

- [Firestore data structure](https://firebase.google.com/docs/firestore/manage-data/structure-data)
