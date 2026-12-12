# Chapter 031: Single-Field and Composite Indexes

## Learning goal

Indexes help Firestore find query results efficiently. This chapter explains single-field and composite indexes, why missing-index errors happen, and how to manage index definitions across environments.

## What is an index?

An index is an ordered data structure that maps field values to documents. Instead of scanning every document for a match, Firestore can use an index to locate matching records. Firestore automatically maintains many single-field indexes for common query patterns.

Indexes improve query execution, but they also use storage and add work to writes because indexed values must be maintained. More indexes are not always better.

## Single-field indexes

A single-field index supports queries that filter or order by one field, depending on the index configuration:

    where("status", "==", "open")
    orderBy("createdAt", "desc")

If a field is never queried or ordered, indexing every value may be unnecessary. Large text fields or maps that are not searched can create index overhead. Configure exemptions deliberately, and verify the implications before disabling indexing.

## Composite indexes

A composite index stores a particular combination of fields and directions. A query such as:

    where("ownerId", "==", userId)
    where("status", "==", "open")
    orderBy("createdAt", "desc")

may need an index combining those fields. Firestore's index error generally points to the needed index configuration. Create exactly the index that matches the query and test it.

## Array index modes and query scope

Some indexes support array membership operations, and indexes can have collection or collection-group query scope. The index definition must match whether you query one collection path or every subcollection with the same collection ID. The console and config file represent these choices explicitly.

## Respond to a missing-index error

When a query fails with a missing-index message:

1. Confirm the query fields and directions are intentional.
2. Use the suggested index or create its equivalent configuration.
3. Wait until the index is ready; large indexes can take time to build.
4. Run the exact query again with representative data.
5. Commit the index configuration so other environments receive it.

Do not “fix” a missing-index error by weakening rules or changing data field types without understanding the issue.

## Manage indexes as code

For Firebase CLI projects, maintain the Firestore index configuration file alongside security rules. A typical project configuration records composite indexes and field overrides, then deploys them to the selected project. Keep development, staging, and production configuration consistent. Review changes just like application code because they affect availability and write behavior.

The exact file format and CLI command can change; use the version supported by your project tooling. Avoid copying a console-only configuration to production without capturing it in source control.

## Index exemptions

If a large field is not queried, exempting it from indexing can reduce index storage and write work. Examples might include long article body text or a large map used only as a display payload. Do not exempt a field that a required query filters or orders by. Measure and verify after changing exemptions.

## Index entry limits and document design

Each indexed document can produce many index entries, especially when arrays and multiple composite indexes are involved. A document with several large arrays can approach index-entry limits even before its raw size limit. Exact limits vary by mode and may change; verify them for production. Keep queryable arrays small and avoid redundant indexes.

## Indexes do not grant access

An index makes a query executable; it does not authorize it. Security rules decide whether the caller may perform the query. Likewise, adding an index does not fix a query whose constraints cannot prove the caller's access.

## Exercises with answers

### Exercise 1

What is the purpose of a composite index?

**Answer:** It supports a query that combines or orders multiple fields in a way that a single-field index cannot serve.

### Exercise 2

What is a common way to discover a missing composite index?

**Answer:** Run the query and inspect the Firestore error, which typically describes or links to the required index configuration.

### Exercise 3

Should you commit index definitions to source control?

**Answer:** Yes. This lets development, staging, and production deploy consistent query support.

### Exercise 4

If a field is never queried, what may an index exemption improve?

**Answer:** It can reduce unnecessary index storage and write-maintenance work, depending on the field and index configuration.

### Exercise 5

Does having an index authorize a user to read matching documents?

**Answer:** No. Security rules and server authorization control access; indexes only support query execution.

### Exercise 6

Why can an array plus many composite indexes be risky?

**Answer:** The combinations can create many index entries and increase storage and write work, potentially hitting limits.

## Solved challenge: prepare an index for a task screen

**Challenge:** A screen queries tasks for one workspace and owner, filters to incomplete tasks, and sorts newest first. Describe how to discover and maintain the index.

**Solution:** Build the intended query with `workspaceId`, `ownerId`, and `done`, order by `createdAt` descending, and run it in a development database. If Firestore reports a missing composite index, create the suggested field combination and wait for it to build. Export or capture the index in the project's config, commit it, deploy it to staging and production, and test the query again. Rules must separately verify workspace membership and ownership; the index itself does not secure the data.

## Chapter checklist

- [ ] I understand single-field and composite index roles.
- [ ] I can respond to missing-index errors and wait for index readiness.
- [ ] I keep indexes and field overrides in source control.
- [ ] I exempt unqueried large fields only after checking query needs.
- [ ] I know indexes support queries but do not authorize them.

## References

- [Firestore indexes](https://firebase.google.com/docs/firestore/query-data/indexing)
