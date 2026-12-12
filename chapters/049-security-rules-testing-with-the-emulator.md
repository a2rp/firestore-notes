# Chapter 049: Security Rules Testing with the Emulator

## Learning goal

The Firestore Emulator lets you test Security Rules locally without risking production data. This chapter introduces automated tests for allowed and denied requests using the modular `@firebase/rules-unit-testing` library.

## Why use the emulator?

Rules can deny valid operations or accidentally allow dangerous ones. A test suite gives repeatable evidence for both outcomes. The emulator also provides request logs and rules evaluation details that make failures easier to understand.

Use a demo project ID for tests and make sure the app/test configuration connects to the local emulator. Do not point rule tests at a production project.

## Install and configure test tools

A JavaScript test project commonly uses:

    npm install --save-dev @firebase/rules-unit-testing
    npm install --save-dev firebase

Configure Firestore and the test project in `firebase.json` and the test environment. Exact test runner commands depend on the repository's framework. Start only the emulators needed for the test, for example the Firestore emulator.

The emulator loads the rules file configured in `firebase.json`. If the file path is missing or the rules are not loaded as expected, tests can run against permissive emulator behavior. Verify the rules file is present and intentionally loaded before trusting results.

## Initialize a rules test environment

Illustrative test setup using modern rules-unit-testing APIs:

    import {
      initializeTestEnvironment,
      assertFails,
      assertSucceeds
    } from "@firebase/rules-unit-testing";
    import { doc, getDoc, setDoc } from "firebase/firestore";
    import { readFile } from "node:fs/promises";

    let testEnv;

    beforeAll(async () => {
      testEnv = await initializeTestEnvironment({
        projectId: "demo-firestore-rules",
        firestore: {
          rules: await readFile("firestore.rules", "utf8")
        }
      });
    });

    afterAll(async () => {
      await testEnv.cleanup();
    });

The current rules-unit-testing package connects to the emulator and can create authenticated test contexts. Confirm the API shape for the installed version.

## Create authenticated and anonymous contexts

    const aliceDb = testEnv.authenticatedContext("alice").firestore();
    const bobDb = testEnv.authenticatedContext("bob").firestore();
    const anonymousDb = testEnv.unauthenticatedContext().firestore();

Each context behaves like a client with the specified identity. Use distinct users to prove one account cannot access another account's data.

## Seed test data without rules

Tests often need a fixture such as a task owned by Alice. Use `withSecurityRulesDisabled` to seed data as an admin-like test operation, then run assertions through normal authenticated contexts:

    await testEnv.withSecurityRulesDisabled(async (context) => {
      await setDoc(doc(context.firestore(), "tasks/task-1"), {
        ownerId: "alice",
        title: "Private task",
        done: false
      });
    });

Do not use a rules-disabled context for the operation under test; that would bypass the very rules you want to verify.

## Assert allowed and denied behavior

    await assertSucceeds(getDoc(doc(aliceDb, "tasks/task-1")));
    await assertFails(getDoc(doc(bobDb, "tasks/task-1")));
    await assertFails(getDoc(doc(anonymousDb, "tasks/task-1")));

For query rules, execute the exact `getDocs(query(...))` shape used by the application. A successful direct document read does not prove the list query is authorized.

## Clear state and test isolation

Emulator data can persist between test invocations. Clear the test project between tests or use unique IDs so test results do not depend on prior runs. Ensure cleanup runs even after a failure. Keep test contexts and active listeners cleaned up so the test process can exit.

## Negative tests are essential

Test that:

- anonymous users cannot access private records
- another user cannot read or update the record
- an owner cannot change protected `ownerId` or `createdAt`
- an extra privileged field such as `isAdmin` is rejected
- malformed types and oversized values are rejected
- a broad query fails when only owner-scoped access is allowed

The rule suite should check what must be denied as carefully as what should work.

## Understand what emulator tests prove

The emulator tests local rule behavior for the tested data and request patterns. They do not prove every production configuration is correct, nor do they test all billing, latency, or service availability behavior. Keep a deployment review and verify the correct ruleset reaches the intended project.

## Exercises with answers

### Exercise 1

Why should tests use a demo project ID and local emulator?

**Answer:** To avoid writing test fixtures to production and to run repeatable checks safely.

### Exercise 2

What is `authenticatedContext("alice")` used for?

**Answer:** It creates a test client context whose rules request is authenticated as Alice.

### Exercise 3

Why use `withSecurityRulesDisabled` when seeding fixture data?

**Answer:** It allows test setup to create initial data without the client rules blocking it; the actual operation under test must still use normal contexts.

### Exercise 4

What is the purpose of `assertFails`?

**Answer:** It verifies that a request is rejected, which is essential for negative security tests.

### Exercise 5

Does a successful `getDoc` test prove a list query works securely?

**Answer:** No. Test the exact query shape because list authorization is evaluated against all possible results.

### Exercise 6

What risk exists if emulator rules are not loaded from the intended file?

**Answer:** Tests may run with unexpected or open rules and falsely appear to pass.

## Solved challenge: test owner-only task access

**Challenge:** Seed a task owned by Alice, then verify Alice can read, Bob cannot read, and an anonymous user cannot read it.

**Solution:**

    await testEnv.withSecurityRulesDisabled(async (context) => {
      await setDoc(doc(context.firestore(), "tasks/task-1"), {
        ownerId: "alice",
        title: "Private task",
        done: false
      });
    });

    const aliceDb = testEnv.authenticatedContext("alice").firestore();
    const bobDb = testEnv.authenticatedContext("bob").firestore();
    const guestDb = testEnv.unauthenticatedContext().firestore();
    const taskPath = "tasks/task-1";

    await assertSucceeds(getDoc(doc(aliceDb, taskPath)));
    await assertFails(getDoc(doc(bobDb, taskPath)));
    await assertFails(getDoc(doc(guestDb, taskPath)));

Add tests for update, delete, malformed writes, and owner-constrained queries. Clear emulator data between test cases so fixtures remain independent.

## Chapter checklist

- [ ] I run rules tests against a local emulator and demo project.
- [ ] I load the intended rules file before tests.
- [ ] I seed fixtures separately from the requests under test.
- [ ] I test owner, stranger, anonymous, and malformed cases.
- [ ] I test actual query shapes and clean up emulator state.

## References

- [Test Security Rules](https://firebase.google.com/docs/rules/unit-tests)
