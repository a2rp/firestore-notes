# Chapter 076: Environment Configuration and Project Aliases

## What you will learn

This chapter shows how to keep development, staging, and production Firebase projects separate. You will learn what Firebase CLI project aliases do, how to check the active target, how to organize configuration safely, and how to avoid deploying rules or indexes to the wrong project.

## 1. Why separate environments?

Development is where code changes quickly. Staging is where a release is tested with production-like settings. Production serves real users and data. Using one project for all three makes it easy for a test script, emulator seed, or unfinished rule to affect real users.

Separate Firebase projects provide separate databases, authentication users, configuration, and billing context. They do not automatically make the application safe: developers still need correct configuration and deployment discipline.

## 2. Firebase CLI project aliases

The Firebase CLI can associate aliases such as `dev`, `staging`, and `prod` with project IDs in a local `.firebaserc` file. The alias is a convenient label; it is not itself a separate security boundary.

Conceptual `.firebaserc` example:

    {
      "projects": {
        "dev": "my-app-dev",
        "staging": "my-app-staging",
        "prod": "my-app-production"
      }
    }

Create or manage aliases using the Firebase CLI prompts, then inspect the resulting file. You can list configured aliases and set an active alias from the project directory. A one-off command can also use an explicit `--project` flag, which is useful in automation because the target is visible in the command.

## 3. Confirm the target before deploying

Before deploying rules, indexes, functions, or hosting:

1. Move to the expected project directory.
2. Check which Firebase project is active.
3. Check the alias-to-project mapping.
4. Prefer an explicit project flag in CI.
5. Deploy only the intended resources.
6. Confirm the deployment result and target in the console or CLI output.

Example workflow:

    firebase use staging
    firebase use
    firebase deploy --only firestore:rules,firestore:indexes --project staging

The alias name `staging` must be configured correctly. For a production release, use an approved environment and review process rather than relying on whichever project was active in a previous terminal session.

## 4. `firebase.json` and `.firebaserc`

`firebase.json` describes project-local deployment configuration, such as which rules or index file to deploy. `.firebaserc` maps aliases to Firebase project IDs and may also contain deploy-target settings.

Whether to commit `.firebaserc` depends on the repository. For a team application, sharing aliases can help keep the team consistent. For an open-source template or public starter, committing someone else's project ID or personal alias setup may be inappropriate. Decide deliberately and document how contributors select their own project. `firebase.json` usually belongs in source control because it describes deployment configuration rather than a private credential.

Neither file should contain service-account private keys, passwords, encryption keys, or other secrets. Use a managed secret store or CI secret mechanism for credentials.

## 5. Client app configuration versus secrets

Web and mobile Firebase client configuration often includes project identifiers and API key values used to route requests. Those values are not a replacement for database security. Firestore Security Rules, Authentication, App Check where appropriate, and server IAM protect access.

Never include privileged service-account credentials in a client bundle. Keep server secrets outside source code and restrict who can read them. Avoid assuming that a value is secret just because it is placed in a `.env` file; a web build may embed environment variables into downloadable JavaScript.

Use distinct client configuration for each environment so a development build cannot accidentally read or write production data. Display the environment clearly inside non-production builds and consider safeguards that prevent local test scripts from targeting production.

## 6. Multiple databases

A project can have multiple Firestore databases in supported configurations. The CLI's active project and the database ID are separate choices. If your project uses a non-default database, make sure the command, app SDK initialization, rules deployment, index configuration, and monitoring target the intended database.

Do not assume that a project alias selects a database. An alias selects a Firebase project. Database selection must be configured or passed separately according to the tool and SDK.

## 7. Safe CI configuration

For a deployment pipeline:

- use a dedicated identity with least-privilege permissions;
- select the project explicitly;
- store credentials in the CI secret system or workload identity;
- validate and test rules before deployment;
- deploy indexes before application code that depends on them;
- deploy to staging first, then production through an approval process;
- record the commit, target project, and deployed resources.

Avoid long-lived user refresh tokens or service-account keys checked into files. If a credential is exposed, revoke or rotate it and inspect logs for use.

## 8. Common environment mistakes

- The terminal remains pointed at production after yesterday's task.
- A CI variable is missing, so a default project is used unexpectedly.
- A `dev` alias maps to the production project ID.
- A deployment updates rules but not the intended database.
- Local test data is seeded into a real project.
- A client build uses production configuration during development.
- A secret is placed in a public repository or compiled into client code.

Prevent these with explicit project selection, pre-deploy checks, separate test projects, and reviewable configuration.

## Exercises with answers

### Exercise 1

What does a Firebase CLI alias such as `staging` represent?

**Answer:** It is a local label mapped to a Firebase project ID. It does not create a security boundary or select a database by itself.

### Exercise 2

Why is `--project` useful in a CI deployment command?

**Answer:** It makes the intended project explicit in the command and avoids relying on an unknown active project left in the environment.

### Exercise 3

Should a service-account private key be committed in `.firebaserc`?

**Answer:** No. `.firebaserc` maps project aliases; privileged credentials belong in a secure secret or identity system, not source control.

### Exercise 4

Does setting the alias to `prod` automatically select a non-default Firestore database?

**Answer:** No. The alias selects a project. The database ID is a separate setting.

### Exercise 5

Why should a local development build use a different Firebase project from production?

**Answer:** It reduces the chance that test data, experimental rules, or unfinished code will affect real users and production records.

### Exercise 6

What should a team decide before committing `.firebaserc` to a public template?

**Answer:** Whether the project ID and alias mapping are appropriate to share. Public templates should generally avoid embedding a maintainer's project-specific alias file and should explain how contributors configure their own project.

## Solved deployment challenge

**Challenge:** A developer is ready to deploy Firestore rules and indexes, but the terminal may still be on production. Give a safe staging-first command sequence.

**Solution:** First inspect the Firebase alias mapping and select the staging project. Confirm the active project by listing the CLI's selected target. Run rules tests and validate the index configuration locally. Deploy only the intended Firestore resources with an explicit staging project flag. Verify the rules and indexes in staging and run application tests. For production, use the approved release process and explicitly name the production project in CI or the release command. Record the commit and deployment target. Never rely on the previous active project being correct.

## Chapter checklist

- [ ] I keep development, staging, and production projects separate.
- [ ] I understand aliases are labels, not security boundaries or database selectors.
- [ ] I check the project target before every deployment.
- [ ] I keep secrets out of Firebase configuration files and client builds.
- [ ] I explicitly select both the project and database where relevant.
- [ ] I configure CI with least privilege and an auditable deployment target.

## References

- [Firebase CLI project aliases](https://firebase.google.com/docs/cli#project_aliases)
