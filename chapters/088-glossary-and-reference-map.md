# Chapter 088: Glossary and Course Map

Use this chapter to review common Firestore terms and jump back to the course chapter that explains each idea. Chapter numbers below refer to files in this repository's `chapters` folder.

## Glossary

### A–C

- **Authentication:** Establishing who a user or service is, often by verifying a sign-in token.
- **Authorization:** Deciding what an authenticated user or service is allowed to do.
- **Batch write:** A group of known writes committed together without reading current values to choose the writes.
- **Cache:** A local copy of data that can improve responsiveness and support offline use. Cached data can be stale.
- **Collection:** A named group of documents.
- **Composite index:** An index that combines multiple fields to support a query with multiple filters or ordering fields.
- **Cursor:** A position in an ordered query result used to fetch the next or previous page.

### D–I

- **Document:** A record containing fields and values, stored inside a collection.
- **Document ID:** The identifier of a document within its collection.
- **Emulator:** A local development service that behaves like a Firebase product for testing without using production data.
- **Field:** A named value stored in a document, such as `status` or `createdAt`.
- **Firestore Rules:** Conditions evaluated for client SDK requests to control which reads and writes are allowed.
- **Hotspot:** A concentration of traffic on a narrow portion of a database's key space or on one frequently updated document.
- **Index:** An ordered structure Firestore uses to find documents that match queries.

### L–P

- **Listener:** A client subscription that receives updates when matching data changes.
- **Map:** A value that groups related fields inside a document.
- **Pagination:** Loading a large result set in smaller, ordered pages.
- **Parent document:** A document whose path is above another document path. Deleting the parent does not automatically mean every nested record is deleted.
- **Query:** A request that selects documents based on a collection, filters, ordering, and optional limits.
- **Quota:** A service limit on a resource or operation. Limits and billing behavior should be checked for the project's current plan and configuration.

### R–Z

- **Real-time update:** A change delivered to an active listener after data changes.
- **Subcollection:** A collection stored under a document path, such as `workspaces/w1/members`.
- **TTL (time to live):** A policy that removes documents after a configured expiration time. Cleanup is asynchronous.
- **Transaction:** A read-and-write operation that retries when concurrent changes conflict, helping preserve data invariants.
- **Trigger:** Backend code that runs in response to an event, such as a document creation. Trigger handlers should tolerate retries.
- **Write amplification:** Extra work created when one logical write updates multiple indexes or denormalized records.

## Course map

The course proceeds from first principles to a production project. Use these groupings to locate a topic quickly.

| Topic area | Chapters to revisit |
| --- | --- |
| Getting started, project setup, data model, limits, and relationships | 001–018 |
| CRUD operations, transforms, and safe write patterns | 019–026 |
| Queries, filters, ordering, indexes, pagination, and search | 027–037 |
| Real-time listeners and offline behavior | 038–041 |
| Security Rules, identity, validation, testing, and App Check | 042–050 |
| Trusted server access, functions, retries, counters, and contention | 051–056 |
| Bulk operations, migration, portability, backups, and TTL | 057–060 |
| REST access, locations, privacy, encryption, and index operations | 061–065 |
| Monitoring, profiling, cost, budgets, scaling, caching, and tenancy | 066–072 |
| Collaboration patterns, app examples, configuration, emulator, testing | 073–079 |
| CI/CD, troubleshooting, security review, readiness, and guided projects | 080–085 |
| Practice exercises with solutions | 086 |
| Final review quiz with answer key | 087 |
| Glossary and this course map | 088 |

## Quick decision guide

| If you need to… | Start by reviewing… |
| --- | --- |
| Decide where a piece of data belongs | Data modeling chapters 009–018 |
| Fix a query that asks for an index | Query and index chapters 027–037, then index deployment in 065 |
| Restrict access to one workspace | Rules and identity chapters 042–050, then multi-tenancy in 072 |
| Prevent a counter or inventory value from going out of range | Transactions 025 and 055, then inventory project 075 |
| Add a live screen | Listener chapters 038–041, then collaboration patterns 073–074 |
| Test a rule or feature locally | Rules testing 049 and emulator/testing chapters 077–079 |
| Estimate or control database spend | Pricing and budget chapters 068–069, then scaling and caching in 070–071 |
| Remove a user or workspace completely | Privacy/deletion chapter 063 and project/readiness chapters 083–085 |
| Prepare a release | CI/CD chapter 080, troubleshooting/security chapters 081–082, and readiness chapter 083 |

## How to use the map

If an idea is still unclear, return to the named chapter and work through its examples. Then complete the matching exercise in Chapter 086 and explain the answer in your own words. For a practical review, build one of the guided projects in Chapters 084–085 in a development project or emulator before adapting the design to a real application.

## Final completion checklist

- [ ] I can find a topic from its term or practical task.
- [ ] I can distinguish collections, documents, fields, and subcollections.
- [ ] I can explain the purpose of indexes, cursors, Rules, transactions, listeners, and TTL.
- [ ] I know which chapters to revisit for testing, cost, security, and deployment.
- [ ] I can use the quiz and solved exercises to identify topics that need another review.

## References

- [Firestore documentation](https://firebase.google.com/docs/firestore)
