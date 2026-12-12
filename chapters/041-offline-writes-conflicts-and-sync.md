# Chapter 041: Offline Writes, Conflicts, and Sync

## Learning goal

Offline-capable apps must explain what is saved locally, what is waiting for the server, and what happens when multiple devices edit the same data. This chapter covers queued writes, conflict choices, and user-visible sync states.

## Local write and server acknowledgement

With client persistence, a write can update local state quickly and synchronize when connectivity returns. A listener may show the local change before the server confirms it. The write promise or snapshot metadata can help distinguish the pending state from a committed result.

Example UI states:

    saved locally, waiting to sync
    syncing
    synced
    sync failed; retry needed

Avoid displaying “uploaded” or “confirmed” before the backend accepts the write.

## Last-write-wins behavior

When multiple changes target the same document, Firestore's offline synchronization commonly follows last-write-wins behavior. If a phone and tablet both edit a profile while disconnected, the later accepted write may replace values from the earlier one for overlapping fields.

This is fine for some preferences, but dangerous for inventory, bank balances, or collaborative text where overwriting someone else's change would be harmful. Choose a data model and conflict policy based on the meaning of the data.

## Reduce conflict risk with smaller updates

Updating only the fields a user changed can reduce accidental overwrites of unrelated fields. It does not resolve conflicts when two devices edit the same field, but it preserves unrelated values more often than replacing the entire document.

Use distinct documents for independently edited records, such as one checklist item per document, instead of storing a whole shared checklist in one large array.

## Transactions are not offline conflict resolution

Transactions coordinate reads and writes with the server and may fail when offline. They can protect a current server-side condition once connected, but they do not provide a magical conflict-free offline transaction. Queue user intent and apply it after reconnecting if the workflow needs server validation.

## Model intent as an operation when needed

For some workflows, store a user action as a separate operation rather than overwriting a shared summary:

    reactions/{reactionId}
      userId: "user-7"
      type: "like"
      createdAt: timestamp

Independent actions can be merged or deduplicated by stable IDs. A trusted backend can compute aggregate state. This pattern is useful when the domain can be represented as events, but it adds data and processing complexity.

## Reconnect and error handling

When a device reconnects:

1. Let the SDK synchronize queued writes.
2. Observe promise completion or metadata to update UI state.
3. Handle permission rejection or validation failures.
4. Refresh server state and surface conflicts where the product requires user choice.
5. Retry only idempotent operations or use stable operation identifiers.

Do not retry a non-idempotent action blindly if it could create duplicate orders, send duplicate payments, or repeat an external side effect.

## Example: collaborative checklist

If each checklist item is its own document, two people can check different items independently:

    lists/list-1/items/item-a: done = true
    lists/list-1/items/item-b: done = true

They are less likely to overwrite an entire shared array. If both users edit the same item title, decide whether last write wins is acceptable or the UI should show a conflict.

## Exercises with answers

### Exercise 1

What does “pending write” mean in an offline-capable client?

**Answer:** The local change is visible or queued but has not yet been acknowledged as committed by the server.

### Exercise 2

What can happen if two offline clients edit the same document field?

**Answer:** One accepted update may overwrite the other according to last-write-wins behavior for conflicting document changes.

### Exercise 3

Does updating a single field guarantee no conflict if two clients edit that same field?

**Answer:** No. It protects other unrelated fields more often, but simultaneous edits to the same field still need a product conflict policy.

### Exercise 4

Should a queued payment be retried blindly after reconnecting?

**Answer:** No. Use a stable idempotency key and a trusted payment workflow to avoid duplicate charges.

### Exercise 5

What is one way to reduce conflicts in a collaborative checklist?

**Answer:** Store each checklist item as its own document instead of rewriting one large array for every change.

### Exercise 6

Can a client transaction complete as an offline transaction?

**Answer:** No. It requires server coordination; offline intent must be handled separately and validated after reconnecting.

## Solved challenge: resilient note editing

**Challenge:** A user edits a note offline on a phone while also editing it on a laptop. Propose behavior that avoids silently claiming both versions merged.

**Solution:** Keep the note's local edit visibly pending and synchronize when online. Store `updatedAt` and optionally an editor/version field, but do not assume timestamps alone resolve conflicts safely. If the same note body changed on both devices, compare the incoming server version with the local base version and either use an explicit “keep mine / use server / copy both” screen or create separate revision documents. Update only changed fields, keep a recoverable draft, and avoid telling the user both edits merged unless the app actually merged their content. For collaborative text, use a dedicated conflict-free editing model rather than simple last-write-wins.

## Chapter checklist

- [ ] I communicate local, pending, synced, and failed write states.
- [ ] I understand last-write-wins can overwrite concurrent changes.
- [ ] I use smaller independently updated documents where appropriate.
- [ ] I use transactions only for online server-coordinated conditions.
- [ ] I make retries idempotent and provide conflict UX for important edits.

## References

- [Offline data](https://firebase.google.com/docs/firestore/manage-data/enable-offline)
