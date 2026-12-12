# Chapter 084: Guided Project — Secure Task Manager

## Project goal

Build a small task manager where signed-in users can create, list, update, and delete their own tasks. Each user must be isolated from every other user. The project combines document modeling, CRUD operations, timestamps, query limits, Security Rules, emulator testing, and a simple production checklist.

## 1. Plan the features

The first version supports:

- signed-in user sees their task list;
- user creates a task with a title;
- user marks a task complete or incomplete;
- user edits the title;
- user deletes a task;
- the newest tasks appear first;
- a page limit prevents loading the whole collection.

Do not add team sharing or admin roles yet. A small initial scope makes the security boundary easier to understand and test.

## 2. Data model

Store tasks under the user's own path:

    users/{uid}/tasks/{taskId}
      title: "Read chapter 1"
      completed: false
      createdAt: Timestamp
      updatedAt: Timestamp

The user ID in the path provides a clear ownership boundary. An automatic document ID is a good default for task IDs. A task document should not contain unnecessary personal data.

The task list query reads only the current user's path, orders by `createdAt` descending, and limits the page. When the user asks for more, use a cursor from the last document. Depending on the exact query, an index may be required; keep it in the repository and deploy it before the application depends on it.

## 3. Create a task

Use the signed-in user's UID to build the collection reference. Never accept an arbitrary user ID from a form or URL and assume it is safe.

Illustrative modular JavaScript:

    import { collection, addDoc, serverTimestamp } from "firebase/firestore";

    async function createTask(db, uid, title) {
      const cleanTitle = title.trim();
      if (cleanTitle.length === 0 || cleanTitle.length > 120) {
        throw new Error("Title must contain 1 to 120 characters.");
      }

      return addDoc(collection(db, "users", uid, "tasks"), {
        title: cleanTitle,
        completed: false,
        createdAt: serverTimestamp(),
        updatedAt: serverTimestamp()
      });
    }

This client-side validation improves the form, but Security Rules must also validate writes because a caller can bypass the UI.

## 4. Read a page of tasks

Illustrative query:

    import {
      collection, query, orderBy, limit, getDocs
    } from "firebase/firestore";

    async function loadFirstPage(db, uid) {
      const tasks = collection(db, "users", uid, "tasks");
      const pageQuery = query(
        tasks,
        orderBy("createdAt", "desc"),
        limit(25)
      );
      return getDocs(pageQuery);
    }

For additional pages, use `startAfter(lastVisibleDocument)` with the same ordering and a limit. Do not use a large offset to skip the earlier pages. Handle an empty collection and documents whose pending server timestamp has not yet resolved.

## 5. Update and delete

Update only the fields the user is allowed to change:

    import { doc, updateDoc, serverTimestamp } from "firebase/firestore";

    await updateDoc(doc(db, "users", uid, "tasks", taskId), {
      completed: true,
      updatedAt: serverTimestamp()
    });

Deleting a task uses the same path construction. Check that the current user is authenticated before starting the operation and handle permission errors in the UI. The database rules remain the security boundary.

## 6. Security Rules

Here is a starter rule set for this project's schema. Review and test it before production:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /users/{userId}/tasks/{taskId} {
          function isOwner() {
            return request.auth != null
              && request.auth.uid == userId;
          }

          function validTask() {
            return request.resource.data.keys().hasAll([
                'title', 'completed', 'createdAt', 'updatedAt'
              ])
              && request.resource.data.keys().hasOnly([
                'title', 'completed', 'createdAt', 'updatedAt'
              ])
              && request.resource.data.title is string
              && request.resource.data.title.size() > 0
              && request.resource.data.title.size() <= 120
              && request.resource.data.completed is bool;
          }

          allow read: if isOwner();

          allow create: if isOwner()
            && validTask()
            && request.resource.data.createdAt == request.time
            && request.resource.data.updatedAt == request.time;

          allow update: if isOwner()
            && validTask()
            && request.resource.data.createdAt == resource.data.createdAt
            && request.resource.data.updatedAt == request.time
            && request.resource.data.diff(resource.data)
                 .affectedKeys().hasOnly(['title', 'completed', 'updatedAt']);

          allow delete: if isOwner();
        }
      }
    }

These rules allow a user to access only the tasks beneath their UID. They require a fixed schema, reject extra fields, keep the original creation timestamp unchanged, and permit updates only to title, completion status, and update time. Rules are not a substitute for careful testing; verify the exact syntax and behavior in the Firestore emulator used by your project.

## 7. Test the rules

Create emulator tests for these cases:

1. Alice creates a valid task under `users/alice/tasks` — allowed.
2. Alice reads her task — allowed.
3. Bob reads Alice's task — denied.
4. A signed-out user creates a task — denied.
5. Alice writes an extra field such as `isAdmin` — denied.
6. Alice changes `createdAt` during an update — denied.
7. Alice changes `completed` and uses a server timestamp for `updatedAt` — allowed.
8. Bob attempts to create under Alice's path — denied.

Run the tests against the same rules file that will be deployed. Do not use an admin or rules-disabled context for the operation you are asserting.

## 8. Handle UI states

The screen should distinguish:

- loading the first page;
- loaded tasks;
- no tasks yet;
- pending offline write;
- permission denied or expired sign-in;
- temporary network failure;
- server-confirmed save.

Show a useful message without exposing raw tokens or document data in logs. If listeners are used instead of one-time reads, remove the listener when leaving the task screen.

## 9. Suggested project structure

    src/
      firebase/
        app.js
        firestore.js
      features/tasks/
        taskRepository.js
        TaskList.js
        TaskForm.js
      tests/
        taskRepository.test.js
        firestore.rules.test.js
    firestore.rules
    firestore.indexes.json
    firebase.json

Keep Firebase initialization in one place. Keep the repository functions responsible for building user-scoped paths so UI components do not assemble arbitrary database paths themselves.

## 10. Exercises with answers

### Exercise 1

Why should the path use the signed-in user's UID instead of a UID typed into a form?

**Answer:** A user-controlled UID could point at another person's data. The app should derive the path from the authenticated identity, and the rules should verify that UID.

### Exercise 2

Why validate the title both in the UI and Security Rules?

**Answer:** UI validation gives immediate feedback, while Security Rules protect the database from direct or modified client requests that bypass the UI.

### Exercise 3

Why keep a page limit on the task list?

**Answer:** It bounds the initial result size, improves responsiveness, and avoids reading the entire collection for one screen.

### Exercise 4

Can Alice set `completed` on Bob's task if she guesses its document ID?

**Answer:** No. The rule compares the authenticated UID with the UID in the path, so Bob's task path fails for Alice.

### Exercise 5

Why does the update rule require `createdAt` to remain unchanged?

**Answer:** Creation time is server-managed metadata. Preventing client changes preserves ordering and prevents users from rewriting the task's history.

### Exercise 6

What does the rule's `hasOnly` check prevent?

**Answer:** It rejects fields outside the expected task schema, such as an unauthorized `role` or `isAdmin` field.

## Solved coding challenge

**Challenge:** Add a “mark complete” operation that can update only the current user's task and cannot change the task title, creation time, or owner path.

**Solution:** Build the reference using the current authenticated user's UID and the task ID from the task list. Call `updateDoc` with only `completed: true` and `updatedAt: serverTimestamp()`. The Security Rule checks that the UID in the path equals `request.auth.uid`, validates the full resulting task document, requires `createdAt` to remain unchanged, and permits only `title`, `completed`, and `updatedAt` to change. The operation does not send title or owner fields. Add an emulator test that succeeds for the owner, fails for another user, and fails if the request attempts to modify `createdAt` or add `ownerUid`.

## Chapter checklist

- [ ] I can create, list, update, and delete tasks under the signed-in user's path.
- [ ] I use pagination and avoid loading the full collection.
- [ ] I validate input in both UI code and Security Rules.
- [ ] I prevent cross-user reads and writes and protect server-managed fields.
- [ ] I test both allowed and denied cases in the emulator.
- [ ] I handle loading, empty, offline, and error states clearly.

## References

- [Firestore data model](https://firebase.google.com/docs/firestore/manage-data/structure-data)
