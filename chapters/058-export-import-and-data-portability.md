# Chapter 058: Export, Import, and Data Portability

## Learning goal

You will distinguish managed Firestore export/import from a custom application export, understand overwrite behavior, and plan portable data formats for migration or analytics.

## Managed export and import

Firestore provides managed export/import operations that copy database documents to and from Cloud Storage for supported workflows. They are useful for moving data, creating export artifacts, and some recovery scenarios. They require correct project permissions and billing configuration; verify current prerequisites and costs before starting an operation.

An export is not necessarily an exact point-in-time snapshot if writes continue while it runs. For a consistent migration, plan a write pause or a reconciliation/change-capture step.

## Import behavior matters

An import uses the document IDs from the export. If a document with the same ID already exists, the import can overwrite it. Documents not affected by the import remain. Import operations do not necessarily trigger Cloud Functions in the same way as ordinary client writes. Test behavior in a non-production project before relying on triggers or overwriting data.

Managed exports do not include index definitions; deploy indexes separately. For selected collection-group exports, explicitly list the collection IDs needed, including relevant subcollection groups. Exporting one parent collection does not automatically mean every nested child collection is included as intended.

## Custom JSON/CSV exports

An application-specific export may transform records into JSON, CSV, or another portable format. This can be useful for reporting, but a naive export can lose Firestore types such as timestamps, references, geopoints, bytes, or nested structure. Define a schema and type encoding so the data can be re-imported accurately.

Example JSON representation:

    {
      "id": "task-1",
      "ownerId": "user-7",
      "createdAt": { "seconds": 1730000000, "nanoseconds": 0 },
      "done": false
    }

This is only an example encoding. Document the actual export format and version it.

## Export privacy and permissions

Exports can contain every field in the selected documents, including sensitive data. Restrict who can start exports and read the destination bucket. Use encryption and retention controls appropriate to the data. Do not make export buckets public. Minimize data before sending it to analytics or another system.

## Portability checklist

Before an export/import or migration:

1. Decide whether you need a full database, selected collection groups, or a transformed subset.
2. Identify nested subcollections explicitly.
3. Check required billing, IAM, and storage permissions.
4. Determine whether writes can continue during export.
5. Test overwrite behavior using a destination with existing IDs.
6. Export index and security configuration separately.
7. Validate document counts, types, and relationships after import.
8. Secure the files and delete temporary copies according to retention policy.

## Analytics is not automatically a backup

Loading data into analytics can support reporting but may transform, omit, or lag source data. It does not automatically provide a restore-ready Firestore backup. Keep a separate recovery plan and test restores.

## Example: move development data to staging

Use a controlled export into a restricted Cloud Storage location, grant the staging project/import identity only required access, import into the correct staging database, then validate key records and indexes. Avoid importing production personal data into staging unless it is approved and appropriately sanitized. Do not assume the import will fire every function used to maintain derived records; reconcile summaries and derived data deliberately.

## Exercises with answers

### Exercise 1

Where does a managed Firestore export commonly write its files?

**Answer:** To a Cloud Storage bucket selected for the export operation.

### Exercise 2

What can happen when an imported document ID already exists in the destination?

**Answer:** The import can overwrite the existing document at that ID.

### Exercise 3

Does an export necessarily represent an exact point-in-time snapshot while writes continue?

**Answer:** Not necessarily. Plan a write pause or reconciliation if you need a consistent migration boundary.

### Exercise 4

Does the export include composite index definitions?

**Answer:** No. Deploy index configuration separately.

### Exercise 5

Why might a CSV export lose information compared with Firestore documents?

**Answer:** CSV does not naturally preserve Firestore-specific types and nested structure unless the export schema encodes them explicitly.

### Exercise 6

Is an analytics dataset automatically a tested Firestore restore backup?

**Answer:** No. Analytics may be transformed or delayed and is not necessarily a restore-ready database export.

## Solved challenge: portable task export

**Challenge:** Export tasks for a compliance review while preserving IDs, timestamps, ownership, and nested labels; protect the resulting files.

**Solution:** Define a versioned JSON schema that includes the full document path or collection plus ID, typed timestamp encoding, owner ID, nested labels, and export time. Use a trusted, audited export job scoped to the required users and fields. Write files to a private, encrypted Cloud Storage bucket with least-privilege access and retention expiry. Validate record counts and a sample of timestamps/maps, record the schema version and job status, and remove temporary local copies when the review is complete. If re-importing is required, test type reconstruction and ID collision/overwrite behavior in a separate project first.

## Chapter checklist

- [ ] I understand managed exports use Cloud Storage and have prerequisites/costs.
- [ ] I account for overwrite behavior and non-snapshot exports.
- [ ] I explicitly include needed collection groups and subcollections.
- [ ] I deploy indexes/configuration separately from document exports.
- [ ] I protect export files and verify portability/type handling.

## References

- [Import and export data](https://firebase.google.com/docs/firestore/manage-data/export-import)
