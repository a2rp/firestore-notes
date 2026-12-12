# Chapter 078: Unit, Integration, and Security Rules Testing

## What you will learn

This chapter introduces a practical Firestore testing strategy. You will distinguish unit and integration tests, test Security Rules with authenticated and unauthenticated users, create controlled test data, and run tests against the local emulator in repeatable automation.

## 1. Why test database behavior?

A feature can appear correct in the UI while the database accepts unsafe writes or rejects valid ones. Tests help verify the complete contract:

- the application stores the expected document shape;
- a permitted user can read or write;
- an unauthorized user is denied;
- invalid fields are rejected;
- queries work with realistic records;
- error and retry behavior is handled.

Security tests should include denial cases. A test suite that proves only that the owner can read their own record does not prove another user cannot read it.

## 2. Unit tests versus integration tests

A **unit test** checks a small piece of logic in isolation, such as a function that validates an order quantity or maps a document into a model.

An **integration test** connects multiple parts, such as the SDK, Security Rules, emulator, and application repository layer. It verifies that the pieces work together.

A useful Firestore suite can have:

- pure unit tests for business calculations;
- emulator-based Rules tests for authorization and data validation;
- repository integration tests for CRUD/query behavior;
- staging or load tests for production-scale behavior.

The emulator is excellent for many deterministic behaviors, but it is not a substitute for production-scale load tests or every managed service behavior.

## 3. Test Rules against the emulator

The `@firebase/rules-unit-testing` package can initialize a test environment, load rules, and create contexts representing authenticated or unauthenticated users. The authenticated context can supply a mock user ID and token claims. These tests safely target the local emulator rather than live data.

Illustrative JavaScript setup:

    import { initializeTestEnvironment } from "@firebase/rules-unit-testing";
    import { readFileSync } from "node:fs";

    const testEnv = await initializeTestEnvironment({
      projectId: "demo-study",
      firestore: {
        rules: readFileSync("firestore.rules", "utf8")
      }
    });

In a test, create a context for a user and use its Firestore instance. The testing library also provides helpers such as `assertSucceeds` and `assertFails` to check whether an operation is allowed or denied.

    const alice = testEnv.authenticatedContext("alice");
    const bob = testEnv.authenticatedContext("bob");
    const guest = testEnv.unauthenticatedContext();

Exact imports and setup can vary with SDK versions. Follow the API for the package version installed in your project.

## 4. Build an access matrix

Before writing tests, list the actors and expected actions:

    Actor       Read own profile   Read other profile   Update own role
    Alice       allowed            denied               denied
    Bob         allowed            denied               denied
    Guest       denied             denied               denied
    Admin job   controlled         controlled           controlled

For a workspace application, the matrix might include owner, editor, viewer, non-member, and signed-out user. Turn each cell into at least one test. Test direct document paths as well as query requests.

## 5. Seed data without accidentally bypassing the test

Test setup often needs to create documents before running client rule tests. The testing library offers a rules-disabled context for trusted setup. Use it only to arrange test data; perform the actual assertion with the authenticated or unauthenticated client context.

Example pattern:

    await testEnv.withSecurityRulesDisabled(async (context) => {
      const adminDb = context.firestore();
      await adminDb.doc("users/alice").set({ displayName: "Alice" });
    });

Then test the user operation with `alice.firestore()`. If the test accidentally performs every operation through the rules-disabled context, it may pass even though real clients would be denied.

## 6. Test data isolation and cleanup

Emulator data can persist across tests in one emulator session. Without cleanup, one test may pass only because a previous test created a needed document. Reset data between tests or use unique IDs and a well-defined seed step.

After tests complete, clean up the testing environment and stop active listeners. If tests run in parallel, give each test isolated document paths or separate emulator instances where necessary. Shared records can create flaky failures.

Use synthetic test data. Do not copy production user records into test fixtures.

## 7. What to test for Firestore Rules

For each collection or document boundary, test:

- unauthenticated reads and writes;
- owner reads and allowed updates;
- another user's attempted read or write;
- tenant or workspace membership;
- role-specific permissions;
- required fields and supported types;
- attempts to modify protected fields;
- extra fields the client should not write;
- query restrictions and direct document access;
- deletion and subcollection behavior.

Rules evaluate operations, not the UI. Test with a client that directly targets the database path instead of only clicking through the application.

## 8. Test queries and indexes

Use representative documents to test query filters, ordering, pagination, and empty results. The emulator can help validate application behavior, but production index readiness and performance still need a staging or production-aware deployment test. Ensure required index definitions are checked in and deployed to the environment where queries run.

Test both first-page and next-page cursor logic. Include records with tied timestamps so the chosen ordering behaves consistently.

## 9. Run tests in automation

The Firebase CLI can run emulators for a test command and then shut them down. A CI sequence should:

1. install pinned dependencies;
2. start the needed emulator services with a consistent demo project ID;
3. load the rules and synthetic seed data;
4. run the unit and integration tests;
5. export diagnostic logs if tests fail;
6. stop emulator processes and report the test result.

Do not give test jobs privileged credentials for production. The test should fail closed if the emulator is unavailable rather than silently connecting to a live database.

## 10. Example test cases

For a private user profile:

1. Alice reads `users/alice` — succeeds.
2. Bob reads `users/alice` — fails.
3. A guest reads `users/alice` — fails.
4. Alice changes her display name — succeeds if allowed.
5. Alice changes her role to `admin` — fails.
6. A client adds an unexpected private field — fails if the schema disallows it.

For a workspace task, add membership and role cases. An editor may update a task title, a viewer may read but not write, and a non-member must be denied even if they know the document ID.

## Exercises with answers

### Exercise 1

Why should a Security Rules test suite include users who must be denied?

**Answer:** Denial tests verify that private data cannot be accessed by another user, a guest, or a user with the wrong role. Success tests alone do not prove isolation.

### Exercise 2

What is a safe use of a rules-disabled test context?

**Answer:** Creating fixture data during test setup. The operation being tested must then run through the normal authenticated or unauthenticated context.

### Exercise 3

Why can tests become flaky if emulator data is not cleared between runs?

**Answer:** A test may depend on data left by another test, or duplicate records may affect query results. Each test needs a known isolated starting state.

### Exercise 4

Can a passing emulator test prove a query will have low latency under production traffic?

**Answer:** No. The emulator is for local behavior and functional tests; realistic load tests and monitoring are needed for performance and scale.

### Exercise 5

Should a CI job fall back to production if the emulator fails to start?

**Answer:** No. It should fail safely. A test suite should never silently write to live production data.

### Exercise 6

Name four useful Rules tests for a private profile document.

**Answer:** Owner can read; another user is denied; unauthenticated access is denied; owner cannot modify protected role fields. Other valid cases include schema validation and unexpected-field rejection.

## Solved testing challenge

**Challenge:** Write a test plan for `workspaces/{workspaceId}/tasks/{taskId}` where editors can update task titles, viewers can read, and non-members cannot access the workspace.

**Solution:** Initialize the Rules test environment with the repository's actual rules and a demo project ID. Seed one workspace and membership records for an editor and viewer through a rules-disabled setup context. Create test contexts for the editor, viewer, non-member, and guest. Assert that the editor can read and update the title, but cannot change the workspace ID or protected owner field. Assert that the viewer can read but cannot update. Assert that the non-member and guest cannot read or write even when they know the task path. Test a query in the workspace and a direct document read. Clear Firestore data between cases and clean up the environment. Run the suite in CI with only the Firestore emulator and make the job fail if it cannot connect to that emulator.

## Chapter checklist

- [ ] I distinguish unit tests, emulator integration tests, and load tests.
- [ ] I test both allowed and denied Security Rules behavior.
- [ ] I use rules-disabled contexts only for trusted test setup.
- [ ] I reset or isolate emulator data between tests.
- [ ] I test direct reads, queries, field validation, and protected fields.
- [ ] I configure CI to use the emulator and fail safely if it is unavailable.

## References

- [Firestore Emulator Suite: Security Rules unit tests](https://firebase.google.com/docs/rules/unit-tests)
