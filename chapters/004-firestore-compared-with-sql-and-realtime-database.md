# Chapter 004: Firestore Compared with SQL and Realtime Database

## Start with the app's questions

Choose a database by asking what the application must store, retrieve, update, and protect. A data store can be excellent for one workload and awkward for another.

Firestore is a document database. Realtime Database is a JSON-tree database. SQL databases organize structured records into tables and support relational joins and SQL queries. The same feature can often be built with more than one choice, but the data model and operating costs will differ.

## Firestore and SQL databases

In SQL, related information is commonly separated into tables and connected with keys. A query can join tables and calculate results across records.

In Firestore, data is organized as collections and documents. A document can contain nested maps and arrays. Firestore does not provide general-purpose SQL joins for client queries, so an app may read related documents separately or duplicate selected values to make a screen query straightforward.

Example relational model:

    users table: id, display_name
    tasks table: id, owner_id, title, done

Example Firestore model:

    users/user-123
      displayName: "Mina"

    tasks/task-456
      ownerId: "user-123"
      title: "Plan the lesson"
      done: false

Firestore can fit app experiences that retrieve bounded document sets, synchronize updates, and use Firebase client SDKs. A relational database may fit better when the product needs many joins, complex relational reporting, strict relational constraints, or workflows centered on SQL.

## Firestore and Realtime Database

Both are Firebase NoSQL databases with realtime synchronization capabilities, but their shapes and query models differ.

| Need | Cloud Firestore | Realtime Database |
| --- | --- | --- |
| Main shape | Collections and documents | One JSON tree per database instance |
| Queries | Indexed queries with compound filtering and sorting supported by the selected edition | Simpler query operations over the tree |
| Hierarchy | Documents can have subcollections; queries are scoped to a collection or collection group | Reads are tree-oriented and can include a subtree |
| Offline client support | Available for supported mobile and web SDKs; exact defaults differ by platform | Available for supported mobile clients; verify platform behavior |
| Presence | Not a native built-in presence feature | Has connection-state support that can power presence |
| Security | Firestore Security Rules for client SDKs; IAM for server libraries | Realtime Database Security Rules with their own rule model |

Use current product documentation for exact platform support, query capabilities, limits, pricing, and defaults. Features and limits change over time.

## Example: a private task list

A task app may need to show one user's tasks, sort by due date, filter to unfinished items, and update when another device changes a task. Firestore documents and indexed queries can express that access pattern clearly.

The app still needs a matching Security Rule and query constraint. Firestore does not infer privacy from a collection name such as privateTasks.

## Example: online presence

A collaborative app wants to show “Mina is online.” Realtime Database provides connection-state features that can help track presence. An app can store core business records in Firestore and use Realtime Database for presence, synchronizing the display state through trusted backend logic if required.

Using two databases means maintaining two data paths, rulesets, costs, and failure cases. Add a second database only if the feature justifies the extra complexity.

## Example: relational reporting

A sales reporting system needs to join customers, products, orders, and invoice lines for flexible finance queries. A relational database may be simpler for those reports. Firestore can still serve app-facing data, but copying all relational complexity into documents may make reports harder to maintain.

## Compare costs by operations, not slogans

Each product measures usage differently. Firestore commonly charges based on document operations, storage, and network; Realtime Database has its own usage model. A SQL database may include provisioned or managed compute and storage costs. Calculate the actual expected read, write, query, storage, and network patterns for your design.

For example, a screen that attaches many listeners or repeatedly fetches many documents may cost more than a paginated query with a well-chosen listener. Estimate using the current pricing calculator and then monitor real usage.

## Decision questions

Before choosing:

1. What are the top five reads and writes in the app?
2. Does the app need joins or flexible relational reports?
3. Does it need presence or a deeply synchronized tree?
4. Which SDKs and offline behaviors are required?
5. How will authorization be enforced and tested?
6. What do the likely usage and query patterns cost?
7. Can the team operate and debug the chosen technology?

## Exercises with answers

### Exercise 1

An app needs to join several relational tables for finance reporting. Which database should you evaluate?

**Answer:** Evaluate a relational SQL database. It naturally supports joins and relational reporting; Firestore may still be useful for a separate app-facing use case.

### Exercise 2

An app needs filtered, sorted documents and supports Firebase client SDKs. Which Firebase database is a reasonable starting point?

**Answer:** Firestore is a reasonable starting point. Confirm the required query, indexes, client platform, and pricing.

### Exercise 3

Which database has built-in connection state useful for tracking online presence?

**Answer:** Realtime Database has connection-state support. Firestore can participate in a presence solution when combined with Realtime Database and backend synchronization.

### Exercise 4

Does using Firestore remove the need to plan queries?

**Answer:** No. Model data around the queries, required indexes, access rules, and expected read volume.

### Exercise 5

Should an app use both Firestore and Realtime Database by default?

**Answer:** No. Use both only when a real feature need justifies maintaining separate data models, rules, monitoring, and costs.

## Solved challenge: recommend a data store

**Challenge:** A new mobile app stores user notes and labels. Users need offline reading, sorting by update time, and occasional live updates. There are no complex joins or presence requirement. Recommend an approach.

**Solution:**

    evaluate Firestore with the mobile SDK as the primary database
    model notes as documents with a stable owner UID
    query only the current user's notes and order by update time
    add the needed index and matching ownership rule
    use offline support where suitable and explain stale state to users
    add listeners only to screens that need live changes
    verify the design and cost with representative data

## Chapter checklist

- [ ] I can describe how Firestore differs from a SQL relational model.
- [ ] I know how Firestore differs from Realtime Database's JSON tree.
- [ ] I can identify a need for SQL joins or Realtime Database presence.
- [ ] I compare real access patterns and costs before choosing.
- [ ] I avoid adding databases without a clear feature reason.

## References

- [Firestore and Realtime Database](https://firebase.google.com/docs/database/rtdb-vs-firestore)
