# Chapter 013: Plan a Firestore Data Model

## Learning goal

You will learn a practical way to design collections and documents from the screens and actions your application needs. Good modeling starts with user-visible questions, not with copying a relational table layout without considering how Firestore reads data.

## Start from the application questions

Write down what users must see and do. For a simple task app, the questions might be:

- Show my most recent tasks.
- Show only incomplete tasks.
- Open a task and see its description.
- Mark a task complete.
- Show the task owner's display name.

Each question implies a read or write pattern. A document should contain the fields needed for common screens together, while independently growing data may belong in another collection.

## Step 1: list entities and relationships

Identify the main things in the product: users, tasks, projects, comments, messages, and so on. Then describe their relationships in plain language:

    One user owns many tasks.
    One project has many members.
    One task may have many comments.

This is a starting point. Firestore can represent relationships with document paths, references, and copied fields. Choose based on how data is queried and changed.

## Step 2: write the screen queries

For each screen, describe the collection, filter, sort order, and required fields. Example:

    My task list:
      collection: tasks
      filter: ownerId == current user
      sort: createdAt descending
      fields shown: title, done, createdAt

This suggests each task document stores `ownerId`, `createdAt`, `title`, and `done` so a query can filter and render the list without first reading each user's profile.

## Step 3: choose paths and document shapes

One simple model is:

    users/{userId}
      displayName: "Mina"

    tasks/{taskId}
      ownerId: "user-7"
      title: "Practice data modeling"
      done: false
      createdAt: timestamp

A top-level `tasks` collection makes it easy to query all tasks by owner, if the required indexes and security rules support that query. Another design is `users/{userId}/tasks/{taskId}`, which naturally scopes paths beneath a user. Neither model is universally best; choose based on cross-user queries, ownership rules, and lifecycle needs.

## Step 4: decide what to embed and what to separate

Embedding means placing small related data inside a document, often as a map or array. It is convenient when the values are bounded and commonly read together.

    tasks/task-1
      title: "Book a room"
      reminder:
        enabled: true
        hour: 9

Separate documents work better when items grow, need their own queries or permissions, or change independently:

    tasks/task-1/comments/comment-1
    tasks/task-1/comments/comment-2

Avoid unlimited arrays of comments on one task. Each update would rewrite a growing document and loading the task could fetch data the screen does not need.

## Step 5: decide where duplication helps

Suppose every task list needs the owner's display name. You may copy `ownerName` into each task so the list can render in one query. This is denormalization: some data is stored more than once for simpler or faster reads.

The tradeoff is consistency. If Mina changes her name, the application may need to update copied names or tolerate old names in past tasks. Copy only fields whose update policy you understand. Keep a canonical user profile as the source of truth.

## Step 6: plan queries, indexes, and rules together

For each query, ask:

1. What collection or collection group is read?
2. What filters and sort order are required?
3. Which fields does the screen need?
4. Which user is allowed to issue the query and see each result?
5. Could the query require a composite index?

Security rules do not hide unauthorized documents after a broad query. The query must be shaped so its possible results satisfy the rule constraints. Add and test indexes as you implement real queries.

## Step 7: think about growth and deletion

Estimate whether lists can grow without bound: comments, messages, audit events, and activity entries usually can. Put them in their own collection/subcollection and add pagination. Also decide what happens when a parent record is deleted; deleting a document does not automatically delete every nested document under it.

## A repeatable design worksheet

For each feature, write:

    User action:
    Read or write needed:
    Path:
    Query filters and ordering:
    Fields needed by the screen:
    Access rule:
    Expected growth:
    Deletion and update behavior:
    Index or pagination needs:

This worksheet exposes design problems before code becomes difficult to change.

## Exercises with answers

### Exercise 1

What should you list before choosing a collection structure?

**Answer:** The screens, user actions, and read/write queries the application must support.

### Exercise 2

Should a task's `title` and `done` fields usually live in a comment subcollection?

**Answer:** No. They belong on the task document because the task list and task detail commonly need them. Comments are separate growing records.

### Exercise 3

Why might a task store both `ownerId` and a reference to the user?

**Answer:** An ID string can make filtering and rule checks straightforward, while a reference can represent the typed relationship. Store both only when each is useful and keep them consistent; often one is enough.

### Exercise 4

What is a cost of copying an owner's display name into each task?

**Answer:** A name change can leave copies stale unless the app updates them or the product accepts historical names.

### Exercise 5

If a screen displays the newest 20 messages, what should the model include?

**Answer:** A messages collection with a timestamp field that supports ordering and a query limit of 20, plus pagination for older messages.

### Exercise 6

Does deleting a parent document guarantee its subcollection documents are deleted?

**Answer:** No. Plan an explicit cleanup or retention workflow for nested records.

## Solved challenge: model a classroom planner

**Challenge:** Teachers need a list of their classes, a list of assignments for each class, and a submission from each student for each assignment. Students must see only their own submissions; teachers can review submissions in a class.

**Solution:** One possible shape is:

    classes/{classId}
      teacherId: "teacher-1"
      title: "Science 8A"

    classes/{classId}/assignments/{assignmentId}
      title: "Plant journal"
      dueAt: timestamp

    classes/{classId}/assignments/{assignmentId}/submissions/{studentId}
      studentId: "student-8"
      submittedAt: timestamp
      answerText: "..."

Using the student ID as the submission document ID gives one submission slot per student per assignment and makes retries update the same record. A teacher review screen can read the submissions collection for one assignment; a student screen can construct the path using the signed-in student's ID. Security rules must verify class membership, teacher ownership, and student identity. If the product needs a student's submissions across all classes, add a query-friendly top-level index/collection or another intentional read model rather than assuming nested paths provide that query automatically.

## Chapter checklist

- [ ] I start with screens and query patterns.
- [ ] I choose paths based on query, access, and lifecycle needs.
- [ ] I separate unbounded data from parent documents.
- [ ] I understand the consistency cost of duplicated fields.
- [ ] I plan indexes, rules, deletion, and pagination with the model.

## References

- [Choose a data structure](https://firebase.google.com/docs/firestore/manage-data/structure-data)
