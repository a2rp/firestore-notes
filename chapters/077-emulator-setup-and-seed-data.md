# Chapter 077: Emulator Setup and Seed Data

## What you will learn

This chapter shows how to run Firestore locally with the Firebase Local Emulator Suite, connect an application to it, create repeatable seed data, and avoid accidentally writing test records into production. The emulator is useful for development and testing, but it does not reproduce every production behavior or limit.

## 1. Why use an emulator?

An emulator runs a local version of supported Firebase services on your computer. Your application can use it to prototype screens, test reads and writes, check Security Rules, and run integration tests without changing live records.

Whenever possible, use a demo project ID with the emulator. A demo project has no live Firebase resources; if code accidentally tries to call a service that is not running in an emulator, the operation fails instead of reaching a real project. This is safer than using a real project ID and relying on everyone to remember which service is emulated.

## 2. Configure emulator services

Initialize Firebase configuration in your project and select the Firestore emulator. The CLI writes or updates `firebase.json`. A simplified example is:

    {
      "firestore": {
        "rules": "firestore.rules",
        "indexes": "firestore.indexes.json"
      },
      "emulators": {
        "firestore": { "port": 8080 },
        "ui": { "enabled": true, "port": 4000 }
      }
    }

Use the CLI-generated structure as the source of truth for the installed version, especially if the project has named databases or other emulators. Start the Firestore emulator from the project root with the Firebase CLI. The Emulator UI can help inspect documents, logs, and rules activity.

Use one consistent project ID for the app configuration, CLI invocation, and related emulators. A project mismatch can prevent emulated Authentication, Firestore, and Functions from interacting correctly.

## 3. Connect a web app to the emulator

With the modular JavaScript SDK, connect the Firestore instance to the local emulator during local development:

    import { getFirestore, connectFirestoreEmulator } from "firebase/firestore";

    const db = getFirestore(app);

    if (useLocalEmulator) {
      connectFirestoreEmulator(db, "127.0.0.1", 8080);
    }

`useLocalEmulator` should come from an explicit local configuration that is not enabled in a production build. Configure the emulator connection before making Firestore calls. The host and port depend on your local setup and whether the app runs in a container or another device.

Mobile and server SDKs have their own connection methods and host rules. Follow the SDK-specific setup. For a server process, the emulator is commonly selected with an environment variable such as:

    FIRESTORE_EMULATOR_HOST=127.0.0.1:8080

Do not set emulator hosts in production. Add a startup check or build-time guard so production cannot silently connect to a local address.

## 4. Seed data for repeatable tests

Seed data is a known baseline of documents used to make development and tests reproducible. For a small project, a script can write example users, workspaces, tasks, or catalog entries to the emulator. Keep test data synthetic; never copy real customer data into a local seed file.

Example seed dataset:

    workspaces/demo-workspace
      name: "Sample Workspace"

    workspaces/demo-workspace/tasks/task-1
      title: "Read the emulator guide"
      status: "open"

Use stable IDs in a seed script so rerunning it can update or replace the same test documents instead of creating duplicates. Decide whether each test needs a clean database or a shared baseline.

## 5. Export and import a baseline

The Emulator Suite can export local emulator data and import it on a later start. A team can create a baseline once, review it, and share it for tests that need the same starting state. Importing into a running emulator can replace its in-memory state, so treat import paths and commands carefully.

An example workflow is:

    firebase emulators:start --project demo-study --import=./emulator-data

To preserve the changed state on shutdown, use the export-on-exit option with the directory appropriate to your workflow. The exact syntax is supported by the installed Firebase CLI. Store only intended synthetic data in the export directory and review its size before committing it.

For CI, a command that starts emulators, imports a baseline, runs tests, and exits is often more reliable than expecting a developer to keep a terminal open manually.

## 6. Seed scripts versus exported snapshots

Use a seed script when you want the dataset to be understandable as code, parameterized, or regenerated from a clean state. Use an emulator export when preserving a particular service state is more convenient. Both approaches should be deterministic and safe to rerun.

Do not commit a large emulator export blindly. It may contain unexpected data, local configuration, or unnecessary binary files. Keep a short README explaining how to create or refresh the baseline.

## 7. Emulator limitations

The emulator is designed for local development and testing, not as an exact production replica. Certain managed behaviors, performance characteristics, quotas, billing, IAM, geographic latency, or service integrations may differ or be unavailable. A passing emulator test does not guarantee production-scale behavior.

Use the emulator for rules behavior, basic data workflows, UI integration, and deterministic tests. Use staging load tests and production monitoring for scale, latency, billing, and service-specific behavior.

## 8. Common safety mistakes

- Running the app against production because emulator connection code never executed.
- Using a real project ID while only some Firebase services are emulated.
- Connecting to the emulator after the app has already created Firestore requests.
- Seeding test data into a live database.
- Importing a snapshot that overwrites a developer's current emulator state.
- Treating emulator performance as a production benchmark.
- Sharing real user data in seed scripts or exported fixtures.

Use an obvious local environment banner, a demo project where possible, and a startup log that states whether the app is connected to the emulator.

## 9. Exercises with answers

### Exercise 1

Why is a demo project ID safer for emulator testing than a real project ID?

**Answer:** A demo project has no live resources, so accidental requests to non-emulated services fail rather than modifying real data or causing usage.

### Exercise 2

When should a web app call `connectFirestoreEmulator`?

**Answer:** During local development, before making Firestore requests, and only when an explicit local configuration says to use the emulator.

### Exercise 3

What makes a seed script deterministic?

**Answer:** It creates the same known dataset each time, often using stable document IDs and controlled values rather than random data that changes every run.

### Exercise 4

Can an emulator test prove the production database can handle the expected traffic volume?

**Answer:** No. Emulator behavior and performance are not an exact production replica. Use realistic load testing and production monitoring for capacity conclusions.

### Exercise 5

What should you check before importing an emulator export?

**Answer:** Confirm the path and project, understand that it may replace in-memory emulator state, and ensure the snapshot contains only intended synthetic data.

### Exercise 6

Why should seed data avoid real customer records?

**Answer:** It reduces privacy and security exposure, avoids accidental disclosure in source control, and keeps tests independent of production data.

## Solved emulator setup challenge

**Challenge:** A web app should use a local Firestore emulator for development and never connect to a production database from its local test suite. Design the safety steps.

**Solution:** Configure the Local Emulator Suite in the project and use a demo project ID consistently in the CLI and app. Start the Firestore emulator and connect the web SDK to `127.0.0.1` on the configured port before any reads or writes. Enable this only through an explicit development setting and add a guard that fails tests if the emulator setting is absent. Seed synthetic documents with stable IDs or import a reviewed baseline. In CI, run the emulator and tests together so the suite cannot fall back to a live service. At startup, log a clear “emulator connected” message; in production, verify the emulator code path is disabled. Keep real credentials and customer data out of the test setup.

## Chapter checklist

- [ ] I can start the Firestore emulator from the project configuration.
- [ ] I use one matching project ID across CLI and app configuration.
- [ ] I connect before making any database request.
- [ ] I use synthetic, deterministic seed data.
- [ ] I understand import can replace emulator state.
- [ ] I do not treat emulator behavior as a production load or billing guarantee.

## References

- [Firestore Emulator](https://firebase.google.com/docs/emulator-suite/connect_firestore)
