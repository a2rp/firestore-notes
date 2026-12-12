# Chapter 082: Firestore Security Review Checklist

## What you will learn

This chapter gives you a repeatable security review for a Firestore application. You will inspect authentication, Security Rules, server IAM, App Check, tenant boundaries, secrets, data retention, tests, and operational monitoring before a release.

## 1. Start with assets and actors

List what must be protected and who might request it:

- user profiles, private messages, payment state, and uploaded file references;
- signed-out users, normal users, workspace members, administrators, support staff, and backend jobs;
- browser and mobile clients, REST integrations, CI pipelines, and server processes.

For each actor, write the actions they should be able to perform. A security rule is easier to review when you can compare it with a clear access matrix rather than guessing from the UI.

Example:

    Task owner: read and update task title; cannot grant admin role.
    Workspace viewer: read workspace tasks; cannot write.
    Non-member: no access, even if the document ID is known.
    Backend job: limited maintenance actions through a dedicated identity.

## 2. Default deny and least privilege

Start with access denied unless a specific path and action is allowed. Avoid broad rules such as “any authenticated user can read everything.” Authentication answers who the caller is; authorization decides what that caller may do.

Review each collection and subcollection. A rule on `users/{uid}` does not automatically mean its subcollections have the behavior you intended. Read and write permissions are separate decisions, and document creation, update, and deletion may need different conditions.

Check that clients cannot change protected fields such as `ownerUid`, `tenantId`, `role`, `createdAt`, or server-managed status. Validate allowed fields, types, and value ranges.

## 3. Verify query security

Rules do not filter query results. A client query must be shaped so it can return only documents the caller is authorized to access, and the rules must validate that query. Test broad queries and direct document reads, not just the query the UI normally sends.

For multi-tenant data, verify that every list query is scoped to a tenant or workspace and that membership is checked. An attacker can modify client code and remove UI filters.

## 4. Review server access separately

Server client libraries and Admin SDKs commonly bypass Firestore Security Rules and use IAM credentials. Review every server endpoint and scheduled job that writes to Firestore:

- Does it authenticate the end user when acting on their behalf?
- Does it verify tenant membership and role itself?
- Does it validate all client-provided values?
- Does the service identity have only the permissions it needs?
- Can a client supply an arbitrary document path to a privileged endpoint?

Never place a service-account private key in a browser, mobile application, or public repository.

## 5. Authentication and App Check

Require the intended authentication state for private operations. Remove unused authentication providers and test account lifecycle cases such as sign-out, disabled account, and revoked membership.

App Check can help reduce abuse from clients that are not your genuine app when the product supports it. It does not replace Security Rules or user authorization. Review its monitoring and enforcement configuration for the services you use, and plan a rollout so legitimate clients are not unexpectedly blocked.

## 6. Protect data and secrets

Collect only data needed for the feature. Avoid storing secrets, passwords, service tokens, or unnecessary sensitive values in Firestore. Keep server credentials in a managed secret system. Ensure logs do not capture document bodies, tokens, private messages, or access keys.

Separate public and private fields into different documents when they require different access. Firestore rules are document-level; a rule that allows reading one document generally exposes its fields together.

Plan account deletion, subcollection cleanup, attachment removal, backups, and retention. Review whether local caches or exports can contain private user information.

## 7. Protect operational configuration

Use separate development, staging, and production projects. Confirm the target before deployment. Keep Rules and indexes in source control, run tests in CI, and review changes that broaden access. Use least-privilege IAM for CI and maintenance jobs. Monitor permission denials, unusual usage, listener growth, and spending alerts.

Make destructive administrative scripts require an explicit project and path. Add dry-run or preview behavior and log the target and number of records before deletion.

## 8. Test adversarially

For each rule, test both expected success and expected denial:

- signed-out user tries to read private data;
- another user reads a guessed document path;
- a viewer attempts to update a task;
- a member tries to change `tenantId` or owner;
- a client adds an unrecognized field;
- a broad query tries to return multiple tenants;
- a removed member reuses a stale screen or cache;
- a server endpoint is called with someone else's resource ID.

Use the Firestore emulator and Rules unit-testing library. Include tests in CI so every schema or rule change reruns the security cases. Emulator tests do not replace production monitoring or a full review of server IAM.

## 9. Quick review worksheet

Before launch, answer these questions:

1. What are the sensitive data paths?
2. Which actors can read, create, update, and delete each path?
3. Can a user change owner, tenant, or role fields?
4. Are query boundaries enforced by rules rather than only UI filters?
5. Do privileged server paths perform their own authorization?
6. Are secrets absent from client code, logs, and source control?
7. Are data retention and deletion complete across subcollections and copies?
8. Have allowed and denied tests run in CI?
9. Is App Check configured where supported and appropriate?
10. Is the deployment target explicit and monitored?

## Exercises with answers

### Exercise 1

What is the difference between authentication and authorization?

**Answer:** Authentication establishes who the caller is. Authorization decides which actions and data that identity may access.

### Exercise 2

Why is hiding an “Admin” button in the UI not enough to protect an admin field?

**Answer:** A user can modify client code or call the database directly. Security Rules or trusted backend authorization must reject unauthorized role changes.

### Exercise 3

Can a broad query be made safe by expecting Firestore Rules to remove documents from other tenants?

**Answer:** No. Rules are not filters. The query must be constrained appropriately, and rules must verify access.

### Exercise 4

Why do server endpoints need authorization checks even when Firestore Rules are strict?

**Answer:** Privileged server libraries bypass client Security Rules and use IAM. The endpoint must verify the caller and resource permissions itself.

### Exercise 5

What can App Check help with, and what does it not replace?

**Answer:** It can help distinguish genuine app instances from some unauthorized clients. It does not replace authentication, Security Rules, IAM, or per-user authorization.

### Exercise 6

Name four denial cases a Rules test suite should cover.

**Answer:** Examples: signed-out user access, another user's guessed path, viewer attempting a write, changing tenant/owner/role, adding forbidden fields, or querying across tenants.

## Solved security review challenge

**Challenge:** A public task app lets users read tasks from `tasks/{taskId}`. Each task contains `ownerUid`, `tenantId`, title, and a private note. Identify key risks and propose a safer design.

**Solution:** First separate public task fields from the private note into documents with different access needs. Store tasks under a tenant-aware path such as `tenants/{tenantId}/tasks/{taskId}` or enforce a validated `tenantId` field consistently. Rules verify authentication, tenant membership, and the user's role. They validate that clients cannot change `ownerUid`, `tenantId`, role, or server timestamps and reject unexpected fields. Queries must be tenant-scoped; rules will not filter a broad query. Server endpoints use least-privilege identities and repeat authorization checks. App Check can be added as an abuse-reduction layer if supported. Tests cover owner, member, viewer, non-member, guest, direct path reads, broad queries, protected-field edits, and invalid schemas. The deployment runs through staging with CI tests and post-release monitoring.

## Chapter checklist

- [ ] I have mapped sensitive paths and actor permissions.
- [ ] Rules deny by default and validate fields and protected values.
- [ ] Queries and direct document reads preserve tenant boundaries.
- [ ] Server endpoints authorize users independently of client Rules.
- [ ] Secrets and unnecessary private data are not exposed.
- [ ] Allowed and denied tests run in CI before production deployment.
- [ ] Monitoring and a safe incident response path exist.

## References

- [Firestore Security Rules overview](https://firebase.google.com/docs/firestore/security/overview)
