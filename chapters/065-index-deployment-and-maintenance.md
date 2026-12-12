# Chapter 065: Index Deployment and Maintenance

## What you will learn

In this chapter, you will learn how indexes relate to queries, how to capture index definitions as code, how to deploy them between environments, and how to maintain them safely. The examples use the Firebase CLI index configuration format commonly used with Firestore Standard workflows; index options can vary by edition and API, so verify the schema for your database.

## 1. Why indexes matter

Firestore uses indexes to find matching documents efficiently. A simple query may work with automatic single-field indexes. A query that combines filters or ordering can require a composite index. When a query needs an index that is not present, Firestore typically returns an error with guidance for creating it.

An index is not just a performance switch. It is a stored data structure that must be maintained as documents change. More indexes can increase storage use and add work to writes. Create indexes for real query patterns, not for every field combination you can imagine.

Example query need:

    collection: tasks
    filter: status equals "open"
    order by: createdAt descending

The index must support the collection scope and the relevant fields and order. A query on `status` alone may work without that composite index, while adding the sort may require it.

## 2. Indexes as code

Manual console changes can be quick during exploration, but a production project should keep index definitions in version control. This makes the intended configuration reviewable and reproducible across development, staging, and production.

The Firebase CLI commonly stores index definitions in a file named `firestore.indexes.json`. A simplified configuration can look like:

    {
      "indexes": [
        {
          "collectionGroup": "tasks",
          "queryScope": "COLLECTION",
          "fields": [
            { "fieldPath": "status", "order": "ASCENDING" },
            { "fieldPath": "createdAt", "order": "DESCENDING" }
          ]
        }
      ],
      "fieldOverrides": []
    }

The exact accepted properties depend on the selected Firestore edition and index type. Let the CLI initialize a valid template or export the existing configuration, then make small reviewed changes.

## 3. Connect configuration to a project

A typical project setup contains a Firebase configuration file that identifies the index file. For example:

    {
      "firestore": {
        "indexes": "firestore.indexes.json"
      }
    }

Deploying only Firestore configuration can be done with a command such as:

    firebase deploy --only firestore:indexes

The exact CLI options and multi-database configuration should be checked for your installed CLI version. Before deploying, confirm the active Firebase project or use an explicit project alias. A command sent to the wrong project can create unnecessary indexes or affect production configuration.

An example project alias setup may include:

    firebase use --add
    firebase use staging
    firebase deploy --only firestore:indexes

Aliases are labels configured in the local project. Verify the resolved project before every production deployment. Do not rely only on a terminal prompt color or the last project you remember selecting.

## 4. From query error to index definition

When a query needs a composite index:

1. Reproduce the query in a development or test project.
2. Read the missing-index error and inspect the fields and ordering it proposes.
3. Confirm the query is truly needed and that the data model is sensible.
4. Add or export the matching index definition into the repository.
5. Review the diff and deploy to a non-production project.
6. Wait for the index to finish building before testing the query.
7. Deploy to production through the normal release process.

An index can take time to build, especially when existing data must be scanned. A successful deployment command does not necessarily mean the index is immediately ready. Check its status and test the query after it reaches the ready state.

## 5. Keep console changes synchronized

If someone creates or edits an index in the console, update the checked-in configuration too. Otherwise the next deployment may not reproduce the console state, and a new developer may not know which queries depend on it.

You can export or list existing index definitions with supported CLI commands. Review the output and compare it with the repository file. If the console contains unknown indexes, find out which query or service depends on them before deleting anything.

Use pull requests or code review for production index changes. The review should explain which application query requires the index and which environment has been tested.

## 6. Field overrides and index exemptions

Some fields are not queried and may be large or frequently updated. A field override can change which single-field indexes Firestore maintains for that field. This can reduce index storage or write work when the field is not used for indexed queries.

Do not disable an index simply because a field looks unimportant. First search the application for every query that uses it, including collection-group queries and administrative jobs. After an exemption, run the test suite and representative queries. Index exemptions and TTL configuration can share a field-level configuration in supported setups, so review the full configuration rather than overwriting one setting.

## 7. Removing obsolete indexes safely

An old index may be unused, but deleting it too early can break a rarely used screen, scheduled job, or older app version. Before removal:

- identify the query it supported;
- search client and server code for that query;
- examine deployments and supported app versions;
- check monitoring or logs if available;
- remove it in a lower environment first;
- keep a rollback path and restore the definition if needed.

Remember that deleting an index can also take time. Coordinate index removal with application releases so a new query is not deployed before its required index exists.

## 8. A safe release sequence

For a new query that depends on an index, a safe sequence is often:

1. Add the index definition to version control.
2. Deploy the index to the target database.
3. Wait for it to become ready.
4. Deploy the application code that uses the query.
5. Verify the query and monitor errors.

For a query being removed, reverse the relationship carefully: first release code that no longer uses the index, verify old clients and jobs no longer need it, then remove the index in a separate configuration change.

## 9. Exercises with answers

### Exercise 1

Why can a query with a filter and an order need a composite index when a filter-only query works?

**Answer:** The combined filter and ordering pattern may require an index that contains multiple fields in the needed order. The single-field indexes do not necessarily support every compound query.

### Exercise 2

What is the benefit of committing `firestore.indexes.json` to version control?

**Answer:** It makes index configuration reviewable and reproducible across environments, and records which indexes the application expects.

### Exercise 3

The CLI deployment command succeeds, but the query still says the index is building. What should you do?

**Answer:** Wait for the index to finish building, check its status, then retry the query. Deployment initiation and index readiness are different states.

### Exercise 4

Why should a team confirm the active project before running an index deployment?

**Answer:** The command might otherwise change the wrong Firebase project, such as production instead of staging or vice versa.

### Exercise 5

What should you do if a console-created index is missing from the repository file?

**Answer:** Identify the query that uses it, export or reproduce the definition in the checked-in configuration, test the deployment, and keep the file synchronized before future releases.

### Exercise 6

Should an index be deleted immediately because the current main branch has no matching query?

**Answer:** Not necessarily. Older app versions, scheduled jobs, or another service may still use it. Investigate usage and release timing before removal.

## Solved deployment challenge

**Challenge:** A new dashboard query filters tasks by `teamId` and `status`, then sorts by `updatedAt` descending. Describe a safe path to add its composite index and release the feature.

**Solution:** Reproduce the exact query in a development database and confirm the required index definition and collection scope. Add the definition to `firestore.indexes.json`, review the diff, and deploy it to the development project. Wait until the index is ready, then run the query with representative records and test the dashboard. Deploy the same checked-in index configuration to staging, verify it there, and then deploy it to production. Only after production index readiness should the application release enable the query for users. Monitor query errors and latency. This sequence avoids shipping application code that depends on an index which is still building or missing.

## Chapter checklist

- [ ] I understand that indexes support query patterns and have storage/write costs.
- [ ] I can explain why index definitions should be version-controlled.
- [ ] I verify the target Firebase project before deployment.
- [ ] I wait for indexes to become ready before releasing dependent code.
- [ ] I keep console-created configuration synchronized with repository files.
- [ ] I investigate usage before deleting an index.

## References

- [Manage indexes](https://firebase.google.com/docs/firestore/query-data/indexing)
