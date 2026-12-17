# PostgreSQL backups

Back up both PostgreSQL instances before a change that affects shared data. Record the source, database image version, backup time and verification result for each instance.

## Choose the backup format

| Instance | Manual backup | Restore requirement |
| --- | --- | --- |
| Auth | A compressed logical dump of all databases, roles and ownership with `pg_dumpall` | Restore the SQL into an isolated instance and verify roles, ownership and application access. |
| Operations | A physical `pg_basebackup` archive including DocumentDB state | Restore the complete instance using the same database image and verify both PostgreSQL and DocumentDB data. |

The optional [Base backup jobs](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/postgres/backup/templates/backup.yaml) use physical backups for **both** instances. The [collector](https://github.com/neurwerk/k8s_stack_tooling/blob/main/src/k8s_stack_tooling/postgres/backup.py) packages the encrypted backup and encrypted manifest in a tar archive and publishes a separate checksum. Verify the archive and confirm an authorized recipient can decrypt both files. Use the physical restore procedure even for Auth when the backup came from a Job.

## Before copying data

- Confirm the target instance, primary role, available space and protected destination. Keep an independent copy outside the source storage.
- For a physical backup, verify replication access to the primary. Base defaults `postgresBackup.enabled` to `false`. The [Auth chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/postgres/auth/templates/config-map.yaml) and [Operations chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/postgres/operations/templates/config-map.yaml) add the managed replication rules only when enabled. Check the effective configuration before starting a manual backup.
- Use a fresh, restricted directory. Write incomplete copies under temporary names. Arrange cleanup for both success and interruption, including any temporary archive in the source pod.

## Verify the copy

Check the backup command's exit status, including all stages of any compression pipeline. Compare the transferred archive's checksum with the source checksum. For the manual formats above, set `AUTH_DUMP` to the local gzip-compressed SQL dump and `OPERATIONS_ARCHIVE` to the gzip-compressed physical tar archive.

```sh
gzip -t "$AUTH_DUMP"
tar -tzf "$OPERATIONS_ARCHIVE" >/dev/null
```

These checks detect unreadable copies. They cannot establish that a dump is complete or restorable. Confirm the physical backup contains its backup manifest. Only mark a copy complete after verification.

On failure, keep the last verified backup, exclude partial files from the backup inventory and account for temporary copies on both ends. Remove temporary files once they are no longer needed. Validate an isolated restore before relying on the backup.
