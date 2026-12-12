# Chapter 057: Bulk Writes, Imports, and Data Migration

## Learning goal

Bulk data work differs from a few related writes in an application. This chapter covers choosing a bulk-writing approach, chunking work, building repeatable migrations, and verifying results before cutover.

## Batch writes versus bulk writes

A client write batch is atomic for a bounded set of known writes. It is useful when those writes must commit together, but it is not an unlimited bulk-import mechanism. Large batches may exceed request, operation, or index-work limits.

For large imports, use trusted server-side tooling and a server client library with controlled parallel writes or a supported bulk writer. Manage concurrency, retries, rate, and errors explicitly. Confirm current API recommendations and limits for your SDK/database mode.

## Plan before running a migration

Write a migration plan that answers:

    Source of truth and destination
    Expected document count and size
    Field transformations and type conversions
    Document IDs and collision policy
    Security rules and server IAM access
    Retry/idempotency strategy
    Checkpoint/progress format
    Validation and rollback approach

Test on a copy or staging project with representative data before production.

## Make migration steps idempotent

Use stable document IDs and deterministic transformations. A migration that reruns should not create duplicate documents or corrupt values. Record a migration version or marker and make each unit of work safe to repeat.

Example: converting old task field `completed` to `done`:

    if document has no schemaVersion or version < 2:
      write done = Boolean(completed)
      write schemaVersion = 2

Use a partial update/merge carefully so fields not involved in the migration remain intact. If the source is malformed, log it for review rather than silently creating invalid values.

## Process in bounded chunks

Do not load an entire large collection into memory. Page through source documents, transform a chunk, write with bounded concurrency, and save a checkpoint after the chunk succeeds. Track successes and failures by document ID. Avoid a single oversized batch and avoid unlimited parallel writes that overwhelm the service or your runtime.

Parallel writes are not globally atomic. If the process stops after half the chunks, resume from the checkpoint and safely rerun completed work.

## Live traffic during migration

If the application continues to write during migration, source and destination may diverge. Options include:

- a maintenance window that pauses writes
- dual writes with carefully tested reconciliation
- backfill followed by change capture and cutover
- a versioned read path that supports both schemas temporarily

Choose a strategy based on consistency requirements. Do not switch reads until the destination is verified and the application can handle mixed-version data during transition.

## Validate after each stage

Compare expected and actual document counts, required fields, type distributions, aggregate totals, and sampled records. Check indexes, security rules, triggers, and exports. A migration may successfully write all documents yet still introduce semantically wrong values.

If the migration uses Admin SDK, it bypasses client rules. Use a dedicated least-privilege identity, log progress without exposing personal data, and restrict who can start the job.

## Managed import/export

Managed import/export can move database data through Cloud Storage for supported workflows, but it has specific prerequisites, billing implications, and overwrite behavior. It does not replace application-specific schema transformation or index deployment. Verify how collection groups and subcollections are selected, and test restore/overwrite behavior before production.

## Example migration manifest

    migration: task-schema-v2
    startedAt: timestamp
    lastProcessedPath: tasks/task-500
    scanned: 500
    updated: 492
    skipped: 5
    failed: 3
    status: running

Store enough information to resume and investigate without placing secrets or unnecessary user content in logs.

## Exercises with answers

### Exercise 1

Is a client write batch an unlimited bulk-import tool?

**Answer:** No. Batches have limits and are suited for bounded atomic groups; large imports need server-side bulk-writing strategies.

### Exercise 2

Why should migration document IDs be stable?

**Answer:** Stable IDs help retries update the same records instead of creating duplicates.

### Exercise 3

Are multiple bulk chunks one globally atomic operation?

**Answer:** No. Each write/chunk can succeed independently, so the job needs checkpoints, retries, and validation.

### Exercise 4

What risk exists if users continue writing to source data during migration?

**Answer:** The source and destination may diverge. Use a pause, dual-write/reconciliation, or change-capture/cutover strategy.

### Exercise 5

Name two useful post-migration validation checks.

**Answer:** Compare document counts and verify field types/aggregate totals/sampled transformed records; any two valid checks are acceptable.

### Exercise 6

Do managed exports include index definitions?

**Answer:** No. Index definitions are managed separately and should be deployed from configuration.

## Solved challenge: add a normalized email field

**Challenge:** Existing user documents store `email`; the app needs a normalized lowercase `emailLower` field for lookup. Design a safe migration.

**Solution:** Create a staging copy and test the transformation. Iterate users in bounded pages, compute a trimmed/lowercase value using a defined normalization rule, and write `emailLower` plus a `schemaVersion` with stable document paths. Make the update repeatable and checkpoint the last processed path. Log invalid/missing email records for review without logging full addresses unnecessarily. During live traffic, dual-write the normalized field in new clients/backend or pause writes, then backfill. Validate counts, uniqueness collisions, sample values, and indexes. Deploy the query index before switching reads. Keep a rollback plan that can restore the prior read path if validation fails.

## Chapter checklist

- [ ] I choose batches only for bounded atomic writes and use server bulk tooling for imports.
- [ ] I plan stable IDs, idempotency, checkpoints, and limited concurrency.
- [ ] I handle live writes during backfill and cutover.
- [ ] I validate counts, types, indexes, and application behavior after migration.
- [ ] I use least-privilege server credentials and protect migration logs.

## References

- [Bulk data loading](https://firebase.google.com/docs/firestore/manage-data/bulk-data-loading)
