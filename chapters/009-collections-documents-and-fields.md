# Chapter 009: Collections, Documents, and Fields

## The basic hierarchy

Firestore stores data in documents. Documents live inside collections. A document contains fields, and a document can also have subcollections.

The repeating path pattern is:

    collection / document / collection / document

For example:

    users / user-123 / notes / note-456

Here, users is a collection; user-123 is a document; notes is a subcollection; note-456 is a document inside that subcollection.

You cannot place a collection directly inside another collection, and you cannot put a document directly inside another document. The collection/document pattern always alternates.

## What a document contains

A document is a named record with fields and values:

    tasks/task-456
      title: "Prepare a quiz"
      done: false
      priority: 2
      ownerId: "user-123"

The path identifies the document. The fields describe its data. The document ID is not automatically the same as a field named id; if your application needs an id field, choose deliberately whether to store it or derive it from the reference.

## What a collection does

A collection groups documents that have a related purpose:

    tasks
      task-456
      task-789
      task-abc

Documents in a collection are not required to have identical fields because Firestore is schemaless. But consistent field names and value types make queries and rules much easier.

Good consistency:

    tasks/one   -> done: false
    tasks/two   -> done: true

Problematic inconsistency:

    tasks/one   -> done: false
    tasks/two   -> completed: "yes"

The second form makes it harder to query and validate task completion.

## Collections are created by writing documents

You do not create a permanent empty collection by itself. A collection exists in the data view when it has at least one document. If the last document is deleted, the empty collection no longer appears as stored data.

Example: writing a document at tasks/task-456 creates the tasks collection path if it did not exist.

## Document IDs

A document ID is unique within its collection. You can choose a stable ID such as the Auth UID for a one-profile-per-user document, or let the SDK generate an ID for a new independent record.

Use a stable ID when it naturally represents one known entity:

    users/user-123

Use a generated ID for many separate events or tasks:

    tasks/auto-generated-id

Do not use a predictable sequential ID for very high write rates without understanding key distribution and current performance guidance. For normal small apps, choose IDs for clarity and uniqueness; for high scale, follow Firestore key and indexing best practices.

## Fields and nested values

Fields can store strings, numbers, Booleans, timestamps, arrays, maps, and other supported Firestore data types. A map groups related values:

    users/user-123
      displayName: "Mina"
      preferences:
        theme: "dark"
        emailUpdates: false

Use a nested map when values belong together and are usually read or changed with the parent document. Use separate documents when the set grows without bound or needs independent querying.

## Documents should stay focused

A document is often read and written as a unit. Keep data that a screen needs together, but avoid making one document grow without limit or changing constantly because of unrelated users.

Example: task title and completion state may fit together. Thousands of comments generally belong in a separate collection or subcollection rather than an ever-growing array on the task document.

## Document paths and IDs

A document reference points to a particular document path. A collection reference points to a collection. Correct references help prevent accidental writes to the wrong location.

    users/user-123                  document
    users/user-123/notes             collection
    users/user-123/notes/note-456    document

When code accepts a user ID or document ID, validate that it refers to the intended user and path. A well-named path is not itself an access-control rule.

## Exercises with answers

### Exercise 1

In the path projects/project-1/tasks/task-1, which parts are collections and which are documents?

**Answer:** projects is a collection, project-1 is a document, tasks is a subcollection, and task-1 is a document.

### Exercise 2

Can a collection directly contain another collection?

**Answer:** No. Firestore paths alternate between collection and document. A subcollection must be under a document.

### Exercise 3

Do all documents in a collection have to contain identical fields?

**Answer:** No, but using a consistent shape and value type is strongly recommended for predictable queries, rules, and application code.

### Exercise 4

What happens to an empty collection after its last document is deleted?

**Answer:** It does not remain as a standalone stored collection; it disappears from the database data hierarchy.

### Exercise 5

Where should a chat room's growing message history usually live?

**Answer:** In a messages collection or subcollection, not as an ever-growing array inside the room document.

## Solved challenge: design a course hierarchy

**Challenge:** A learning app has courses, lessons within each course, and individual lesson notes for a user. Write one possible Firestore path for each.

**Solution:**

    courses/course-101
    courses/course-101/lessons/lesson-1
    users/user-123/lessonNotes/course-101-lesson-1

This is one possible model. If lesson notes need to be grouped with a course or queried across users, adjust the path to match the screen queries and access rules.

## Chapter checklist

- [ ] I can identify collections, documents, fields, and subcollections in a path.
- [ ] I understand that Firestore paths alternate collection and document.
- [ ] I choose document IDs intentionally.
- [ ] I keep document fields consistent for similar records.
- [ ] I place growing or independently queried data in separate documents.

## References

- [Firestore data model](https://firebase.google.com/docs/firestore/data-model)
