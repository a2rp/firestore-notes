# Chapter 005: Create a Firebase Project and Choose a Database Location

## What you will create

A Firebase project is the home for app registrations and Firebase services. A Firestore database is a database resource inside that project. Before you store real records, decide which project is for development, who can administer it, and where the database should live.

## 1. Create a project for learning

In the Firebase Console, create a project with a clear name such as StudyPlanner-Dev. A project name is a label; the project ID is its unique identifier. Copy the project ID into your setup notes so you can confirm which environment your app is using.

For a learning app:

    project label: StudyPlanner-Dev
    project ID: study-planner-dev-7f3a
    purpose: local development and emulator experiments

The ID above is only an example. Project IDs must be unique and cannot be chosen arbitrarily after creation.

## 2. Separate environments

Use different Firebase projects for development, staging, and production when the application needs a real separation of data, access, or billing.

    StudyPlanner-Dev  -> sample users and test records
    StudyPlanner-Test -> integration checks and release candidates
    StudyPlanner-Prod -> real user accounts and production data

The extra setup is worthwhile: a development build should not accidentally overwrite a real customer's profile. Select the project explicitly in local configuration and CI.

## 3. Create the Firestore database

Open the Firestore section for your Firebase project and choose Create database. Read the available edition, mode, security starting rules, and location options carefully. The exact screen and product choices may change.

For a beginner Firebase client app, a common starting point is Firestore Standard edition in Native mode. Learn what test rules and production rules do before choosing the starting template.

Test mode can allow broad client access for a limited learning period, depending on the selected setup. It is not a secure final state. Production mode usually starts with client access denied until you add and deploy intended rules. Choose deliberately and review the deployed rules immediately.

## 4. Choose a location carefully

Choose a database location close to the users and backend services that access the data. A nearby region can reduce network delay. Also consider data residency requirements, availability design, and where Functions or other services will run.

Example: if most users and trusted backend code are in one region, putting Firestore in a far-away region can make every read feel slower. If your users are distributed internationally, compare regional and multi-region choices using current availability, latency, data-location requirements, and price.

Important: the location of a provisioned Firestore database cannot be changed in place. Moving to a new location requires planning a new database and a data migration.

## 5. Location and other Firebase resources

Do not assume that creating one Firebase resource automatically selects the location of every other resource. Firestore, Realtime Database, Cloud Storage buckets, and functions can have separate location settings, with some project-level dependencies depending on resource history.

Before provisioning, record the intended locations:

    Firestore database: selected database region or multi-region
    Storage bucket: selected bucket location
    Functions: chosen function region
    users: primary expected geographic area

Keep services that communicate frequently reasonably close when possible, while respecting product support and residency needs.

## 6. Access and billing basics

Give project access only to people who need it. Use named accounts and roles appropriate to the work. Avoid sharing one administrator login among a team.

Review the current billing plan, whether a payment method is required, what usage is charged, and how to create alerts. A budget alert is useful but is not necessarily a hard stop on usage.

Do not add personal or production data during setup. Create a few clearly fake records for practice.

## 7. Record setup decisions

Keep a short setup note in the repository or team documentation:

    Firebase project ID:
    Firestore database ID:
    edition and mode:
    database location:
    development or production:
    who can deploy rules:
    data classification:

Do not put secrets or private keys in this note.

## 8. Verify before continuing

After creation, confirm the project ID in the console, confirm the database ID and mode, inspect the location, and open the Security Rules tab. If you plan to use Firebase client SDKs, also confirm that the rules protect all data paths before connecting real users.

## Exercises with answers

### Exercise 1

Can you move an existing Firestore database to a different location by changing a setting?

**Answer:** No. The provisioned database location cannot be changed in place. Moving data requires a planned migration to another database.

### Exercise 2

Why use a different Firebase project for development and production?

**Answer:** It separates data, access, configuration, and billing, reducing the risk that experiments or test code affect real users.

### Exercise 3

Is Firestore test mode appropriate as a permanent security configuration?

**Answer:** No. It is a temporary starting point for development. Review and deploy rules that match the application's actual access needs.

### Exercise 4

What should you consider when choosing a location?

**Answer:** User and backend proximity, latency, availability, data residency, supported features, and cost. Also check locations of connected services.

### Exercise 5

Should the Firebase project name or project ID be used to verify the app environment?

**Answer:** Verify the project ID. Names are human-readable labels; the project ID is the unique identifier used by tools and configuration.

## Solved challenge: prepare three environments

**Challenge:** A team is starting a task app with local development, a staging release, and production users. Propose the setup steps.

**Solution:**

    create separate Dev, Staging, and Production Firebase projects
    choose explicit unique project IDs and record them in team setup notes
    provision each Firestore database with the intended edition, mode, and location
    give developers access to Dev and limited release staff access to Production
    use fake data in Dev and synthetic test data in Staging
    review rules and remove broad test access before connecting real clients
    configure CI so each deployment names its target project explicitly
    monitor usage and create budget alerts for each billable environment

## Chapter checklist

- [ ] I know the difference between a Firebase project and a Firestore database.
- [ ] I can identify the project ID used by my application.
- [ ] Development and production data are separated.
- [ ] I understand that database location is a consequential choice.
- [ ] I have reviewed the starting rules and current billing settings.

## References

- [Create a Cloud Firestore database](https://firebase.google.com/docs/firestore/quickstart)
