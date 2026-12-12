# Chapter 032: Collection-Group Queries

## Learning goal

A collection-group query searches all collections or subcollections that share a collection ID. This is useful when similar records live beneath many parent documents and you need one cross-parent view.

## The problem a collection-group query solves

Imagine each project stores its tasks in a `tasks` subcollection:

    projects/project-1/tasks/task-a
    projects/project-2/tasks/task-b

A normal query on `projects/project-1/tasks` searches only that one project's tasks. To find all tasks named `tasks` across the database, use a collection-group query.

## Query every subcollection with the same ID

In the modular Web SDK:

    import { collectionGroup, getDocs, query, where } from "firebase/firestore";

    const myTasksQuery = query(
      collectionGroup(db, "tasks"),
      where("ownerId", "==", currentUser.uid)
    );

    const snapshot = await getDocs(myTasksQuery);

The query searches documents in every collection named `tasks` that the caller is allowed to query. The subcollection name is the collection ID argument; it is not a full document path.

## Store fields that support the global query

Each matching document should contain fields the query needs, such as `ownerId`, `status`, or `createdAt`:

    projects/project-1/tasks/task-a
      ownerId: "user-7"
      status: "open"
      createdAt: timestamp

The document path and its fields serve different purposes. A task's parent project may not be included automatically in the query result data. If the screen needs `projectId`, store it as a field or parse the reference path where safe and clear.

## Indexes and ordering

Collection-group queries may require a collection-group-scoped composite index. For example, filtering by `ownerId` and ordering by `createdAt` may require an index configured for the collection group. Use the query error to identify the index, then store and deploy it with the app.

Always limit and paginate results if the group can grow. A global query across every parent can return far more documents than a parent-scoped query.

## Security rules need collection-group awareness

Rules must authorize every document the query could return. A rule that allows access only under one project cannot safely be assumed to allow a collection-group query across every project. The query must include constraints that let rules prove access, and the rules must be written to match the collection-group path pattern.

Test the exact query as signed-in and unsigned users in the emulator. Do not rely on filtering unauthorized results in the client after a broad query.

## Avoid accidental name collisions

A collection-group query matches by collection ID, regardless of its parent path. If unrelated subcollections across the database share a name such as `items`, the query may include all of them. Use clear, intentional collection IDs and consistent document shapes. Add discriminator fields if multiple record categories must share the name, but prefer a clearer data model when possible.

## Example: user's tasks across all projects

    const q = query(
      collectionGroup(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("done", "==", false),
      orderBy("createdAt", "desc"),
      limit(20)
    );

This supports a “My open tasks” screen across projects. It needs consistent `ownerId`, `done`, and `createdAt` fields, a collection-group index if required, security rules that authorize the matching tasks, and cursor pagination for older results.

## When not to use a collection-group query

Do not use it simply because it exists. A parent-scoped query is simpler and may be safer if the screen only needs one project's tasks. If nearly every screen needs global task lists and ownership filters, a top-level `tasks` collection may be a clearer model. Compare read patterns, rule complexity, and lifecycle requirements.

## Exercises with answers

### Exercise 1

What does `collectionGroup(db, "tasks")` search?

**Answer:** All collections and subcollections with the collection ID `tasks` that the caller is allowed to query.

### Exercise 2

Does querying `projects/project-1/tasks` search tasks under project-2?

**Answer:** No. It is scoped to one parent. Use a collection-group query to search all matching subcollections.

### Exercise 3

Will the query automatically include each task's project document fields?

**Answer:** No. The query returns task documents, not joined parent data.

### Exercise 4

Why should a task store `ownerId` if a global “my tasks” query filters by owner?

**Answer:** The query needs a field to constrain results by the signed-in user, and rules can use it to verify ownership.

### Exercise 5

What index scope may be needed for a collection-group query?

**Answer:** A collection-group-scoped index for the queried fields and directions, when required by the query.

### Exercise 6

If unrelated features both use a subcollection named `items`, what could happen in a collection-group query?

**Answer:** It can match documents from both features. Use clearer collection IDs or discriminator fields and query design that separates the records.

## Solved challenge: overdue tasks across projects

**Challenge:** Query tasks under every project that are assigned to the current user, incomplete, and due before today. Return newest due date first, at most 25.

**Solution:**

    import { collectionGroup, limit, orderBy, query, where } from "firebase/firestore";

    const overdueTasks = query(
      collectionGroup(db, "tasks"),
      where("assigneeId", "==", currentUser.uid),
      where("done", "==", false),
      where("dueAt", "<", today),
      orderBy("dueAt", "desc"),
      limit(25)
    );

The query may need a collection-group composite index. Each task must have consistent fields. Rules must prove the user can read every returned task, including the relevant project membership. Use a cursor to load older tasks.

## Chapter checklist

- [ ] I know collection-group queries match by collection ID across parents.
- [ ] I distinguish group queries from a single parent-scoped collection query.
- [ ] I include fields needed for global filtering and ordering.
- [ ] I configure group-scoped indexes and test rules for the exact query.
- [ ] I use collection groups only when their cross-parent behavior is needed.

## References

- [Collection group queries](https://firebase.google.com/docs/firestore/query-data/queries#collection-group-query)
