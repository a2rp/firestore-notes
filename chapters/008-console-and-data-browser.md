# Chapter 008: Firestore Console and Data Browser

## What the console is for

Firebase Console provides a visual view of project settings and Firestore data. It is useful for learning the collection/document structure, inspecting a test record, and checking database configuration.

The console does not replace application code, Security Rules, automated tests, or production change review. A console edit can change real data immediately.

## 1. Confirm the active project

Before looking at data, read the project name and project ID in the console. If you have several environments, switch to the development project first.

Keep a simple mapping:

    Study Planner Dev -> study-planner-dev-7f3a
    Study Planner Prod -> study-planner-prod-2a91

These are examples. Verify the actual IDs used by your app and CLI. Never assume the selected project based on a browser tab name.

## 2. Open the Firestore data view

In the Firebase Console, open the Firestore area and select the Data view. The interface can change, but the basic hierarchy remains:

    database
      collection
        document
          fields
          subcollections

You can expand a collection to view documents, open a document to inspect its fields, and view nested subcollections when present.

## 3. Add a sample collection and document

In a development database, create a collection named tasks and a document with an ID such as task-demo-1.

Example fields:

    title: "Try the Firestore console"
    done: false
    priority: 1
    ownerId: "demo-user-1"

Choose the correct field types. The word false should be a Boolean, not the text string "false". The priority should be a number, not a string like "1".

The collection and document become part of the database when data is written. You do not create an empty collection independently from its documents.

## 4. Edit and delete test data

For learning, change the title, toggle the done Boolean, and inspect the result. Delete only the demo document when finished.

Console edits do not pass through your app's client Security Rules in the same way as a user's client request. A project administrator can modify data through privileged console access. Therefore, a console edit is not proof that a client rule allows the same action.

For a real product, make important changes through the application or a controlled server workflow so validation, audit, and related side effects are applied consistently.

## 5. Inspect subcollections and parent records

Open a document that has a subcollection, such as:

    rooms/room-1/messages/message-1

The console lets you navigate this path visually. Remember that a subcollection can exist even if the parent document has been deleted. Removing a parent document does not automatically delete all descendants.

## 6. Use the console for rules and indexes carefully

The Firestore console includes views for Security Rules and indexes. It helps you inspect deployed configuration and see whether an index is building or ready.

Treat the console as a deployment surface: editing production rules can change access immediately. Prefer source-controlled rules and index definitions deployed through a reviewed process. Test security rules in the Emulator Suite before publishing.

## 7. Verify app and console are using the same database

If the console does not show a record created by your app, check:

- the app's Firebase project ID;
- the Firestore database ID;
- the collection and document path;
- whether the write succeeded or returned an error;
- whether you are looking at development or production.

Example: the app writes to study-planner-dev while the browser console is open to study-planner-prod. The write can succeed and still appear “missing” from the selected console project.

## 8. Keep demo records clearly labeled

Use IDs and field values that make test data easy to recognize:

    ownerId: "demo-only"
    title: "DELETE-ME after console practice"

Do not use a real person's name, email, or private content in shared development projects.

## Exercises with answers

### Exercise 1

What should you verify before editing a document in the console?

**Answer:** Confirm the correct Firebase project and database, and verify that the record is safe to change—prefer a clearly labeled development test record.

### Exercise 2

Does editing a document in the console prove a signed-in client can edit it?

**Answer:** No. Console users have privileged project access; client requests are evaluated by Security Rules.

### Exercise 3

The app wrote a task, but you cannot find it in the console. Name two things to check.

**Answer:** Check the app's project ID and database ID, then inspect the collection/document path and write result. Also confirm the console is on the same environment.

### Exercise 4

If you delete a parent document in the console, should you assume its subcollection is deleted?

**Answer:** No. Subcollection documents may remain and must be deleted through an explicit cleanup process.

### Exercise 5

Why should production rule edits go through review?

**Answer:** A rule edit can immediately allow or block real access. Review and tests reduce the chance of exposing data or breaking app operations.

## Solved challenge: inspect a missing task

**Challenge:** A developer says a task write succeeded, but the console appears empty. Give a safe investigation sequence.

**Solution:**

    read the project ID in the application configuration
    read the project ID and database ID in the open console
    compare the exact collection and document path
    inspect the app's write promise/result and safe error logs
    query the development project rather than switching randomly between projects
    use a clearly labeled demo record if a new test is needed
    do not weaken rules or edit production data just to make the record appear

## Chapter checklist

- [ ] I confirm the project and database before viewing or editing.
- [ ] I can navigate collections, documents, fields, and subcollections.
- [ ] I know that console access is privileged and differs from client rules.
- [ ] I know deleting a parent document does not delete descendants.
- [ ] I use test records in development and source control for production changes.

## References

- [Firebase console](https://firebase.google.com/docs/projects/learn-more)
