# Chapter 059: Backups and Point-in-Time Recovery

## Learning goal

Backups and point-in-time recovery (PITR) help recover from accidental deletion, bad migrations, and application bugs. This chapter explains scheduled backups, PITR, restore planning, and why recovery must be tested.

## Backups protect against more than infrastructure failure

Highly available service does not protect you from your own valid but incorrect write. A buggy deployment can overwrite good data, and an authorized user can delete the wrong records. A recovery plan should address:

- accidental delete or update
- faulty migration or bulk import
- compromised application credentials
- application logic that writes incorrect values
- regional or project-level operational incidents

## Scheduled backups

Firestore supports scheduled database backups for supported editions. A backup is a consistent copy of database data at a point in time and can include index configuration, but it does not include every database setting (for example, TTL policies are managed separately). Backup schedules have configurable retention and storage/restore costs. Current plan requirements, retention limits, and availability can change; verify them for your project.

Backups are stored in the same location as the source database. Consider the failure scenario you are planning for and whether you need an additional export or copy in a separate project/location under a documented policy.

## Point-in-time recovery

PITR retains multiple versions of data within a recovery window, allowing recovery to a selected point in time. It can help restore a document or database state after an accidental change. PITR has configuration, retention, and billing implications. Confirm current enablement requirements and supported recovery commands before relying on it.

Scheduled backups and PITR solve related but different needs: backups provide retained consistent restore points; PITR provides finer-grained recovery within its configured window.

## Restore strategy

Where supported, restoring a backup to a new database/project first can let the team inspect and validate recovered data before replacing production behavior. An in-place restore may be available for certain scenarios but can overwrite current data and requires strict operational controls.

Plan these steps before an incident:

    1. Identify the incident time and affected paths.
    2. Select a backup or PITR target time before corruption.
    3. Restore to an isolated database when possible.
    4. Verify counts, important records, indexes, and application access.
    5. Decide whether to replace all data or copy selected documents back.
    6. Communicate downtime and recovery point to stakeholders.
    7. Re-enable writes and monitor.

## Recovery objectives

Define two business targets:

- **RPO (recovery point objective):** how much recent data loss is acceptable.
- **RTO (recovery time objective):** how long service can be unavailable during recovery.

Daily backups may not satisfy a very small RPO. PITR, frequent exports, or application-level event logs may be needed depending on the target. The chosen plan must be tested against actual recovery duration.

## A backup is not proven until restore is tested

Schedule a restore drill. Verify the restore process, permissions, destination capacity, index behavior, TTL policies, security rules, function triggers, and cutover. A backup that nobody can locate or restore is not an effective recovery plan.

Keep a recovery runbook with database IDs, project IDs, role requirements, exact restore commands/UI steps, validation queries, communications, and rollback decisions. Protect the runbook and backup access with least privilege.

## Backups and privacy/retention

Backups can retain deleted personal data until the backup expires. Make backup retention consistent with privacy, legal, and product requirements. Restrict backup viewer/restore permissions and audit access. Deleting a source database does not necessarily delete backups associated with it; manage backup lifecycle explicitly.

## Exercises with answers

### Exercise 1

Why are backups useful even if the database is highly available?

**Answer:** High availability does not protect against valid but harmful application writes, accidental deletion, or faulty migrations.

### Exercise 2

What does PITR add compared with periodic backup points?

**Answer:** It allows recovery to a more precise point within a configured retention window.

### Exercise 3

What do RPO and RTO describe?

**Answer:** RPO is the acceptable amount of data loss; RTO is the acceptable time to restore service.

### Exercise 4

Why restore to an isolated database first when practical?

**Answer:** It allows inspection and validation before risking production data or replacing live state.

### Exercise 5

Does a backup necessarily contain every database policy/configuration such as TTL?

**Answer:** No. Some settings are managed separately; verify exactly what is included and recreate required policies after restore.

### Exercise 6

What is a restore drill?

**Answer:** A planned test of the actual backup/PITR restore and validation process, so recovery readiness is known before an incident.

## Solved challenge: recover from a bad migration

**Challenge:** A migration overwrote task titles incorrectly two hours ago. You need to restore affected task data without losing tasks created after the migration.

**Solution:** Stop or pause the faulty writer and preserve logs/checkpoints. Determine the affected document paths and the migration time. Restore an appropriate backup/PITR point into an isolated database. Compare affected tasks with production and identify valid post-migration creations/changes. Copy back only the fields/documents that need recovery, preserving records created after the recovery point. Validate sample titles and counts, deploy a fixed migration, resume writes, and monitor. If the database cannot support selective recovery from a restore, use a tested export/PITR workflow or application audit trail. Do not blindly replace all production data without assessing post-backup changes.

## Chapter checklist

- [ ] I have defined RPO and RTO for the application.
- [ ] I understand the different roles of scheduled backups and PITR.
- [ ] I know which settings must be restored separately.
- [ ] I have a runbook, least-privilege access, and tested restore process.
- [ ] I account for retention of deleted data in backups.

## References

- [Firestore backups](https://firebase.google.com/docs/firestore/backups)
