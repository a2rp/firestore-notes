# Chapter 012: Document IDs and Auto IDs

## Learning goal

Every document has an ID within its collection. This chapter explains when to choose that ID yourself, when to let Firestore generate one, and how IDs affect app behavior, privacy, and data organization.

## What is a document ID?

A document path is made from a collection name and a document ID:

    users/user-42
    tasks/task-a8f3

`users` and `tasks` are collection IDs. `user-42` and `task-a8f3` are document IDs. The full path identifies a document; an ID alone is only unique within its collection.

For instance, these two documents can both have ID `item-1` because they belong to different collections:

    books/item-1
    movies/item-1

## Choose a stable ID when it represents a stable identity

Some records have a natural, known identifier. A user profile is often stored at a path based on the authenticated user's UID:

    users/{authUid}

This gives one predictable profile location per account. Repeating the same write to that path updates the same document rather than creating a duplicate profile with a new random ID.

Other examples might include one settings document per user or one public configuration document for a known environment. Do not use an email address as a document ID unless you have carefully considered changes, privacy, normalization, and access control. An authentication UID is usually a better stable identifier.

## Use generated IDs for independent new records

For a new task, message, or event, the application may not have a unique ID yet. The SDK can generate a document reference with an ID before data is written:

    const taskRef = doc(collection(db, "tasks"));
    await setDoc(taskRef, { title: "Practice queries", done: false });

Or an SDK's add-document helper can generate the ID and write in one operation:

    const taskRef = await addDoc(collection(db, "tasks"), {
      title: "Practice queries",
      done: false
    });

The exact method names depend on the SDK. In both examples, keep the returned reference or its ID when the UI needs to navigate to the new record.

Generated IDs are designed to provide uniqueness without your application counting records. Do not assume they encode creation time or sort chronologically; store a timestamp if order by creation time matters.

## Create a document ID before an offline write

Generating a reference first can be useful when the app must know the ID immediately, such as creating an optimistic UI row before the write finishes. The local UI can refer to that ID while the SDK synchronizes the write. Account for offline/error states and avoid displaying an item as permanently saved until the write is confirmed according to your product needs.

## Avoid sequential IDs for high-volume writes

IDs such as `task-1`, `task-2`, `task-3` are easy to read during a tiny demo. At high write rates, sequential keys can concentrate writes in nearby key ranges. Use generated IDs or a deliberate distributed key strategy for high-volume collections, and follow the current Firestore scaling guidance for the workload.

For ordinary low-volume learning projects, clarity matters; for production workloads, understand key distribution and index write patterns before choosing a sequential scheme.

## Do not put secrets in IDs

Document IDs can appear in logs, URLs, screenshots, analytics, and client-visible paths. They are not a secret and do not replace security rules. Avoid embedding passwords, access tokens, private personal data, or information that should not be exposed.

IDs can also be guessable. Rules must check ownership and permissions even if an ID is difficult to guess. Obscurity is not authorization.

## Store an ID field only when useful

An ID is already available from a document reference or snapshot. You can copy it into a field such as `id` for convenient client rendering or export, but it becomes duplicated data and can become incorrect if the document is copied or moved.

Example without duplicate ID:

    const id = snapshot.id;
    const task = snapshot.data();

If storing it is useful, ensure the copied value matches the actual document ID. Never trust a client-supplied `id` field as proof that the caller owns that document.

## Document IDs and subcollections

Each collection has its own namespace. A subcollection path includes the parent document ID:

    users/user-42/tasks/generated-task-id

The task ID only needs to be unique within that user's `tasks` subcollection. If querying tasks across all users, design the collection name and rules for the intended collection-group query.

## Exercises with answers

### Exercise 1

Does the ID `user-42` uniquely identify a document anywhere in the whole database?

**Answer:** No. It is unique within its collection. The full document path, such as `users/user-42`, identifies the location.

### Exercise 2

You need exactly one settings document per authenticated account. What ID strategy fits?

**Answer:** Use the authenticated UID as the stable document ID, for example `users/{uid}/settings/main`, if that matches the chosen data model.

### Exercise 3

You are creating a new chat message and do not already have an ID. What is a suitable strategy?

**Answer:** Let the SDK generate an ID, then store a creation timestamp separately if messages must be ordered by time.

### Exercise 4

Can you sort randomly generated document IDs to get newest-first messages?

**Answer:** No. Store and query an appropriate timestamp field for chronological order.

### Exercise 5

Is a long random-looking document ID a replacement for an ownership rule?

**Answer:** No. IDs are not authorization. Security rules must validate the caller and the requested document.

### Exercise 6

What is the risk of copying a document ID into an `id` field?

**Answer:** The field duplicates the path's ID and may disagree with it if data is copied, imported, or updated incorrectly. Store it only when useful and keep it consistent.

## Solved challenge: choose IDs for a habit tracker

**Challenge:** A habit tracker needs one profile per account, many daily check-ins, and one shared settings record for the app. Choose IDs.

**Solution:**

    users/{authUid}                         stable account profile
    users/{authUid}/checkIns/{generatedId}  independent daily event
    appConfig/public                        stable shared configuration

Use an authenticated UID for a user's unique profile, generated IDs for check-ins unless a calendar date is deliberately the unique key, and a known ID for the singleton configuration. Add a timestamp/date field for ordering and apply rules so users can access only their own records.

## Chapter checklist

- [ ] I know that the complete path, not an isolated ID, locates a document.
- [ ] I choose stable IDs for known singleton records and generated IDs for independent new records.
- [ ] I store timestamps when ordering matters instead of relying on generated IDs.
- [ ] I never put secrets in document IDs or treat IDs as permission checks.
- [ ] I avoid duplicate ID fields unless they provide a clear benefit.

## References

- [Firestore data model](https://firebase.google.com/docs/firestore/data-model)
