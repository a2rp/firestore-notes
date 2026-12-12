# Chapter 080: CI/CD for Rules, Indexes, and Releases

## What you will learn

This chapter shows how to move Firestore Security Rules and indexes from local development into staging and production through a repeatable release process. You will learn what to test before deployment, how to choose a project explicitly, how to authenticate automation safely, and how to roll out a query together with its index.

## 1. What CI/CD means

**Continuous integration (CI)** automatically checks changes when code is committed or a pull request is opened. **Continuous delivery/deployment (CD)** moves reviewed changes into an environment using a repeatable process.

For Firestore, this can include:

- checking formatting and configuration files;
- running unit tests and emulator-based Security Rules tests;
- validating index definitions;
- deploying to a staging project;
- running application smoke tests;
- promoting an approved change to production.

The goal is not to deploy every change without thought. The goal is to make every deployment reproducible, reviewable, and directed at the correct project.

## 2. Keep rules and indexes in source control

Configure `firebase.json` to point to the intended Firestore Rules and index files. Commit those files alongside the application code. A simplified configuration might be:

    {
      "firestore": {
        "rules": "firestore.rules",
        "indexes": "firestore.indexes.json"
      }
    }

When rules are deployed through the CLI, the checked-in rules file can replace rules edited in the console. Keep the repository and console configuration synchronized, and review the exact diff before deployment.

Treat index definitions as code too. A query deployed without its required index may fail until the index is created and finishes building.

## 3. Example pipeline stages

A reliable pipeline can follow this sequence:

1. **Pull request:** lint files, run unit tests, and run Rules tests against the emulator.
2. **Merge to main:** deploy Rules and indexes to a staging project using explicit target selection.
3. **Staging verification:** wait for required indexes, run smoke tests, and confirm allowed/denied access.
4. **Production approval:** require an authorized reviewer for the production environment.
5. **Production deployment:** deploy the intended Firestore resources to the explicit production project.
6. **Post-deploy checks:** verify the release, inspect errors and latency, and keep a rollback or repair plan.

The workflow can deploy Rules and indexes together, or deploy them separately when the application release requires careful sequencing. Use partial deployment flags so a Rules-only change does not unintentionally deploy unrelated services.

## 4. Authenticate automation safely

Automation needs an identity with permission to deploy. Use Application Default Credentials or a supported workload identity approach for CI where available. Give the identity only the permissions it needs and scope it to the intended project.

Avoid storing a developer's personal login token in the pipeline. Long-lived credentials create rotation and exposure risks. Do not put credentials in the repository, build logs, or command-line arguments that CI may print. Store any required secrets in the CI secret manager, restrict who can read them, and rotate them if exposed.

Pin or deliberately manage CLI and SDK versions in the build environment. Unexpected CLI changes can alter deployment behavior. Update versions through a reviewed dependency change and check current CLI release notes when a command behaves differently.

## 5. Select the project explicitly

Do not rely on whichever Firebase project happened to be active in a runner. Use a configured alias or explicit project ID in every deploy command. For example:

    firebase deploy --only firestore:rules,firestore:indexes --project=my-app-staging

Before production deployment, the workflow should display or record the target project. A guard can compare the configured project ID with an expected production ID and stop if they differ.

If using multiple Firestore databases, also configure the intended database. Project selection and database selection are separate concerns.

## 6. Rules testing gates

Rules tests should cover successful and denied operations. Include a signed-out user, a normal member, another user's account, and privileged roles where applicable. Test field validation, protected fields, direct document access, query constraints, and tenant boundaries.

The pipeline should fail if:

- the Rules file cannot be loaded;
- a test unexpectedly succeeds or fails;
- the emulator is unavailable;
- the target project is ambiguous;
- configuration JSON is invalid.

Never make the pipeline fall back to the production database to “get the tests running.” A missing emulator should stop the test job.

## 7. Coordinate index and application rollout

When a new query requires a composite index, deploy the index first, wait until it is ready, then release code that uses the query. This avoids users reaching code that depends on a still-building index.

When removing a query, release code that no longer uses it, verify older clients and scheduled jobs no longer require the index, and then remove the index in a later change. Keep the index definition file synchronized with the deployed state.

For a Rules change that intentionally tightens access, ensure the application has migrated to the expected request pattern before production rollout. For a mistake, know how to redeploy the last known good ruleset quickly, while preserving the security boundary.

## 8. Staged rollout and verification

After deployment, verify more than “the command exited successfully.” Check:

- the intended project and database;
- the deployed Rules release or index state;
- one allowed user workflow;
- one denied access workflow;
- query success after index readiness;
- application error rate and latency;
- whether unexpected permission denials increased.

Keep an audit record with the commit ID, deployer identity, project, database, resources, and time. If the release causes problems, use a documented rollback or forward-fix process.

## 9. Example release record

    Commit: 4f23a10
    Environment: staging
    Project: my-app-staging
    Database: (default)
    Deployed: Firestore Rules and indexes
    Checks: emulator tests, query smoke test, denied-access test
    Result: passed

Do not include access tokens or private user data in the record.

## 10. Exercises with answers

### Exercise 1

Why should a deployment workflow use an explicit Firebase project target?

**Answer:** It prevents the workflow from depending on an unknown active project and reduces the chance of deploying to the wrong environment.

### Exercise 2

What should happen if the Firestore emulator fails to start in CI?

**Answer:** The test job should fail. It should not silently connect to a live project.

### Exercise 3

Why should an index often be deployed before application code that uses it?

**Answer:** The index may take time to build. Deploying the code first can make the query fail for users while the index is missing or building.

### Exercise 4

Why is a developer's personal long-lived login token a poor CI credential?

**Answer:** It ties automation to a person's account, can be difficult to scope and rotate safely, and can expose broader access if leaked.

### Exercise 5

If the CLI rules file differs from the console rules, what should the team do before deploying?

**Answer:** Review the diff, determine which rules are authoritative, update the checked-in file, test it, and understand that CLI deployment can overwrite the console configuration.

### Exercise 6

What should a post-deploy check verify besides command success?

**Answer:** The target project and database, the deployed Rules/index state, expected allowed and denied workflows, index readiness, and application errors or latency.

## Solved CI/CD challenge

**Challenge:** A pull request adds a new query and tighter Rules. Describe a safe automated release from development through production.

**Solution:** The pull request includes the query, matching index definition, Rules, and tests in source control. CI validates the JSON, runs unit tests, starts a demo-project Firestore emulator, loads the Rules, and tests owner, non-member, and invalid-write cases. After merge, the pipeline uses a least-privilege CI identity and an explicit staging project to deploy the index and Rules. It waits for index readiness, runs smoke tests for the new query, and verifies that unauthorized access is denied. A reviewer approves production promotion. The pipeline deploys to the explicit production project and intended database, records the commit and target, and checks application errors after deployment. If Rules block valid users, it follows a documented recovery path rather than opening broad access.

## Chapter checklist

- [ ] I version-control Firestore Rules and index definitions.
- [ ] I test Rules in the emulator before deployment.
- [ ] I use least-privilege CI identity and explicit project selection.
- [ ] I deploy indexes before code that depends on them.
- [ ] I require a review gate for production changes.
- [ ] I verify the deployed target and monitor the release afterward.

## References

- [Firebase CLI reference](https://firebase.google.com/docs/cli)
