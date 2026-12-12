# Chapter 019: CRUD Operations Overview

## Learning goal

CRUD stands for Create, Read, Update, and Delete. These are the four basic actions an application performs on Firestore documents. This chapter gives you a safe mental model before the next chapters explore each operation in code.

## A document lifecycle

Imagine a task app. A user creates a task, opens it, changes its title, and eventually removes it:

    Create: tasks/task-1 = { title: "Read notes", done: false }
    Read:   fetch tasks/task-1 or query a list of tasks
    Update: set done = true
    Delete: remove tasks/task-1

Each operation targets a document reference or query. A successful write may also trigger listeners, backend functions, or application state updates.

## Create: choose a new location

For a new record, choose either a generated document ID or a stable, intentional ID. Use the SDK's document-writing helper with the target path. Decide which fields are required and set a consistent shape from the start:

    title: "Read notes"
    done: false
    createdAt: server timestamp
    ownerId: authenticated UID

Client-provided fields must be validated by rules or trusted server code. For prices, permissions, roles, or other sensitive values, do not trust arbitrary client input.

## Read: get one document or run a query

A one-document read is useful when you know the path. A query read is useful for a list, such as tasks owned by a user. Reads return snapshots; check whether the document exists before accessing its data.

The returned data may be stale immediately after the read if another client writes. If the screen should update as changes happen, consider a realtime listener and manage its lifecycle deliberately.

## Update: change only intended fields

An update typically changes named fields without replacing the full document. Updating `done` should not accidentally erase `title` or `createdAt`. Nested maps and arrays require particular care: replacing a whole map or array can replace values you meant to preserve.

Some APIs fail if the document does not exist; others can create or merge depending on the operation options. Know the semantics of the method you call.

## Delete: consider the entire data lifecycle

Deleting a document removes that document, but it does not necessarily delete subcollection documents, files in object storage, or copied data elsewhere. Plan cleanup, retention, and audit behavior. For sensitive deletion requirements, verify that backups, exports, logs, and derived copies are handled according to policy.

## Writes, errors, and asynchronous behavior

Most client SDK operations are asynchronous. Await them or handle their promises so the UI can show success and failure states correctly:

    try:
      save the task
      show success
    catch error:
      explain the failure and allow retry

Common causes of failure include missing permissions, invalid data, network errors, wrong paths, and quota or index requirements. Do not swallow errors silently.

## Security is checked for every operation

Security rules decide whether an authenticated client operation is allowed. Hiding a button in the UI does not secure a write. A query must be shaped so its possible results satisfy the rules; rules do not filter unauthorized rows out of a result set.

Server SDKs have a different trust model and use server identity/IAM rather than the mobile/web rules path in the same way. Keep privileged credentials on trusted servers, not in client applications.

## Example: safe task creation flow

Conceptual client flow:

    1. Read the signed-in user's UID.
    2. Validate that title is not empty and has an allowed length.
    3. Build a reference in the intended tasks collection.
    4. Write title, done=false, ownerId, and createdAt.
    5. Show a pending state until success or failure is known.

The rule should independently verify that `ownerId` matches the authenticated user and that the allowed fields and types are valid.

## Exercises with answers

### Exercise 1

What does CRUD stand for?

**Answer:** Create, Read, Update, and Delete.

### Exercise 2

If you update only a task's `done` field, what should happen to `title`?

**Answer:** It should remain unchanged. Use an update operation targeting only the intended field.

### Exercise 3

Does deleting a parent document guarantee its subcollection documents disappear?

**Answer:** No. Plan explicit recursive cleanup or retention behavior.

### Exercise 4

Is hiding an admin button enough to prevent an unauthorized user from writing admin data?

**Answer:** No. Enforce authorization in security rules for client operations or trusted server-side authorization for privileged operations.

### Exercise 5

Why should the app handle write errors instead of assuming every write succeeds?

**Answer:** A write can fail due to permission, connectivity, invalid data, or other errors. The UI needs to communicate failure and support an appropriate retry.

### Exercise 6

What should a list query do if the screen only needs the newest 20 records?

**Answer:** Order by a suitable timestamp and apply a limit, then paginate when the user requests more.

## Solved challenge: map a note editor to CRUD

**Challenge:** A user creates a note, opens it, edits its text, then deletes it. Describe the Firestore actions and one important security check for each.

**Solution:**

    Create: write a note document with ownerId matching the signed-in UID.
    Read: get the note only if its owner is authorized.
    Update: allow the owner to change note text while preserving ownerId and createdAt.
    Delete: allow the owner to delete the note and decide whether related attachments/comments need cleanup.

Rules should verify ownership and allowed fields on create/update, and the application should handle missing documents and rejected writes. If attachments exist in file storage, deleting the Firestore note alone is not sufficient cleanup.

## Chapter checklist

- [ ] I can identify create, read, update, and delete operations.
- [ ] I understand the difference between a document read and a query.
- [ ] I update only intended fields and understand method semantics.
- [ ] I plan cleanup beyond deleting one document.
- [ ] I handle asynchronous errors and enforce access outside the UI.

## References

- [Add and manage data](https://firebase.google.com/docs/firestore/manage-data/add-data)
