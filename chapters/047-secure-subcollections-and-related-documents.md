# Chapter 047: Secure Subcollections and Related Documents

## Learning goal

Subcollections and cross-document relationships need explicit rules. This chapter shows how to protect child paths, check workspace membership, and use related-document lookups carefully.

## Rules do not inherit from a parent match automatically

Suppose data is stored as:

    workspaces/workspace-1
    workspaces/workspace-1/tasks/task-1

A rule on `/workspaces/{workspaceId}` applies to the workspace document itself. It does not automatically apply to task documents in the `tasks` subcollection. Write a nested or full-path match for the child documents.

## Membership documents

A membership record can represent access:

    workspaces/{workspaceId}/members/{userId}
      role: "editor"

The existence of a membership document can authorize a read or write, while its `role` field can distinguish reader, editor, and owner capabilities.

## Check membership with exists/get

Rules can use `exists()` or `get()` to look up related documents. A conceptual helper:

    function isMember(workspaceId) {
      return request.auth != null
        && exists(/databases/$(database)/documents/workspaces/$(workspaceId)/members/$(request.auth.uid));
    }

Then a child rule can use it:

    match /workspaces/{workspaceId}/tasks/{taskId} {
      allow get, list: if isMember(workspaceId);
    }

Check current rules syntax and operation limits. Document lookups can add cost, and rules impose limits on access calls per request, including batched operations. Avoid unnecessary repeated lookups; use helper functions and test actual queries.

## Validate roles and write permissions

Membership alone may permit reading but not editing. A role check can read the membership document's role and compare it with an allowed value. Be careful to prevent users from granting themselves a role by writing their own membership document. Membership creation and role changes should generally be restricted to trusted owners/admins or trusted server code.

## `getAfter` for atomic related writes

In some workflows, `getAfter()` can inspect the post-commit state of a related document in a transaction or batch. This can help enforce that related documents satisfy an invariant after an atomic write. It adds rule complexity and document access calls; use it only when necessary and test all operations in the emulator.

Do not confuse it with a cascade or general transaction: `getAfter()` lets rules inspect proposed final state; it does not automatically create or delete related records.

## Related-document access is not a join

Checking membership in rules authorizes an operation but does not add the membership data to the client query result. The app still needs to read profile or related documents separately if it wants to display them.

## Collection-group query considerations

If tasks are queried across many workspaces, each possible task must be covered by a rule pattern that can establish membership for its parent workspace. The query must include filters that prove access, and the rules should be tested against multiple parent paths. A rule that is correct for one workspace query may not support a global collection-group query safely.

## Avoid fragile relationship checks

- Do not allow clients to create arbitrary membership documents.
- Protect `workspaceId`, `ownerId`, and role fields from unauthorized updates.
- Avoid a rules design requiring too many related-document lookups.
- Deny access when the membership document is missing or malformed.
- Test member, non-member, role change, and deleted-membership cases.

## Example: reader/editor policy

Conceptual policy for a task under a workspace:

    read: caller is a current workspace member
    create/update: caller is an editor or owner
    delete: caller is an owner (or explicitly permitted editor)

The matching rules should verify the membership record on the server. The UI may hide edit controls from readers, but rules must still deny direct writes.

## Exercises with answers

### Exercise 1

Do rules on a workspace parent document automatically protect its task subcollection?

**Answer:** No. Add explicit rules for the child path.

### Exercise 2

What does a membership document represent?

**Answer:** A relationship between a user and a workspace, often with role and join metadata.

### Exercise 3

Why should users not be able to write their own arbitrary `role: "owner"` membership?

**Answer:** They could grant themselves elevated permissions. Role creation and changes need trusted authorization.

### Exercise 4

Does `getAfter()` automatically delete or create related documents?

**Answer:** No. It lets rules inspect post-write state; the batch/transaction must contain the actual writes.

### Exercise 5

Can rules perform unlimited related-document lookups?

**Answer:** No. Access-call limits apply, and lookups can affect cost and complexity. Verify current limits and minimize calls.

### Exercise 6

Does a rule lookup of a user's profile automatically include that profile in a task query response?

**Answer:** No. It is used for authorization; the app must read display data separately.

## Solved challenge: secure workspace tasks by role

**Challenge:** Members may read workspace tasks; editors and owners may create/update them; only owners may delete. Describe the rules checks and tests.

**Solution:** Match `/workspaces/{workspaceId}/tasks/{taskId}`. Require authentication. Look up `/workspaces/{workspaceId}/members/{request.auth.uid}` and deny if it does not exist. For reads, allow a valid member. For create/update, require role in `['editor', 'owner']`, validate task fields, and prevent client changes to protected ownership fields. For delete, require role `owner`. Restrict who can create or update membership records so a user cannot grant themselves a role. Test anonymous users, non-members, readers, editors, owners, missing membership docs, and collection-group queries in the emulator.

## Chapter checklist

- [ ] I write explicit rules for every subcollection path.
- [ ] I model membership and roles in protected records.
- [ ] I use `exists`, `get`, or `getAfter` only when needed.
- [ ] I respect rule lookup limits and test query paths.
- [ ] I prevent users from self-granting membership or privileges.

## References

- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
