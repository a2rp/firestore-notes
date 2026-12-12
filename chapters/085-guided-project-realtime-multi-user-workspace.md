# Chapter 085: Guided Project — Real-Time Multi-User Workspace

## Project goal

Build a collaborative workspace where members can see shared tasks update in real time. Owners manage membership, editors manage tasks, and viewers can read. Members can add comments. The project combines tenant isolation, role-based access, listeners, pagination, data validation, safe invitation handling, and emulator tests.

## 1. Define roles and behavior

For this project, use these roles:

- **owner:** manage workspace settings and membership; create, edit, and delete tasks;
- **editor:** create and edit tasks; add comments; cannot change membership;
- **viewer:** read tasks, activity, and comments; cannot write;
- **commenter:** read and add comments; cannot edit tasks.

Write this matrix before building the UI. The UI may hide unavailable buttons, but Security Rules must enforce the same permissions for direct requests.

## 2. Data model

Use a workspace path as the tenant boundary:

    workspaces/{workspaceId}
      name: "Product Team"
      createdBy: "user-1"
      createdAt: Timestamp
      updatedAt: Timestamp

    workspaces/{workspaceId}/members/{uid}
      role: "editor"
      joinedAt: Timestamp

    workspaces/{workspaceId}/tasks/{taskId}
      title: "Review onboarding"
      status: "open"
      assigneeUid: "user-2"
      createdBy: "user-1"
      createdAt: Timestamp
      updatedAt: Timestamp

    workspaces/{workspaceId}/tasks/{taskId}/comments/{commentId}
      authorUid: "user-2"
      body: "I added notes to the draft."
      createdAt: Timestamp

    workspaces/{workspaceId}/activity/{eventId}
      type: "task-created"
      actorUid: "user-1"
      targetId: "task-7"
      createdAt: Timestamp

Membership documents are scoped to the workspace, so one user can be an editor in one workspace and a viewer in another. Keep each task and comment as a separate document. Avoid storing all activity in one growing array.

## 3. Create a workspace safely

When a user creates a workspace, the application needs both the workspace document and its owner membership. Use a trusted backend workflow or a carefully tested atomic write and rules design so the creator cannot end up with a workspace they cannot manage.

After creation, invitations should go through a trusted operation that verifies the inviter is an owner, validates the recipient, and assigns the intended role. Do not let any signed-in client write arbitrary membership documents. Membership is the authorization boundary for every other workspace path.

## 4. Query tasks and activity

When a member opens a workspace, load a bounded task page with the chosen filters and ordering. For example:

    collection: workspaces/{workspaceId}/tasks
    filter: status equals "open"
    order by: updatedAt descending
    limit: 25

Use a cursor to load more tasks. The exact compound query may require a composite index; keep that definition under version control and deploy it before the feature.

For the task board, attach a listener to the bounded active query. For activity, listen to a small recent page and paginate older events. Remove both listeners when the user leaves the workspace or loses the active session. Do not subscribe to every workspace the user has ever joined.

## 5. Real-time updates and conflict behavior

An editor updates only the intended task fields. If two users edit the same title, choose a conflict policy. A simple project can use last-write-wins and show the latest value. A more careful workflow can store a `revision` number and use a transaction to reject an update based on an old revision.

For a task status change, a targeted update avoids replacing the entire document:

    update task:
      status = "done"
      updatedAt = server timestamp

The listener then updates each connected member's view. Show pending-write state until the server confirms the update. A listener delivers changes; it does not merge simultaneous rich-text edits into one correct result.

## 6. Example Rules structure

The following is a learning sketch of membership and role checks. It must be completed for your exact schema, tested in the emulator, and reviewed before production:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /workspaces/{workspaceId} {
          function signedIn() {
            return request.auth != null;
          }

          function memberPath() {
            return /databases/$(database)/documents/workspaces/$(workspaceId)/members/$(request.auth.uid);
          }

          function isMember() {
            return signedIn() && exists(memberPath());
          }

          function role() {
            return get(memberPath()).data.role;
          }

          allow read: if isMember();

          match /members/{memberUid} {
            allow read: if isMember();
            // Use trusted backend logic for invitations and role changes.
            allow write: if false;
          }

          match /tasks/{taskId} {
            allow read: if isMember();
            allow create: if isMember()
              && role() in ['owner', 'editor']
              && request.resource.data.createdBy == request.auth.uid
              && request.resource.data.title is string
              && request.resource.data.title.size() > 0
              && request.resource.data.title.size() <= 160
              && request.resource.data.status in ['open', 'in-progress', 'done'];
            allow update: if isMember()
              && role() in ['owner', 'editor']
              && request.resource.data.diff(resource.data)
                   .affectedKeys().hasOnly(['title', 'status', 'assigneeUid', 'updatedAt']);
            allow delete: if isMember() && role() == 'owner';

            match /comments/{commentId} {
              allow read: if isMember();
              allow create: if isMember()
                && role() in ['owner', 'editor', 'commenter']
                && request.resource.data.authorUid == request.auth.uid
                && request.resource.data.body is string
                && request.resource.data.body.size() > 0
                && request.resource.data.body.size() <= 2000;
              allow update, delete: if isMember()
                && (role() == 'owner'
                    || resource.data.authorUid == request.auth.uid);
            }
          }

          match /activity/{eventId} {
            allow read: if isMember();
            allow write: if false;
          }
        }
      }
    }

The sketch intentionally leaves membership and activity writes to trusted code. If a server client library writes those paths, remember that it bypasses Security Rules, so the backend must verify the caller's role and validate the write itself. Also check rule access-call limits and test realistic compound queries.

## 7. Write activity safely

Activity events can be created in trusted server code after a task mutation. The write should be retry-safe. One option is to derive a stable event ID from the action ID, then write the event once. If a trigger can run again, it should detect the existing event instead of producing duplicates.

Activity should not be the sole source of truth for task state. The task document is authoritative; activity explains what happened. If event creation fails, decide whether the task update can still succeed and how a retry fills the activity gap.

## 8. Emulator test plan

Create synthetic users and membership records in the emulator:

- owner in workspace A;
- editor in workspace A;
- viewer in workspace A;
- commenter in workspace A;
- user who belongs only to workspace B;
- signed-out context.

Test the access matrix:

1. All four members read workspace A tasks.
2. Editor updates a task title; viewer is denied.
3. Commenter adds a comment; viewer is denied.
4. Non-member from B reads A — denied.
5. Client attempts to write a membership role — denied.
6. Client attempts to change task `createdBy` — denied.
7. Activity write from a client — denied.
8. Owner can delete a task; editor cannot.

Run tests in CI with the emulator and a demo project ID. Also test direct path reads and list queries. After role revocation, verify that future server and client requests are denied; do not rely on a stale local screen to make authorization decisions.

## 9. Release and operating checklist

1. Deploy indexes to staging and wait until ready.
2. Deploy Rules and verify each role's expected access.
3. Run task, comment, and activity smoke tests.
4. Release the application to staging and verify listener cleanup.
5. Deploy to production through the reviewed pipeline.
6. Monitor permission denials, query latency, listener count, reads, and write contention.
7. Keep a membership-change and workspace-deletion runbook.

## 10. Exercises with answers

### Exercise 1

Why store membership under `workspaces/{workspaceId}/members/{uid}` instead of one global role on the user profile?

**Answer:** A user's role can differ per workspace. Membership under the workspace path models that relationship directly.

### Exercise 2

What is the risk of letting any member write documents in the `members` subcollection?

**Answer:** A member could grant themselves or another user an owner role. Membership changes should be restricted to trusted owner-authorized logic.

### Exercise 3

Should activity events be the source of truth for whether a task is done?

**Answer:** No. The task document should hold current state. Activity records describe changes and may be delayed or retried.

### Exercise 4

Why should a listener watch only the current workspace's bounded task query?

**Answer:** It limits initial data, updates, reads, and client work, and avoids exposing or processing irrelevant workspaces.

### Exercise 5

What must a backend do before using an Admin SDK to add a member?

**Answer:** Authenticate the requester, verify that they are an owner in that workspace, validate the invited UID and role, and then perform the write using a least-privilege trusted identity.

### Exercise 6

How should the system respond if a workspace member is revoked while their app is open?

**Answer:** Future requests should be denied based on current membership. The app should handle listener errors or access loss, stop displaying protected data, and clear relevant cached view state.

## Solved project challenge

**Challenge:** Build a workspace board where a viewer can see tasks update live but cannot change task status, and an editor can change status. Show the data model, listener, authorization approach, and tests.

**Solution:** Store tasks at `workspaces/{workspaceId}/tasks/{taskId}` and roles at `workspaces/{workspaceId}/members/{uid}`. The client queries a bounded task page and subscribes to updates for the selected workspace. Rules verify membership for reads, permit task updates only for `owner` or `editor`, validate `status` against allowed values, and restrict which fields may change. The UI hides the status control for viewers, but the Rules are the enforcement layer. A trusted backend is used for membership changes and verifies the caller's owner role because server SDKs bypass Rules. Emulator tests assert that an editor can update status, a viewer's direct update is denied, a non-member cannot read, and a member cannot change their role. CI runs these tests before staging and production deployment. The listener is detached when the user leaves the workspace, and monitoring tracks permission errors and update latency.

## Chapter checklist

- [ ] I can explain the workspace and membership data model.
- [ ] I assign roles per workspace and restrict membership changes.
- [ ] I use bounded real-time listeners and cursor pagination.
- [ ] I validate fields and role permissions in Security Rules.
- [ ] I repeat authorization checks in trusted server code.
- [ ] I test every role and cross-workspace denial in the emulator.
- [ ] I monitor the release and have cleanup and membership runbooks.

## References

- [Listen to realtime updates](https://firebase.google.com/docs/firestore/query-data/listen)
