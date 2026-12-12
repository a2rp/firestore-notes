# Chapter 028: Filter Queries with where

## Learning goal

The `where` constraint filters documents by field values. This chapter covers equality, ranges, array membership, and common rules for combining filters in the modular Web SDK.

## Equality filters

Use `==` when a field must equal a value:

    import { collection, query, where } from "firebase/firestore";

    const openTasksQuery = query(
      collection(db, "tasks"),
      where("status", "==", "open")
    );

The value type matters. A string `"open"` does not match a Boolean or a differently spelled status. Keep stored field types and allowed values consistent.

You can combine multiple constraints with an AND by adding multiple `where` constraints:

    const myOpenTasks = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid),
      where("status", "==", "open")
    );

This means the document must satisfy both conditions.

## Range filters

Comparison operators include `<`, `<=`, `>`, and `>=` for supported field types. For example, find products priced at least 20:

    const affordableProducts = query(
      collection(db, "products"),
      where("price", "<=", 20)
    );

Or find assignments due after a date:

    where("dueAt", ">=", selectedDate)

The value must be compatible with the field type. Use timestamp values for timestamp fields and numbers for numeric fields. Combining filters and ordering may require a composite index; follow the index error and manage the resulting index configuration.

## In and not-in filters

Use `in` to match one of a set of values for the same field:

    where("status", "in", ["open", "in-progress"])

This represents an OR for that field: status equals `open` or `in-progress`. Use `not-in` only when its semantics match your product; missing fields and null values have special behavior, so test with representative data.

These operators have limits on the number of comparison values and on which disjunction operators can be combined. Firestore Standard currently documents up to 30 values for `in`, `array-contains-any`, and disjunction count in common cases, but verify current edition-specific query limits before building a complex filter.

## Array membership filters

Use `array-contains` to find documents whose array includes one value:

    where("tags", "array-contains", "urgent")

Use `array-contains-any` to match any of several values:

    where("tags", "array-contains-any", ["urgent", "today"])

This is useful for small tag or category arrays. It is not a full-text search engine, and it does not make nested records in an array independently addressable.

## Inequality filters and ordering

When using range or inequality constraints, pay attention to the fields and ordering required by the database's current query rules. Common compound queries need the first `orderBy` to align with the range field; composite index requirements can also apply. If a query fails, inspect the error and the official index configuration rather than repeatedly changing operators at random.

## Missing fields and null values

Queries generally evaluate documents that contain the field being filtered. A missing field is not the same as an explicit `null`, empty string, or zero. For example, a range query on `score` will not behave like a query over a default score for documents where `score` is absent.

Avoid using missing fields as an undocumented state machine. Store an explicit status or value when queries depend on it.

## Filters and security rules

Filters are also important for security. If rules allow users to read only their own tasks, constrain the query with `where("ownerId", "==", currentUser.uid)`. A broad query followed by local filtering can be rejected because rules are not filters.

## Example: event search

Find public events tagged `technology` starting after a chosen date:

    const eventsQuery = query(
      collection(db, "events"),
      where("isPublic", "==", true),
      where("tags", "array-contains", "technology"),
      where("startsAt", ">=", fromDate)
    );

This query may need a composite index. Add ordering and a limit for a real screen, and ensure rules permit only public events or otherwise authorized records.

## Exercises with answers

### Exercise 1

Write a filter for `status == "open"`.

**Answer:** `where("status", "==", "open")`.

### Exercise 2

How do you require both `ownerId` to match the current user and `done` to be false?

**Answer:** Add two `where` constraints to the query: one for `ownerId == currentUser.uid` and one for `done == false`.

### Exercise 3

Which filter checks that a `tags` array contains `"security"`?

**Answer:** `where("tags", "array-contains", "security")`.

### Exercise 4

What does `where("status", "in", ["open", "blocked"])` mean?

**Answer:** Return documents whose status equals either `open` or `blocked`.

### Exercise 5

Is a missing `score` field the same as `score: 0`?

**Answer:** No. Missing and zero are distinct. Store a consistent value when queries need to include the document.

### Exercise 6

Why might a query with multiple filters fail even if each filter works alone?

**Answer:** The combination may require a composite index or may violate current query-combination limits. Create the correct index and verify the current constraints.

## Solved challenge: find available books

**Challenge:** Find public books tagged `beginner` with a page count under 300. Show the basic query constraints.

**Solution:**

    import { collection, query, where } from "firebase/firestore";

    const booksQuery = query(
      collection(db, "books"),
      where("isPublic", "==", true),
      where("tags", "array-contains", "beginner"),
      where("pageCount", "<", 300)
    );

Add `orderBy` and `limit` for the UI, then paginate. A composite index may be required. Ensure `isPublic`, `tags`, and `pageCount` use consistent types, and ensure the rules allow only the intended public results.

## Chapter checklist

- [ ] I can build equality, range, `in`, and array membership filters.
- [ ] I understand AND behavior when multiple filters are added.
- [ ] I account for missing fields and type consistency.
- [ ] I expect composite indexes for some combinations.
- [ ] I shape queries to satisfy security rules and current operator limits.

## References

- [Query data](https://firebase.google.com/docs/firestore/query-data/queries)
