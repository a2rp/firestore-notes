# Chapter 002: What Cloud Firestore Is

## A plain-language definition

Cloud Firestore is a managed, NoSQL document database. Your application stores information as documents. Documents live inside collections. An app can ask Firestore for a document, query a set of documents, listen for changes, and write updates.

Managed means Google operates the database infrastructure. You still choose a data model, configure access, plan indexes, and understand usage and billing.

## A document example

A study task could be stored as one document:

    title: "Review document paths"
    done: false
    priority: 2
    createdAt: timestamp
    labels: ["database", "practice"]

That document belongs to a collection such as tasks. The collection groups similar records. A document has an ID that distinguishes it from other documents in the collection.

Think of a document as a small record, not as a whole application database. Firestore is designed for many individual documents that can be requested independently.

## How an app talks to Firestore

A simplified request has these parts:

1. The app creates a reference to a database, collection, or document.
2. The app builds a read or write operation.
3. Firebase identifies the app request and, when configured, its signed-in user.
4. Firestore checks the request against Security Rules for client SDK access.
5. Firestore returns allowed data or an error.

For a trusted server using the Admin SDK, authorization is handled differently: server credentials use Google Cloud IAM and the server must perform its own user-level checks. A server credential is powerful and must never be embedded in client code.

## Why developers use it

Firestore can be a good fit when an app needs:

- structured documents with fields;
- indexed filtering and sorting;
- realtime listeners for changing data;
- client SDKs for common app platforms;
- offline-friendly behavior on supported SDKs;
- rules that enforce user-scoped access;
- managed scaling without operating database servers.

Example: a task screen can query the signed-in user's unfinished tasks and subscribe to changes. If another authorized device completes a task, the current screen can receive an updated snapshot.

## What “NoSQL” does and does not mean

NoSQL means Firestore does not organize data as relational SQL tables with joins and a fixed schema. It does not mean there are no rules, no structure, or no query planning.

Firestore allows documents in the same collection to have different fields. Still, a consistent shape makes queries, rules, and application code easier to reason about.

Firestore does not provide a general SQL join operation for client queries. If a screen needs data from related records, you may issue multiple reads, duplicate a small amount of display data, or redesign the document model. Each choice has tradeoffs.

## Realtime is a feature, not a requirement

An app can make a one-time read when a screen opens. It can also create a snapshot listener for updates. Listeners are useful for chat or collaborative status, but they continue to produce reads and need a lifecycle. Remove a listener when it is no longer needed.

Use one-time reads for information that does not need continuous updates. Choose realtime only when the user experience benefits from it.

## Firestore is not the whole backend

Firestore stores and serves data. Authentication establishes user identity. Security Rules control client access. Cloud Functions can perform trusted server work. Cloud Storage stores files. App Check can help protect supported resources from abuse. These services solve different problems and can be combined.

For example, a profile app could keep a profile document in Firestore, the avatar image in Storage, sign-in in Authentication, and profile access checks in rules for each service.

## When another tool may fit better

A relational database may be a better fit for complex relational reports, joins, or strongly structured business data. Realtime Database may fit a synchronized JSON tree or a feature with different realtime characteristics. Cloud Storage is for file objects, not document queries. Search-specific requirements may call for a search service rather than trying to make a normal database query behave like full-text search.

Choose based on access patterns, consistency needs, platform support, operational skills, and cost—not only on a product label.

## Exercises with answers

### Exercise 1

In Firestore, what is the basic unit that contains fields and values?

**Answer:** A document. A document has a unique ID within its collection.

### Exercise 2

Does using a managed database mean you can ignore access control?

**Answer:** No. You still need Security Rules for client SDKs and suitable IAM plus application-level checks for trusted server code.

### Exercise 3

Should every screen use a realtime listener?

**Answer:** No. Use a listener only when continuously receiving updates improves that screen. A one-time read may be simpler and use fewer ongoing resources.

### Exercise 4

Does NoSQL mean documents should have random fields and inconsistent types?

**Answer:** No. Firestore permits flexible document shapes, but consistency helps query, validate, and maintain data.

### Exercise 5

Where should an avatar image usually be stored: in a Firestore text field or in Cloud Storage?

**Answer:** Store the file in Cloud Storage and keep a path or relevant metadata in Firestore. This keeps the document focused on queryable record data.

## Solved challenge: choose a Firestore feature

**Challenge:** A classroom app shows a student's own assignments. When the teacher changes an assignment, the student's open screen should update. Suggest the Firebase pieces.

**Solution:**

    use Authentication to identify the student and teacher
    store assignments as Firestore documents with class ownership fields
    use Security Rules to permit only class members to read and authorized teachers to edit
    query assignments for the student's class
    use a snapshot listener on the open assignment screen
    remove the listener when the student leaves the screen
    test student, teacher, and unrelated-user access in the emulator

The listener provides live updates, while Authentication and Rules decide who may access them.

## Chapter checklist

- [ ] I can explain documents and collections in simple terms.
- [ ] I understand that managed hosting does not remove the need for data modeling and security.
- [ ] I can distinguish a one-time read from a realtime listener.
- [ ] I know Firestore is one service among several Firebase services.
- [ ] I can name a case where a relational database or search service may fit better.

## References

- [Cloud Firestore overview](https://firebase.google.com/docs/firestore)
