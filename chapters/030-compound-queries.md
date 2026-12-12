# Chapter 030: Compound Queries

## Learning goal

A compound query combines more than one filter, or filters with ordering and limits. You will learn to translate a real screen into constraints, understand indexes, and avoid unsupported or overly complex query combinations.

## Combine filters with AND

Multiple constraints in one `query()` usually mean that every condition must match:

    import { collection, query, where } from "firebase/firestore";

    const myOpenTasks = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("status", "==", "open")
    );

This means owner matches the current user AND status is open. Keep field types and values consistent.

## Add range and ordering constraints

    const upcomingAssignments = query(
      collection(db, "assignments"),
      where("studentId", "==", currentUser.uid),
      where("dueAt", ">=", now),
      orderBy("dueAt", "asc")
    );

Range filters often have ordering requirements and may need a composite index. Build the intended query, read the exact error, and create the required index. Do not add arbitrary indexes without understanding which screen needs them.

## OR queries

Some query operators express OR logic for one field:

    where("status", "in", ["open", "in-progress"])

This means status is open OR in-progress. Firestore Standard also supports logical OR through SDK APIs in supported cases. Complex OR expressions are converted into disjunctions and have a fixed maximum; combinations can multiply the number of disjunctions. Check current edition-specific limits before constructing large expressions.

If a query's OR structure becomes difficult to reason about, consider splitting it into smaller queries and merging results carefully, or changing the data model to store a simpler queryable state.

## Indexes for compound queries

Simple equality filters may be served by single-field indexes, while combinations of fields, range filters, and ordering can require a composite index. A missing-index error usually includes the configuration needed to create it.

For a production app:

1. Run the actual query against representative data.
2. Create the required composite index.
3. Store index definitions in source control.
4. Deploy indexes to each environment.
5. Retest query and security behavior.

Indexes are part of the application configuration. A query that works only because someone created an index manually in one project may fail in staging or production.

## Choose selective query fields

Filter on fields that express the screen's scope, such as `ownerId`, `workspaceId`, or `status`. Keep common predicates available in each document when that helps query and rule evaluation. Avoid fetching a large collection and filtering everything in application code; this increases reads and can violate access rules.

## Compound query and security rules

Rules evaluate whether all possible results of a query are authorized. If private task reads require `ownerId == request.auth.uid`, include that constraint in the query. For team data, constrain by workspace and make sure the rule can prove membership. A filter being present in the UI is not enough; the query sent to Firestore and rules must align.

## Diagnose a failed query

When a compound query fails, check these items in order:

1. Are field names and value types correct?
2. Does the ordered field exist in every expected document?
3. Is a composite index required or still building?
4. Does the operator combination fit current query limits?
5. Does the query satisfy security rules?
6. Is the app using the intended database and environment?

Different errors need different fixes. A permission-denied error is not fixed by adding an index; a missing-index error is not fixed by loosening security rules.

## Example: public, in-stock products in one category

    const productsQuery = query(
      collection(db, "products"),
      where("categoryId", "==", selectedCategory),
      where("isPublic", "==", true),
      where("stockCount", ">", 0),
      orderBy("stockCount", "asc"),
      limit(30)
    );

This query combines equality, range, order, and limit. It may need a composite index. The screen should be allowed to see only public products; stock values used for final purchases must be checked by trusted transactional logic.

## Exercises with answers

### Exercise 1

What logic do two `where` constraints normally represent in one query?

**Answer:** AND: a document must satisfy both constraints.

### Exercise 2

What does `where("status", "in", ["open", "blocked"])` represent?

**Answer:** An OR across values of the same field: status is open or blocked.

### Exercise 3

What is a composite index for?

**Answer:** It supports query patterns that combine or order multiple fields when a single-field index is not sufficient.

### Exercise 4

Why store index definitions in the repository?

**Answer:** So staging and production receive the same indexes and the app does not rely on manual console changes in one environment.

### Exercise 5

Does adding a query filter always make an access-denied query authorized?

**Answer:** No. The filter must match the security rule's conditions, and the caller still needs permission.

### Exercise 6

What is one distinction between a missing-index error and a permission-denied error?

**Answer:** A missing-index error requires index configuration; permission denied means the query or caller is not authorized. They require different fixes.

## Solved challenge: query assigned open work

**Challenge:** Query tasks assigned to the current user in workspace `workspace-5`, with `priority` at least 2, sorted by priority descending, limited to 25.

**Solution:**

    import { collection, limit, orderBy, query, where } from "firebase/firestore";

    const assignedTasks = query(
      collection(db, "tasks"),
      where("workspaceId", "==", "workspace-5"),
      where("assigneeId", "==", currentUser.uid),
      where("priority", ">=", 2),
      orderBy("priority", "desc"),
      limit(25)
    );

The exact combination may require a composite index and must satisfy current query rules. Security rules should verify workspace membership and assignment access. Add a cursor for subsequent pages rather than removing the limit.

## Chapter checklist

- [ ] I can combine multiple constraints and explain their logic.
- [ ] I understand some combinations require composite indexes.
- [ ] I manage index configuration with the application.
- [ ] I keep query constraints and security rules aligned.
- [ ] I distinguish index, query-limit, and permission errors.

## References

- [Firestore queries](https://firebase.google.com/docs/firestore/query-data/queries)
