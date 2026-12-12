# Chapter 072: Multi-Tenant Data Isolation

## What you will learn

This chapter explains how to keep data for different customers, teams, or organizations separate in a shared Firestore application. You will compare tenant-specific paths, tenant fields, and separate databases or projects, then practice designing rules and queries that preserve isolation.

## 1. What is a tenant?

A tenant is an organization or account that shares an application with other organizations while expecting its data to remain separate. Examples include a school using a learning platform, a company using a project tool, or a clinic using a scheduling product.

One user may belong to one or several tenants. Therefore, a user ID alone does not always identify which data they can access. The application must know both the authenticated user and the tenant context for each request.

## 2. A tenant-aware data model

A common model places tenant data under a tenant document:

    tenants/{tenantId}
      name: "North School"

    tenants/{tenantId}/members/{uid}
      role: "teacher"

    tenants/{tenantId}/tasks/{taskId}
      title: "Prepare lesson"
      createdBy: "user-123"

The path makes the tenant boundary visible. Queries naturally begin inside one tenant's collection. A membership document can describe the user's role within that tenant.

Another design stores a root-level collection and repeats `tenantId` on every document:

    tasks/{taskId}
      tenantId: "school-42"
      title: "Prepare lesson"

This can make cross-tenant administrative queries easier, but every query and rule must enforce the tenant field consistently. One missing filter can reveal another tenant's data.

Neither layout automatically secures the data. Security Rules and trusted server code must verify membership for every access path.

## 3. Security Rules must prove membership

A simplified rule idea for a tenant path is:

    service cloud.firestore {
      match /databases/{database}/documents {
        match /tenants/{tenantId}/tasks/{taskId} {
          allow read: if request.auth != null
            && exists(/databases/$(database)/documents/tenants/$(tenantId)/members/$(request.auth.uid));
        }
      }
    }

This is an illustration, not a complete production rule. A real design should validate roles, write fields, operation types, membership status, and any limits on rule document lookups. Test allowed and denied cases in the Emulator Suite.

For a root-level `tasks` collection, checking only that the user is signed in is not enough. The rule must confirm that the authenticated user belongs to the `tenantId` on the existing or incoming document, using an authoritative membership record or trusted claim design.

Never trust a tenant ID supplied by a client just because it appears in the URL or request body. The application must prove the caller has access to that tenant.

## 4. Rules are not query filters

Security Rules evaluate whether the query a client requests could return only permitted documents. They do not silently remove unauthorized documents from an otherwise broad query.

For example, if tasks have a `tenantId` field, a query that asks for every task may be rejected even if the UI intends to display only the current tenant's tasks. The client should query the tenant-specific set, and the rules should validate that tenant access. Still, query filters are not a replacement for rules: a malicious client can change the query.

Test with a user who belongs to tenant A and attempt to query tenant B. Test a broad query, a valid tenant query, a document read by direct path, and a write that tries to change the tenant field.

## 5. Roles and tenant claims

A user can have different roles in different tenants. For example, the same person might be an administrator in one workspace and a viewer in another. Store membership per tenant rather than putting one global `role` on the user profile.

Custom authentication claims can carry small, trusted authorization attributes when appropriate, but claims may be stale until refreshed and are not ideal for a large list of tenant memberships. For frequently changing memberships or many tenants, a membership document or trusted backend check may be more suitable. Keep role assignment restricted to trusted administrative code.

If using Identity Platform multi-tenancy, the authentication token can carry a tenant attribute. That is a distinct feature and setup choice; do not assume every Firebase Authentication project has that claim available by default.

## 6. Shared database, separate database, or separate project?

### Shared database with tenant paths

This is often simpler and cost-effective for many tenants with similar requirements. It requires disciplined paths, rules, tenant-aware indexes, cleanup, and tests.

### Multiple databases in one project

Separate databases can help isolate environments or some regional data groups. Each database has its own configuration concerns, and rules may need to be deployed for each database. A database boundary is stronger than a path convention for some operations, but it is not a substitute for IAM and application authorization.

### Separate projects

Separate projects can provide stronger operational separation for customers with distinct billing, access administration, or configuration needs. They increase deployment, monitoring, and support complexity. Choose based on real isolation requirements rather than assuming one layout fits all customers.

The right boundary depends on threat model, scale, compliance, billing, region, and operational capacity.

## 7. Trusted server code

Server client libraries typically authenticate through Google IAM and bypass Firestore Security Rules. A backend endpoint must therefore verify the user and tenant membership itself before it uses privileged server access. Do not assume client rules protect a server call.

Use least-privilege service identities, validate the tenant on every operation, and avoid accepting arbitrary collection paths from clients. Log tenant and request identifiers carefully without exposing sensitive data.

## 8. Tenant-safe operations beyond reads

Isolation includes more than query results:

- prevent users from creating documents under another tenant;
- prevent changing a document's `tenantId` after creation;
- scope search, exports, counters, and scheduled jobs by tenant;
- clean up only the intended tenant's data;
- include tenant context in application caches and idempotency keys;
- review rules when adding any new collection or subcollection.

A global export or cleanup script with elevated access can leak or delete data across tenants if its tenant filter is wrong. Make administrative jobs explicit, tested, and auditable.

## 9. Exercises with answers

### Exercise 1

Why is `request.auth != null` alone insufficient for reading a tenant's private tasks?

**Answer:** It proves only that a user is authenticated. It does not prove membership in the specific tenant whose tasks are being read.

### Exercise 2

If tasks are stored at `tasks/{taskId}` with a `tenantId` field, can Security Rules silently filter out documents from other tenants?

**Answer:** No. Rules are not filters. A query must be constrained so it can only return authorized documents, and rules must still validate access.

### Exercise 3

Why should membership roles usually be stored per tenant?

**Answer:** A user can have different roles in different organizations, so a single global role cannot accurately represent tenant-specific permissions.

### Exercise 4

Can a trusted server library rely on Firestore client Security Rules to protect its requests?

**Answer:** No. Server client libraries use IAM and bypass client Security Rules. The backend must perform authorization checks itself.

### Exercise 5

Name two operations, besides reading documents, that need tenant isolation.

**Answer:** Examples include writes, exports, scheduled jobs, cache keys, counters, deletion workflows, and search queries.

### Exercise 6

What should a rule prevent when a task already belongs to tenant A?

**Answer:** It should prevent an unauthorized user from changing the task's tenant identifier to tenant B or moving the record across tenant boundaries.

## Solved isolation challenge

**Challenge:** A teacher belongs to two schools but must see only the tasks in the currently selected school. Propose a data path, request check, and rule test.

**Solution:** Store tasks at `tenants/{tenantId}/tasks/{taskId}` and membership at `tenants/{tenantId}/members/{uid}`. When the teacher selects a school, the client queries that school's task subcollection. The Security Rule verifies authentication and membership for the path's `tenantId`; writes also validate fields and role. The UI selection is not itself proof of access. In the emulator, create a user who belongs to school A but not school B. Verify that a query and direct document read in A succeed, while querying or reading B fails. Also test a write that attempts to set another tenant ID in a root-level alternative model, and verify backend endpoints repeat the membership check because privileged server access bypasses client rules.

## Chapter checklist

- [ ] I identify the tenant context for every operation.
- [ ] I check tenant membership in rules or trusted backend logic.
- [ ] I understand rules do not filter broad queries.
- [ ] I prevent tenant ID changes and cross-tenant writes.
- [ ] I isolate caches, exports, jobs, and cleanup by tenant.
- [ ] I test cross-tenant denial cases, not only successful access.

## References

- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
