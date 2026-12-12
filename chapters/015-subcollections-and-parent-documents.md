# Chapter 015: Subcollections and Parent Documents

## Learning goal

Subcollections store documents below a parent document. This chapter covers their path structure, common use cases, important lifecycle behavior, and the difference between a subcollection and a nested map.

## The subcollection path pattern

A subcollection is a collection beneath a document:

    projects/project-9/tasks/task-1

Here, `projects` is a collection, `project-9` is a project document, `tasks` is a subcollection, and `task-1` is a task document. Firestore paths alternate between collection and document segments.

The parent document may store summary fields while its subcollection contains the individual records:

    projects/project-9
      title: "Website refresh"
      taskCount: 12

    projects/project-9/tasks/task-1
      title: "Draft homepage"
      done: false

## When to use a subcollection

Subcollections are useful for data that belongs to a parent but may grow or be managed independently. Common examples include:

- messages beneath a chat room
- comments beneath a post
- tasks beneath a project
- line items beneath an order
- private settings or notes beneath a user

Each child is its own document, so it can have its own fields, updates, timestamps, and access checks. A query on one parent can read that parent's child collection. A collection-group query can query across subcollections with the same collection ID when that cross-parent view is needed and properly secured.

## Subcollection versus nested map or array

Use an embedded map for a small fixed set of named values:

    projects/project-9
      settings:
        color: "blue"
        archived: false

Use an array for a small bounded list of simple values commonly read together:

    projects/project-9
      tags: ["design", "web"]

Use a subcollection for many independently managed records:

    projects/project-9/tasks/task-1
    projects/project-9/tasks/task-2

Subcollections can be queried and paginated as documents. They do not make the parent document include all child data automatically; you need separate reads or listeners.

## A subcollection can exist independently of visible parent data

Deleting a parent document does not automatically delete documents in its subcollections. For example, `projects/project-9/tasks/task-1` may remain even if `projects/project-9` is deleted. The console may still show a parent path because descendant documents exist.

Therefore, define a deletion strategy. Options include recursively deleting children through trusted server/admin code, marking a parent as archived, or retaining child records for audit. Avoid assuming a client-side delete of the parent cleans up descendants.

## Querying a parent's children

To load tasks for one project, query the `tasks` subcollection under that project's document. The path scopes the query to that parent. Add appropriate ordering and pagination for large lists:

    projects/project-9/tasks
      order by createdAt descending
      limit 20

To find tasks across every project, use a collection-group query over collections named `tasks`. Store fields such as `projectId` or `ownerId` if needed for filtering and rules, and design indexes and access rules for that global query.

## Parent fields and child data

Do not assume the parent can be joined automatically with its children in one read. If a task list needs the project title, either read the parent separately, include a small copied project title in task documents, or build a read model suited to the screen. Copied data can become stale, so decide how updates propagate.

The parent document can store aggregate or display data, such as a task count, but keeping that count correct under concurrent writes needs a deliberate approach such as a transaction, trusted backend, or distributed counter pattern when volume warrants it.

## Security rules for descendants

Rules can match paths with nested wildcard segments. For example, rules may allow a user to read a project task only when that user is a project member. Merely placing tasks under a project path does not make them private automatically. Write rules for parent access and child access explicitly, and test them with the emulator.

## Exercises with answers

### Exercise 1

In `teams/team-1/members/user-4`, which segment is the members subcollection?

**Answer:** `members` is a subcollection under the `team-1` document, and `user-4` is a document inside it.

### Exercise 2

Should 100,000 chat messages usually be stored as one array on a room document?

**Answer:** No. Store each message as a document in a messages subcollection so messages can be queried and paginated independently.

### Exercise 3

If a project document is deleted, what happens automatically to `projects/project-9/tasks/task-1`?

**Answer:** The child document is not automatically deleted. A cleanup or retention strategy is needed.

### Exercise 4

Will reading a project document automatically return all its subcollection tasks?

**Answer:** No. The parent and child documents require separate queries or listeners.

### Exercise 5

How can an app query tasks belonging to every project if they all use a subcollection named `tasks`?

**Answer:** Use a collection-group query for `tasks`, with suitable indexes, fields, and rules.

### Exercise 6

Does nesting a task under a project automatically authorize only project members to access it?

**Answer:** No. Security rules must enforce membership and ownership conditions explicitly.

## Solved challenge: design a recipe book

**Challenge:** A cooking app has recipes, each with a bounded set of display settings and an ordered list of steps. Each recipe can also receive an unbounded number of reviews.

**Solution:**

    recipes/recipe-1
      name: "Lentil soup"
      settings:
        cuisine: "Indian"
        isPublic: true
      steps: ["Rinse lentils", "Simmer until soft"]

    recipes/recipe-1/reviews/review-1
      authorId: "user-9"
      rating: 5
      createdAt: timestamp

The small settings map belongs on the recipe. Steps can be an array if the list is reasonably bounded and normally displayed as a whole; if steps need independent editing, use a steps subcollection with a position field. Reviews are unbounded and independently queried, so store them as documents. Rules must separately protect private recipes and review operations.

## Chapter checklist

- [ ] I can identify the parent document and its subcollection path.
- [ ] I use subcollections for growing independently managed records.
- [ ] I know parent reads do not automatically fetch child documents.
- [ ] I plan explicit cleanup because parent deletion does not cascade.
- [ ] I write rules for child data rather than assuming the path protects it.

## References

- [Firestore data model](https://firebase.google.com/docs/firestore/data-model)
