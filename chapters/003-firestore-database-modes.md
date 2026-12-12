# Chapter 003: Firestore Database Modes

## First separate two ideas

People use the word “mode” to describe more than one Firestore choice. Keep these ideas separate:

- **Edition** describes a product capability and pricing package, such as Standard or Enterprise.
- **Operating mode/API** describes how applications interact with a database, such as Firestore Native mode or a compatibility mode for MongoDB clients in supported Enterprise setups.

The exact options available depend on the current product, project, location, and creation flow. Always read the choices shown for the database you are creating.

## Firestore Standard edition

Standard edition is the usual starting point for Firebase applications. It provides the familiar Firestore document model and Core operations: create, read, update, delete, queries, realtime listeners, and supported offline behavior for client SDKs.

Standard edition uses indexes for supported query operations. Many single-field indexes are managed automatically; some compound query shapes need a composite index. This course's main client-side examples target the familiar Native mode and Core operations unless a chapter says otherwise.

Example app: a web task planner uses the Firebase Web SDK, listens to a query for the current user's tasks, and enforces access with Firestore Security Rules.

## Enterprise edition

Enterprise edition adds a broader query engine and more controls. Depending on the selected operating mode, it can support Native mode with Core and Pipeline operations or MongoDB-compatible operations. The query and indexing model can differ from Standard edition.

Do not assume that an example written for Standard Core operations, Firebase client SDKs, or Security Rules automatically works the same way with every Enterprise API or MongoDB-compatible client. Confirm supported clients, access controls, operational features, and pricing before choosing.

Example decision: a product team already uses MongoDB drivers and tools and wants a compatible managed option. It should evaluate the Enterprise compatibility mode against its feature, security, migration, and cost requirements rather than assuming it is identical to a self-managed MongoDB server.

## Native mode and older Datastore terminology

Firestore Native mode is the document model commonly used by Firebase apps. It supports Firebase client SDK workflows such as realtime listeners and offline persistence where supported by the platform.

You may also encounter “Datastore mode” in Google Cloud documentation and older application material. It refers to a different compatibility and API path for certain workloads. A project using Datastore mode should not be treated as if it were a normal Firebase client-SDK Native-mode database.

Before migrating or creating a production database, verify the mode and edition shown in the Google Cloud or Firebase setup flow. Do not infer it from the word “Firestore” alone.

## How to choose for a new project

For a beginner Firebase app that needs client SDKs, realtime updates, and Security Rules, start by evaluating Firestore Standard edition in Native mode.

Consider a different edition or mode only when you have a concrete requirement, such as a needed query capability, an existing compatible application, a specific operational requirement, or measured performance evidence.

Ask these questions:

1. Which client or server SDKs must the application use?
2. Does the app require realtime listeners or offline persistence?
3. Are queries supported by the chosen API and its index model?
4. Can the security model enforce the required user access?
5. What are the region, migration, backup, and billing implications?
6. Can the team test the selected mode with a representative workload?

## Mode choice is an architecture decision

Choosing a database option affects the data access layer, supported clients, query design, indexes, migration plan, and operating cost. It is not a cosmetic toggle.

For example, a simple task app does not need an advanced database mode merely because it has many documents. First model its access patterns, use indexes, paginate queries, and measure behavior. Consider a different mode only if a verified requirement remains unsatisfied.

## A safe evaluation checklist

- Create a development database rather than experimenting on production.
- Record the exact edition, mode, location, and API used by the project.
- Confirm that each SDK in the app supports the chosen option.
- Test important queries with realistic sample data.
- Test access controls with allowed and denied users.
- Compare current pricing for the expected read, write, storage, and network pattern.
- Plan how to export, migrate, or recover data before committing production workloads.

## Exercises with answers

### Exercise 1

Are “edition” and “operating mode” synonyms?

**Answer:** No. Edition describes a capability/pricing offering; operating mode describes an API or compatibility path. The creation flow may present both choices.

### Exercise 2

Which is the common beginner choice for a Firebase client app that needs listeners and offline behavior?

**Answer:** Evaluate Firestore Standard edition in Native mode first, while checking that the desired feature is supported by the app's platform SDK.

### Exercise 3

Can you assume every Native-mode Firebase SDK example works with a MongoDB-compatible client?

**Answer:** No. The APIs and feature behavior can differ. Check the support matrix and test the chosen client against the selected database option.

### Exercise 4

Should a small task app switch to Enterprise solely because its data collection is growing?

**Answer:** Not without evidence. First optimize the data model, query, indexes, pagination, and usage. Choose an edition based on a concrete feature or operational need.

### Exercise 5

Why record the database mode and edition in project setup notes?

**Answer:** It makes SDK, query, security, migration, and billing assumptions explicit for everyone who works on the project.

## Solved challenge: select a database option

**Challenge:** A beginner is building a mobile app with user-owned notes, realtime updates, and offline access. There is no existing MongoDB code and no special query requirement. Recommend a starting choice and a verification plan.

**Solution:**

    start by evaluating Firestore Standard edition in Native mode
    confirm the selected mobile SDK supports required realtime and offline behavior
    model notes and owner access before storing real user data
    test reads, writes, and denied cross-user access in the Emulator Suite
    estimate current usage and costs with representative operations
    record the database edition, mode, and location in the project README
    revisit the choice only if measured needs or a required feature justify it

## Chapter checklist

- [ ] I can distinguish an edition from an operating mode.
- [ ] I know why Native mode is common in Firebase client applications.
- [ ] I will check current mode, SDK support, and pricing before production.
- [ ] I will select an advanced option to meet a real requirement, not as a guess.
- [ ] I can explain why mode selection affects architecture and migration.

## References

- [Choose a Firestore mode](https://firebase.google.com/docs/firestore/enterprise/choose-an-edition)
