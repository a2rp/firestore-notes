# Chapter 046: Secure Queries and Rules Are Not Filters

## Learning goal

Security rules authorize a query based on what that query could return. They do not run a broad query and remove unauthorized documents afterward. This chapter explains the difference between `get` and `list`, owner-scoped queries, public/private data, and query testing.

## A query must be safe by construction

Suppose each task document contains an `ownerId`, and the rule permits reads only when that owner equals the signed-in user's UID. This query is too broad:

    query(collection(db, "tasks"))

It could return tasks for many owners. Firestore does not return only the current user's documents; it rejects the query because its potential result set includes data the caller cannot read.

Constrain the query:

    query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid)
    )

Now the query's possible results satisfy the owner condition, assuming the rule and document shape match.

## Single-document get versus list query

Rules can distinguish a request to read one known document (`get`) from a collection or collection-group query (`list`). A single-document request can be evaluated against that actual document. A query must be safe for all results it could produce.

Do not test only `getDoc` and assume a `getDocs` list will work. Test the exact list query with the same filters and ordering used by the application.

## Public and private queries

If public documents are readable by everyone but private documents are owner-only, model separate query patterns:

    Public page: where("visibility", "==", "public")
    My private page: where("ownerId", "==", currentUser.uid)

The rules should express those same conditions. A broad query that could include both public and private documents is not automatically filtered to the public subset.

## OR conditions and query proof

When queries combine OR alternatives, every possible branch must be authorized. For example, “public or owned by me” may be expressible as supported disjunction constraints, but rules and query operator limits must align. For simpler and safer behavior, split public and private reads into separate constrained queries and merge results in the app if that fits the product.

## Filters must match the stored data model

If access depends on `workspaceId`, `ownerId`, or membership, those values must be consistently stored and protected from client tampering. A client should not be able to change `ownerId` to gain access. Use rules to validate ownership on create and forbid changing it on update.

## Collection-group queries

A collection-group query searches documents with the same collection ID under many parent paths. The rules must cover that group-query pattern, and the query constraints must prove authorization across all possible parents. A rule allowing tasks under one project does not automatically make a global collection-group query safe.

## Test the query, not just the rule expression

Use the emulator to test representative requests:

1. A user queries their own records with the required owner constraint.
2. The same user tries an unconstrained query.
3. A different user tries the first user's document.
4. An anonymous user attempts a private list.
5. A public list query returns only records that the rule allows.

Testing actual SDK query shapes catches errors that testing only direct document access will miss.

## Avoid client-side post-filtering as a security plan

Fetching all documents and filtering in JavaScript may look convenient in development, but it leaks data before the filter runs if the rules permit the broad read. If rules correctly deny the broad read, the request fails. Always filter server-side by query constraints and use rules to enforce the same scope.

## Exercises with answers

### Exercise 1

Will Firestore return only allowed documents from an unauthorized broad query?

**Answer:** No. Rules are not filters; the query is rejected if its potential results are not all allowed.

### Exercise 2

What owner filter should a user-scoped task query include?

**Answer:** A constraint such as `where("ownerId", "==", currentUser.uid)` that matches the rules.

### Exercise 3

Does testing a direct `getDoc` prove that a collection `getDocs` query is allowed?

**Answer:** No. Test the exact query because list queries must prove all possible results are authorized.

### Exercise 4

Why must `ownerId` be protected from client changes?

**Answer:** Otherwise a user could change ownership fields to access data or make rules evaluate against false ownership information.

### Exercise 5

What is a simple approach when public and private records need different constraints?

**Answer:** Use separate public and owner-constrained queries, then combine the display results if needed.

### Exercise 6

What extra concern applies to a collection-group query?

**Answer:** It spans all matching subcollections, so the rule pattern and filters must prove the caller can access every possible result across parents.

## Solved challenge: secure a “my projects” screen

**Challenge:** A workspace app stores project documents with `ownerId` and `visibility`. Users may list their own projects or public projects. Describe the safe query and rules approach.

**Solution:** Run one query constrained by `ownerId == currentUser.uid` for owned projects, and a second query constrained by `visibility == "public"` for public projects. The rules should allow each query only under its matching condition. Merge results by document ID in the UI to avoid duplicate display. Deny broad unconstrained queries, validate ownership on create, prevent owner changes on update, and test both list queries plus an attempted broad query in the emulator. Consider membership rules separately if collaborators can access projects.

## Chapter checklist

- [ ] I understand rules authorize queries rather than filtering results.
- [ ] I distinguish single-document reads from list queries.
- [ ] I include the same scope constraints required by rules.
- [ ] I protect query-critical fields such as owner and workspace IDs.
- [ ] I test exact allowed and denied query shapes in the emulator.

## References

- [Secure queries](https://firebase.google.com/docs/firestore/security/rules-query)
