# Chapter 023: Delete Documents and Subcollections

## Learning goal

You will delete an individual Firestore document, understand why deleting a parent does not automatically remove all descendants, and plan safe cleanup for related data.

## Delete one document

In the modular Web SDK, use `deleteDoc` with a document reference:

    import { deleteDoc, doc } from "firebase/firestore";

    const taskRef = doc(db, "tasks", "task-1");
    await deleteDoc(taskRef);

The returned promise resolves when the operation succeeds or rejects with an error. Handle permission failures and network problems. A repeated delete of a path does not restore or modify data; check your application's behavior around missing documents rather than assuming a delete proves what was present before.

## Deleting a parent does not cascade

Suppose the database contains:

    projects/project-9
    projects/project-9/tasks/task-1
    projects/project-9/tasks/task-2

Deleting `projects/project-9` removes that document, but its `tasks` documents are not automatically deleted. Descendants can remain stored even if the parent is gone. This behavior matters for privacy, billing, and later collection-group queries.

## Choose a cleanup strategy

### Recursive deletion from trusted code

Use a trusted server/admin process or a supported recursive-delete operation to enumerate and delete descendants. Client SDKs should not be trusted to perform broad destructive cleanup without authorization and safeguards.

### Mark for deletion and process asynchronously

For large trees, mark the parent as `deleting`, then let a backend job delete children in bounded batches and finally remove the parent. Make the job idempotent so retries are safe. Report progress or provide a retry path if cleanup fails partway through.

### Archive or retain

Sometimes the correct action is to archive the parent or retain child records for audit. Define who can see archived data, how long it remains, and what event causes permanent deletion.

## Related resources are not deleted automatically

Deleting a Firestore document does not automatically delete:

- a file stored in object storage
- copies of the data in another collection
- an external search index or analytics store
- cached data already downloaded to a device
- backups, exports, or logs

Create a deletion checklist for the feature. Sensitive data may require cleanup across multiple systems and retention layers.

## Soft delete versus permanent delete

A soft delete sets a field such as `deletedAt` or `archived: true`, allowing recovery or audit. But soft-deleted records still exist and may remain readable, searchable, billable, or included in exports. Queries and rules must handle them intentionally.

Permanent deletion removes the document from the active database, but backup and retention behavior is separate. Follow the application's privacy policy and applicable retention requirements.

## Protect destructive operations

Before deleting, verify the caller's permission in security rules or trusted server authorization. For an irreversible bulk delete, require an explicit action and consider a dry-run count, audit log, or recovery window. Do not expose an unbounded “delete all” operation to untrusted client parameters.

## Example: delete a user's notes safely

Conceptual workflow:

    1. Verify the authenticated user requested account deletion.
    2. Mark the account for deletion in trusted backend state.
    3. Enumerate notes, subcollections, and associated files.
    4. Delete in bounded, retry-safe batches.
    5. Confirm completion and record a minimal audit result.

The exact cleanup process depends on data volume and retention obligations. A single client-side delete of `users/{uid}` is insufficient if the user's data exists beneath that path or elsewhere.

## Exercises with answers

### Exercise 1

What SDK function deletes one document in the modular Web SDK?

**Answer:** `deleteDoc(documentReference)`.

### Exercise 2

If `projects/project-9` is deleted, are its task subcollection documents automatically removed?

**Answer:** No. Parent deletion does not cascade to subcollections.

### Exercise 3

Does deleting a Firestore document delete a file referenced by its `imageUrl` field?

**Answer:** No. The app or trusted backend must delete the file from its storage service separately.

### Exercise 4

What is a soft delete?

**Answer:** Marking a record with a field such as `archived: true` or `deletedAt` rather than immediately removing it.

### Exercise 5

Why should a large recursive cleanup job be retry-safe?

**Answer:** It may fail partway through or run more than once. Idempotent steps allow it to continue without duplicating harmful side effects.

### Exercise 6

Does marking a document as deleted automatically satisfy a permanent data-erasure request?

**Answer:** No. The record still exists, and copies, files, backups, exports, and retention layers may also need handling.

## Solved challenge: remove a workspace

**Challenge:** A workspace has member documents, project documents, and project task subcollections. Users can request workspace deletion. Outline a safe cleanup approach.

**Solution:**

    1. A trusted backend verifies the requester is an authorized workspace owner.
    2. Set workspace state to "deleting" so new writes are rejected.
    3. Enumerate projects and their tasks; delete tasks in bounded batches.
    4. Delete project documents and membership records.
    5. Delete workspace activity and any associated storage files.
    6. Delete the workspace document after descendants are handled.
    7. Make every stage repeatable, track progress, and report failures for retry.

For large workspaces, process asynchronously instead of making a client wait for every deletion. Keep only audit data allowed by the product's retention policy.

## Chapter checklist

- [ ] I can delete an individual document.
- [ ] I know parent deletion does not cascade to descendants.
- [ ] I account for files and denormalized copies outside Firestore.
- [ ] I distinguish soft deletion from permanent erasure.
- [ ] I protect destructive workflows and make large cleanup retry-safe.

## References

- [Delete data](https://firebase.google.com/docs/firestore/manage-data/delete-data)
