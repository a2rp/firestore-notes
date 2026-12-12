# Chapter 048: Custom Claims and Role-Based Access

## Learning goal

Custom claims can attach trusted access-control attributes to Firebase Authentication ID tokens. This chapter explains when to use them, how rules read them, and why only privileged server code should assign roles.

## What is a custom claim?

A custom claim is a small JSON value added to a user's authentication token by a trusted Admin SDK process. A claim such as `admin: true` or `supportAgent: true` can be checked in Security Rules without reading a separate role document for every request.

Use claims for authorization attributes, not general profile data. A display name, preferences, or large list of memberships belongs in database records, not in the ID token.

## Set a claim from trusted server code

Only privileged server code should assign claims. Illustrative Node.js Admin SDK flow:

    import { getAuth } from "firebase-admin/auth";

    await getAuth().setCustomUserClaims(userId, { admin: true });

The server must first verify that the operator is permitted to grant that role. Never let a client call an unrestricted endpoint that accepts `{ admin: true }` and sets its own claim.

Custom claims have size and JSON-value limits. Keep them small and focused on access control. Setting claims replaces the custom claims payload, so preserve other intended claims when updating it.

## Read a claim in Firestore rules

Rules access claims through `request.auth.token`:

    function isAdmin() {
      return request.auth != null
        && request.auth.token.admin == true;
    }

    match /adminReports/{reportId} {
      allow read: if isAdmin();
    }

Use strict comparisons and handle a missing claim by denying access. A user who lacks `admin: true` should not be treated as an admin because the value is absent or malformed.

## Token refresh and claim propagation

Updating a claim does not rewrite an ID token that a client already holds. The updated value becomes available when the user signs in again, the token refreshes, or the client explicitly refreshes its ID token. Design role changes with propagation delay in mind. For urgent revocation, also consider server-side session/revocation controls or a database-backed check depending on the security requirement.

The client may read claims to adjust the interface, but backend authorization must validate the signed token. Never trust a claim value sent as ordinary request JSON outside the verified token.

## Claims versus membership documents

Claims work well for small global roles such as administrator or support agent. A membership document is often better for frequently changing workspace-specific roles:

    workspaces/{workspaceId}/members/{userId}
      role: "editor"

Claims are included in authenticated tokens and have limited size. Do not place thousands of team memberships in a claim. For workspace-specific access, rules can check a protected membership record or a trusted server can authorize the request.

## Role hierarchy and least privilege

Define what each role can do. Avoid vague roles such as `staff` if different staff members need different permissions. Prefer least privilege:

    viewer: read
    editor: read and modify content
    owner: manage members and delete workspace

Rules should check the exact permission needed. A UI role label is not sufficient; tests must confirm direct reads and writes are denied for lower roles.

## Exercise: verify token claims in a backend

When a client calls a trusted API, the server should verify the Firebase ID token with the Admin SDK, then inspect the decoded claims. Do not accept a separate `isAdmin` field in the request body as evidence.

## Exercises with answers

### Exercise 1

Who should set a custom admin claim?

**Answer:** Trusted server code using the Admin SDK, after verifying the operator is authorized to grant the role.

### Exercise 2

How do Firestore rules access an `admin` claim?

**Answer:** With a check such as `request.auth.token.admin == true`, after confirming the caller is signed in.

### Exercise 3

Can a user immediately see a newly assigned claim in an already-issued token?

**Answer:** Not necessarily. The ID token must refresh or the user must sign in again to receive updated claims.

### Exercise 4

Should a custom claim store a user's display name and all workspace memberships?

**Answer:** No. Claims should stay small and focused on access control; profile data and large membership lists belong elsewhere.

### Exercise 5

Can a browser UI check for an admin claim and then skip rules on an admin write?

**Answer:** No. Rules or trusted server authorization must enforce the privilege; UI checks are only presentation behavior.

### Exercise 6

When is a membership document often better than a custom claim?

**Answer:** For many workspace-specific roles or memberships that change often and would be too large or stale in the token.

## Solved challenge: secure admin-only reports

**Challenge:** Only administrators should read `adminReports`. Describe claim assignment, rules, and tests.

**Solution:** A trusted server assigns `admin: true` only after an authorized administrative action and records the decision according to the audit policy. Rules require a non-null authenticated user and `request.auth.token.admin == true` for report reads. The server verifies ID tokens for any separate admin API. Test an anonymous user, a normal user, a user with no claim, an administrator with a fresh token, and a role revocation scenario including token refresh/revocation behavior. Do not expose admin reports through a second permissive match.

## Chapter checklist

- [ ] I use custom claims only for small authorization attributes.
- [ ] Only trusted server code assigns claims.
- [ ] Rules check `request.auth.token` and deny missing claims.
- [ ] I account for ID-token refresh and revocation timing.
- [ ] I use membership documents for large or workspace-specific roles.

## References

- [Custom claims](https://firebase.google.com/docs/auth/admin/custom-claims)
