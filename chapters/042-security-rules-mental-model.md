# Chapter 042: Security Rules Mental Model

## Learning goal

Firestore Security Rules are server-enforced access checks for client SDK requests. This chapter develops a safe mental model: deny by default, verify identity and ownership, validate data, and test every path.

## Rules run on the server

Mobile and Web client requests are checked by Firestore Security Rules before the database returns data or accepts a write. A malicious user can modify a client app, call the SDK directly, or send unexpected field values. Therefore, the UI is not the security boundary.

Rules are not applied to documents after they have already been downloaded. They decide whether the requested operation is permitted.

## Start with deny by default

A secure ruleset should make access explicit. During development, a broad allow rule such as “allow read, write: if true” makes testing easy but exposes data if deployed. Never ship a permissive prototype rule.

An initial safe mindset is:

    If no rule explicitly grants this operation, access is denied.

For each collection, decide who can read, create, update, and delete. Avoid broad root-level matches that unintentionally include unrelated data.

## Authentication is identity, not permission

`request.auth` can tell rules who is signed in. A signed-in user is not automatically allowed to access every document. Compare their UID with the document owner or verify membership/role as appropriate.

Conceptual policy:

    allow read if caller is authenticated and caller UID equals ownerId

Also consider what a user may change after gaining read access. Write permission is a separate decision.

## Validate create and update data

Rules can check required fields, types, allowed values, and which fields changed. For a task, you might require:

    title is a string with a reasonable length
    done is a Boolean
    ownerId matches the authenticated UID on create
    ownerId and createdAt cannot be changed by ordinary updates

Client-side validation improves the interface, but rules must protect the database. Server SDKs operate under server IAM credentials and require their own authorization checks.

## Rules are not filters

Suppose a user may read tasks only when `ownerId` equals their UID. This broad query is unsafe:

    query every task
    then filter ownerId in the browser

Firestore does not return the allowed subset. It rejects a query if its potential results could include documents the rules deny. Instead, constrain the query with `where("ownerId", "==", currentUser.uid)` and make sure the rule can prove that constraint.

## Parent paths do not automatically protect children

Writing a task beneath `users/{uid}/tasks/{taskId}` does not automatically secure it. Rules must match the child path and check the owner. A separate collection-group query can also require explicit rules and query constraints.

## Test rules like application code

Use the Firebase Local Emulator Suite and rules testing library to test allowed and denied cases:

- anonymous reads should fail for private data
- one user should not read another user's record
- owner may perform intended actions
- owner may not change protected fields
- malformed or extra fields should be rejected
- queries should be tested with realistic constraints

Test both positive and negative cases. A rule test that proves an owner can read does not prove a stranger is denied.

## Avoid relying on hidden identifiers

Document IDs, paths, unlisted URLs, and client-side route guards do not grant security. Enforce authorization on every operation with rules or trusted server code.

## Exercises with answers

### Exercise 1

What is the security boundary for Web/mobile Firestore client requests?

**Answer:** Server-enforced Firestore Security Rules, not the client UI.

### Exercise 2

Does “signed in” automatically mean a user can read every document?

**Answer:** No. Authentication identifies the user; rules must separately authorize the document and operation.

### Exercise 3

Will rules filter unauthorized documents out of a broad query?

**Answer:** No. Firestore rejects queries whose potential result set is not authorized; constrain the query to permitted records.

### Exercise 4

Does a user-scoped document path automatically make its documents private?

**Answer:** No. Rules must match that path and check ownership.

### Exercise 5

What is one reason to test negative cases?

**Answer:** To verify that unauthorized users and malformed writes are actually rejected, not only that the happy path works.

### Exercise 6

Can client-side form validation replace rules validation?

**Answer:** No. A modified client can bypass UI checks; rules or trusted server code must enforce constraints.

## Solved challenge: private task policy

**Challenge:** Define the security policy for tasks so only the owner can read/delete them, only the owner can create with their own UID, and updates cannot change `ownerId` or `createdAt`.

**Solution:** The policy should match the task path, require `request.auth != null`, compare the authenticated UID with the stored `ownerId` for reads/deletes, validate owner identity and allowed fields on create, and for updates require the existing owner plus an unchanged `ownerId` and `createdAt`. Restrict changed keys to editable fields such as `title`, `done`, and `updatedAt`, and validate their types. Query code should include `where("ownerId", "==", currentUser.uid)`. Implement exact syntax in the next rules chapters and test owner, non-owner, anonymous, invalid-field, and protected-field cases in the emulator.

## Chapter checklist

- [ ] I treat rules as the client security boundary.
- [ ] I distinguish authentication from authorization.
- [ ] I validate data and field changes on writes.
- [ ] I constrain queries because rules are not filters.
- [ ] I test both allowed and denied cases before deployment.

## References

- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
