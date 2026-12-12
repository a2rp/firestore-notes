# Chapter 051: Admin SDK, IAM, and Server-Side Access

## Learning goal

Server-side Firestore libraries use Google Cloud credentials and IAM, not the same client Security Rules flow used by Web and mobile SDKs. This chapter explains the trust boundary and how to protect privileged server code.

## Client SDK and Admin SDK trust models

Web and mobile client requests are evaluated by Firestore Security Rules. Server client libraries and the Firebase Admin SDK authenticate with service credentials or Application Default Credentials and generally bypass Firestore Security Rules.

That means a backend can perform privileged operations, but it must implement authorization itself. Do not assume a rule such as `ownerId == request.auth.uid` will protect an Admin SDK write; the server must check the caller before using its privileged database connection.

## Where to run privileged code

Use a trusted environment such as a managed server, Cloud Functions, Cloud Run, or a controlled administrative job. Never embed service account keys or Admin SDK credentials in a browser, mobile app, public repository, or client bundle.

For Google Cloud runtimes, prefer workload identity/Application Default Credentials with a dedicated service account and least-privilege IAM roles. Avoid downloading long-lived keys when a managed identity can be used.

## Authenticate the user at the server boundary

If the client calls an API endpoint, the server should verify the Firebase ID token (or another trusted identity credential) before acting. Then authorize the requested operation against user ownership, workspace membership, or role. Never accept a user ID from arbitrary JSON as proof that the request belongs to that user.

Conceptual request flow:

    1. Receive an authenticated request.
    2. Verify its Firebase ID token.
    3. Read the verified UID and claims.
    4. Check the caller's permission for the requested resource.
    5. Validate all inputs.
    6. Use Admin SDK with a service identity limited to required operations.
    7. Log relevant audit events without logging secrets.

## Least privilege for service identities

Give a server identity only the IAM permissions it needs. A function that updates one collection should not automatically receive broad project administrator access. Separate service identities for deployment, runtime, and local development where practical.

Review who can impersonate service accounts, access deployment secrets, or change IAM roles. Secret rotation and incident response should be part of operations.

## Admin SDK example shape

Server SDK initialization depends on runtime and language. A Node.js Admin SDK service typically initializes an application once using Application Default Credentials, then obtains a Firestore instance. Keep this code in the server package, never shared with client bundles.

    const db = getFirestore();
    // Before a privileged write, verify caller identity and authorization.
    await db.collection("tasks").doc(taskId).update({ status: "reviewed" });

The database method itself does not enforce client rules. Authorization checks must happen in server code and be covered by tests.

## Separate server-only collections and secrets

Some documents contain internal moderation state, payment results, or private integration metadata. Keep sensitive server-only data in collections that client rules deny completely, and expose only the necessary safe fields through a controlled API or client-readable view.

Do not store service credentials in Firestore documents accessible to clients. Use a secret manager or protected runtime configuration for secrets.

## Server-side batches and transactions

Admin SDK transactions and batches still provide database atomicity semantics, but they do not gain authorization from Security Rules. The server application must validate user context before it starts the operation. Also keep transaction callbacks retry-safe, as covered earlier.

## Exercises with answers

### Exercise 1

Do Admin SDK requests rely on Firestore Security Rules in the same way as Web SDK requests?

**Answer:** No. Server libraries authenticate through IAM/service credentials and generally bypass Firestore Security Rules.

### Exercise 2

Who must enforce whether a user may modify their task when the backend uses Admin SDK?

**Answer:** The backend application must verify the user and authorize the operation itself.

### Exercise 3

Where should a service account key be placed?

**Answer:** It should not be embedded in client code or committed. Prefer managed identities/ADC, or securely managed secrets if a key is unavoidable.

### Exercise 4

Why use least-privilege IAM?

**Answer:** It limits the impact if a service or credential is compromised and reduces unnecessary access.

### Exercise 5

Can a request body containing `{ "uid": "alice" }` prove the caller is Alice?

**Answer:** No. Verify a signed identity token and use the UID from the verified claims.

### Exercise 6

Do server transactions automatically validate Security Rules?

**Answer:** No. The backend must authorize the caller before performing privileged transaction work.

## Solved challenge: safe moderation endpoint

**Challenge:** A moderator can mark a report reviewed using a server API and Admin SDK. Describe a secure flow.

**Solution:** The endpoint verifies the Firebase ID token, reads the UID and trusted moderator claim or server-managed role, and denies non-moderators. It validates the report ID and allowed state transition, then uses the Admin SDK to update only the required fields and server timestamp. The service account has only needed Firestore IAM access. The endpoint records a minimal audit event, does not trust a client-supplied `moderator: true`, does not log tokens, and has tests for unauthenticated, non-moderator, malformed, and authorized requests.

## Chapter checklist

- [ ] I know Admin/server SDK operations bypass client Security Rules.
- [ ] I authenticate and authorize callers in trusted server code.
- [ ] I keep credentials out of client apps and repositories.
- [ ] I use least-privilege IAM and managed identities where possible.
- [ ] I test privileged endpoints and keep server-only data inaccessible to clients.

## References

- [Firestore server client libraries](https://firebase.google.com/docs/firestore/client/libraries)
