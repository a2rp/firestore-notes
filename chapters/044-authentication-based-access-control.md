# Chapter 044: Authentication-Based Access Control

## Learning goal

Authentication tells Firebase who is making a client request. Security rules use that identity to decide what the caller may do. This chapter covers signed-in checks, owner checks, public reads, and the difference between identity and authorization.

## Check whether a caller is signed in

In Firestore rules, `request.auth` is null for an unauthenticated client and contains authentication information for a signed-in user. A reusable helper can express the basic check:

    function signedIn() {
      return request.auth != null;
    }

This proves only that a user has an identity. It does not prove they own a particular document or belong to a workspace.

## Compare a path owner to the signed-in UID

For user-owned documents at `users/{userId}/notes/{noteId}`, compare the path variable with the authenticated UID:

    match /users/{userId}/notes/{noteId} {
      allow read, write: if request.auth != null
        && request.auth.uid == userId;
    }

This is a starting point; production rules should still validate create/update fields and distinguish operations when needed. Be careful with broad `write`, which includes create, update, and delete.

## Compare document ownership fields

For a top-level `tasks/{taskId}` document that stores `ownerId`, reads can compare the stored field:

    allow get: if request.auth != null
      && resource.data.ownerId == request.auth.uid;

On create, the document does not yet exist, so use `request.resource.data.ownerId` to inspect the proposed data and require it to equal the authenticated UID. On update, `resource.data` is the existing document and `request.resource.data` is the document after the proposed update.

## Public and private documents

A document may have a `visibility` field. A rule might permit reads if the document is public or the caller is its owner:

    allow get: if resource.data.visibility == "public"
      || (request.auth != null
          && resource.data.ownerId == request.auth.uid);

Queries must be designed to satisfy this rule. A broad query over all documents cannot assume the server will filter private records. A query for public records should include an appropriate visibility constraint; a private-owner query should constrain by owner.

## Roles and membership

Do not trust a client-writable field such as `isAdmin: true` in the user profile as the only authorization source. Roles can come from trusted custom claims, server-controlled membership documents, or another protected source. A workspace role might be stored in:

    workspaces/{workspaceId}/members/{userId}
      role: "editor"

Rules can check that membership document, but lookups have limits and billing implications. For sensitive administration, a trusted server may be clearer.

## Authentication lifecycle and stale identity

The app should wait for the authentication state to be known before starting user-specific reads. On sign-out, stop listeners and clear old-user state. Rules still validate every request; client route guards only improve navigation and are not security controls.

## Exercises with answers

### Exercise 1

What does `request.auth != null` prove?

**Answer:** The request is from an authenticated user. It does not prove access to a specific record.

### Exercise 2

When creating a user-owned document, which value should match the signed-in user's UID?

**Answer:** The proposed `request.resource.data.ownerId` (or a user ID in the path) should match `request.auth.uid`.

### Exercise 3

What does `resource.data` represent during an update rule?

**Answer:** The existing stored document before the update.

### Exercise 4

What does `request.resource.data` represent during an update rule?

**Answer:** The proposed document state after the update.

### Exercise 5

Can a client route guard replace a Firestore owner rule?

**Answer:** No. Route guards can be bypassed; rules enforce client data access on the server.

### Exercise 6

Why is a user-editable `isAdmin` field unsafe as the source of admin access?

**Answer:** A malicious client could attempt to set it. The role must be stored or issued through a trusted mechanism and protected by rules.

## Solved challenge: private profile rule

**Challenge:** Allow signed-in users to read and update only their own `/profiles/{uid}` document. Explain one validation still needed beyond ownership.

**Solution:**

    match /profiles/{uid} {
      allow get, update: if request.auth != null
        && request.auth.uid == uid;
    }

This is incomplete for a production profile. Add validation so updates can change only approved fields such as `displayName`, while preserving protected fields and enforcing types/lengths. Decide separately whether profile documents should be listable; a `list` grant can expose many records and should not be added casually.

## Chapter checklist

- [ ] I use `request.auth` to check signed-in identity.
- [ ] I separately verify ownership, membership, or role.
- [ ] I distinguish existing data from proposed data in rules.
- [ ] I constrain queries to match the intended access policy.
- [ ] I do not rely on client navigation or user-editable roles for security.

## References

- [Rules and authentication](https://firebase.google.com/docs/firestore/security/rules-conditions#authentication)
