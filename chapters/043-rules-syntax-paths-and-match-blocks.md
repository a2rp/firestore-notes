# Chapter 043: Rules Syntax, Paths, and Match Blocks

## Learning goal

Firestore Security Rules use `match` blocks to identify document paths and `allow` statements to describe permitted operations. This chapter introduces the file structure, path wildcards, nested matches, and a starter owner rule.

## The rules file structure

A Firestore ruleset starts with the rules language version and service declaration:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        // Match document paths here.
      }
    }

The outer database path is required. The `{database}` wildcard is bound to the database name for the request. A `match` path should identify documents, not just a collection name.

## Match a collection's documents

For `tasks/{taskId}`, write a match for each task document:

    match /tasks/{taskId} {
      allow read: if request.auth != null;
    }

`{taskId}` is a wildcard that matches one path segment, such as `task-1`. Inside conditions, the variable `taskId` contains that document ID.

Rules do not create data. They only control requests to paths that already exist or will be written.

## Common operation names

Rules can use broad operation groups:

    read  = get or list
    write = create, update, or delete

You can specify narrower operations for different policies:

    allow get: if ...;
    allow list: if ...;
    allow create: if ...;
    allow update: if ...;
    allow delete: if ...;

Use narrow operations when reading a single document and querying a collection require different permissions.

## Nested match blocks

If a project has a `tasks` subcollection, match that path explicitly:

    match /projects/{projectId} {
      allow read: if ...;

      match /tasks/{taskId} {
        allow read: if ...;
      }
    }

The inner match path is relative to the outer path. Rules on the project document do not automatically apply to task documents. Add explicit rules for every subcollection.

## Recursive wildcards

In rules version 2, a recursive wildcard such as `{document=**}` matches zero or more path segments. It can be used for collection-group rules, but broad recursive matches are easy to over-permit. Keep the path as specific as the feature requires and test exactly which paths are matched.

For example, `match /{path=**}/tasks/{taskId}` can match task documents under any parent path. If you use a collection-group query, rules version 2 is required for the recursive wildcard behavior used by that pattern.

## A starter owner rule

If each task document stores an `ownerId`, a starter read/delete idea is:

    match /tasks/{taskId} {
      function signedIn() {
        return request.auth != null;
      }

      allow get, list: if signedIn()
        && resource.data.ownerId == request.auth.uid;

      allow delete: if signedIn()
        && resource.data.ownerId == request.auth.uid;
    }

This is only illustrative. A production query must include constraints that let rules prove ownership; rules do not filter results. Create and update rules need separate validation and are covered later.

## Overlapping matches combine permissively

If a document matches multiple `match` blocks, an operation is allowed when any matching `allow` expression evaluates to true. A restrictive rule does not cancel a permissive overlapping rule. Review recursive and nested matches carefully to avoid an accidental broad grant.

## No matching allow means denied

Firestore access is denied unless a matching allow expression grants the requested operation. Do not depend on the console's test mode or a development rule that permits all access. Review deployed rules before exposing real data.

## Exercises with answers

### Exercise 1

What does `{taskId}` match in `match /tasks/{taskId}`?

**Answer:** One document path segment, the ID of a task document.

### Exercise 2

Do rules on `/projects/{projectId}` automatically protect `/projects/{projectId}/tasks/{taskId}`?

**Answer:** No. Subcollection documents need explicit matching rules.

### Exercise 3

What operations does the broad `read` group include?

**Answer:** `get` for one document and `list` for query/list operations.

### Exercise 4

If two matching rules apply and one permits an operation, can another matching rule's `false` cancel it?

**Answer:** No. Matching allow expressions are effectively permissive if any evaluates true.

### Exercise 5

What happens when no matching `allow` expression grants an operation?

**Answer:** The request is denied.

### Exercise 6

What is a risk of using a broad recursive wildcard?

**Answer:** It can match more paths than intended and expose or permit operations across unrelated subcollections.

## Solved challenge: match workspace tasks

**Challenge:** Write the path structure for a task inside a workspace and identify the variables available to a nested match.

**Solution:**

    match /workspaces/{workspaceId} {
      match /tasks/{taskId} {
        // workspaceId identifies the parent workspace.
        // taskId identifies this task document.
        allow get: if request.auth != null;
      }
    }

The path is `/workspaces/{workspaceId}/tasks/{taskId}`. The example allow condition is intentionally incomplete for a real app; replace it with a membership check, validate list queries separately, and add create/update/delete policies appropriate to the feature.

## Chapter checklist

- [ ] I understand the outer rules file and database match.
- [ ] I can match one document path with wildcards.
- [ ] I know subcollections need explicit rules.
- [ ] I understand recursive wildcard and overlapping-rule behavior.
- [ ] I rely on explicit allow conditions and test the full path set.

## References

- [Security Rules structure](https://firebase.google.com/docs/rules/rules-language)
