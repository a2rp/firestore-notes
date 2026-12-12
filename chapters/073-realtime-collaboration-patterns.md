# Chapter 073: Real-Time Collaboration Patterns

## What you will learn

This chapter shows how to build collaborative features with Firestore listeners. You will model shared workspaces, distinguish durable data from temporary presence, prevent lost updates, scope listeners, and decide when a real-time database pattern needs a more specialized collaboration system.

## 1. What real-time collaboration means

In a collaborative application, several people can view or change related data. A real-time listener can notify clients when documents matching a query change. This is useful for shared task boards, team dashboards, collaborative status, and chat.

Real-time delivery does not by itself solve collaboration. You still need to decide:

- who may read or write each record;
- how simultaneous edits are resolved;
- whether an update is durable or temporary;
- which changes should be shown to every connected user;
- how to keep queries and listeners small enough for the product.

## 2. Separate durable content and ephemeral presence

Durable content is information the application must preserve, such as a task title, comment, or workspace setting. Ephemeral state is temporary, such as “currently viewing this board” or a typing indicator.

Example durable structure:

    workspaces/{workspaceId}
    workspaces/{workspaceId}/members/{uid}
    workspaces/{workspaceId}/tasks/{taskId}
    workspaces/{workspaceId}/comments/{commentId}

Example temporary presence concept:

    workspaces/{workspaceId}/presence/{uid}
      lastSeenAt: Timestamp
      state: "active"
      currentTaskId: "task-7"

Treat presence as approximate. A laptop can lose power without sending a graceful “offline” update. Use a heartbeat or expiration time and consider the user inactive when the signal becomes stale. Do not use a presence document as proof of identity or authorization.

## 3. Keep listeners narrow

Attach a listener to the smallest useful query. Instead of listening to every task in the product, listen to the current workspace and a bounded page of relevant tasks. Narrow queries reduce the initial snapshot, data transfer, client rendering, and change processing.

A listener has an initial synchronization step and then receives matching changes. Repeatedly tearing down and recreating listeners can cause repeated initial reads. Keep a listener alive for the screen or service that genuinely needs it, and unsubscribe when that owner no longer exists.

Avoid attaching one listener per row if one query listener can serve the screen. Conversely, avoid one giant listener that tracks unrelated, high-churn content. Measure listener count and query latency.

## 4. Design for simultaneous edits

Suppose two users open the same task. User A changes its title; User B changes its due date. If each sends a full document replacement based on an old copy, one change can overwrite the other. Prefer targeted field updates when the fields are independent.

For conflicting edits to the same field, choose a product policy:

- last-write-wins may be acceptable for a simple preference;
- a transaction can verify a version before saving;
- a revision history can preserve earlier states;
- an explicit conflict screen can ask a user to choose;
- an operation log or specialized CRDT-style model may be needed for simultaneous rich-text editing.

Firestore's basic document listener is not a character-by-character collaborative editor. For a shared paragraph edited concurrently, storing one full text field and replacing it can lose work. Use a purpose-built collaboration algorithm or service if that requirement is central.

## 5. Transactions and conflict checks

For a state change with an invariant, store a revision number:

    tasks/{taskId}
      title: "Prepare lesson"
      revision: 12

An update can read the current revision, confirm it matches the version the editor saw, and then write the change while incrementing the revision. If another user changed it, the transaction retries or the app can show a conflict. SDK transactions may retry, so transaction callbacks should not perform non-idempotent external side effects such as sending email.

For operations that do not conflict, use narrow updates. A comment is usually a new document rather than a rewrite of one shared workspace document:

    workspaces/{workspaceId}/comments/{commentId}
      authorUid: "user-8"
      body: "I updated the draft."
      createdAt: Timestamp

This keeps the parent document from becoming a write hotspot and lets the app paginate comments.

## 6. Security for shared data

Authentication proves who the user is; rules and backend logic determine whether they belong to the workspace and what role they have. A listener is not a special security bypass: each request and result must remain authorized.

Rules should verify membership at the workspace boundary and validate allowed fields for the user's role. For example, a viewer might read tasks but not update them, while an editor can change task fields. Prevent clients from changing workspace IDs, authorship, or server-managed timestamps.

Trusted backend libraries bypass Firestore Security Rules and use IAM. Any server endpoint that writes on behalf of a user must perform membership and role checks itself.

## 7. Offline collaboration

Users may edit offline and reconnect later. The UI should distinguish local pending edits from server-confirmed edits. Two devices can change the same document before either sees the other's write. Decide whether to merge, reject stale edits, or expose conflicts.

An offline cache is useful for continuity but can contain stale membership or permissions. Sensitive actions should be checked by trusted current server state before they are finalized. A stale cache should not grant a user continued workspace access after their membership has been revoked.

## 8. Model activity streams carefully

An activity stream can append one document per event and listen to a recent, ordered page. Each event should be small, include a trusted timestamp, and identify the workspace. Paginate older activity rather than listening to the entire history.

High write volume can make listeners slower, particularly when a query watches a broad, high-churn collection. Keep datasets small, avoid giant writes, ramp traffic gradually, and load-test the actual query. A listener is usually preferable to frequent polling for a modest stream of changes, but a stream with extremely high event volume may need sampling, batching, or a different delivery design.

## 9. Example flow: shared task update

1. A member opens a workspace and subscribes to a bounded task query.
2. Rules verify that the member can read that workspace.
3. The member changes only `status` on one task.
4. Rules verify that the role can update status and that protected fields remain unchanged.
5. The listener receives the resulting snapshot and updates the screen.
6. The UI displays pending state until the server confirms the change.
7. When the member leaves the workspace, the app removes the listener and clears tenant-scoped view state.

## Exercises with answers

### Exercise 1

Why should presence be treated as approximate rather than a reliable online/offline fact?

**Answer:** A device can disconnect, crash, or lose power without sending a final state update. A stale heartbeat may be the only clue that a user is no longer active.

### Exercise 2

Two users edit different fields on the same document. What can reduce accidental overwrites?

**Answer:** Use targeted field updates instead of replacing the entire document with an old client copy.

### Exercise 3

Why is a Firestore listener alone not enough to implement simultaneous rich-text editing?

**Answer:** A listener delivers document changes but does not merge concurrent character-level edits. A purpose-built operation log or collaboration algorithm may be needed.

### Exercise 4

Should a comment append rewrite a large workspace document containing every comment?

**Answer:** Usually not. Store each comment as a separate document, then query and paginate the comments collection.

### Exercise 5

What should a client display while an offline edit has not reached the server?

**Answer:** Mark it as local or pending synchronization rather than presenting it as server-confirmed.

### Exercise 6

What should happen to a workspace listener when the user leaves that workspace?

**Answer:** Unsubscribe or dispose it and clear tenant-scoped state as appropriate, so the app does not continue receiving or displaying data outside the active context.

## Solved collaboration challenge

**Challenge:** Design a simple collaborative task board where members see new tasks quickly, comments remain separate, and simultaneous status edits do not silently overwrite a title change.

**Solution:** Store tasks under `workspaces/{workspaceId}/tasks/{taskId}` and comments under a separate comments collection or a task subcollection. Subscribe to a bounded task query for the active workspace and paginate the rest. On a status update, patch only the `status` field. If task edits need conflict detection, add a `revision` field and use a transaction to confirm the version before applying a combined edit; show a conflict when the revision changed. Security Rules verify workspace membership and role, and prevent clients from changing owner or workspace identity fields. The UI shows pending offline changes and server confirmation state. When the user switches workspaces, dispose the old listener. For rich-text simultaneous editing, use a specialized collaboration model rather than replacing one text field.

## Chapter checklist

- [ ] I distinguish durable shared data from temporary presence.
- [ ] I scope listeners to bounded, relevant datasets and clean them up.
- [ ] I use targeted updates or conflict detection for simultaneous edits.
- [ ] I understand basic listeners do not merge rich-text edits automatically.
- [ ] I secure workspace membership in rules and backend endpoints.
- [ ] I show pending offline state and revalidate sensitive actions.

## References

- [Realtime listeners](https://firebase.google.com/docs/firestore/query-data/listen)
