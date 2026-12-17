# PostgreSQL backups

Back up both PostgreSQL instances before a change that affects shared data. Record the source, database image version, backup time and verification result for each instance.

## Choose the backup format

| Instance | Manual backup | Restore requirement |
| --- | --- | --- |
| Auth | A compressed logical dump of all databases, roles and ownership with `pg_dumpall` | Restore the SQL into an isolated instance and verify roles, ownership and application access. |
| Operations | A physical `pg_basebackup` archive including DocumentDB state | Restore the complete instance using the same database image and verify both PostgreSQL and DocumentDB data. |

The optional [Base backup Jobs](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/postgres/backup/templates/backup.yaml) use physical backups for **both** instances. Use the physical restore procedure even for Auth when the backup came from a Job.

## Check the selected backup chart

Chart 1 writes plaintext archives. A `.tar.sha256` file does not establish encryption. Before upgrading an enabled installation, account for existing archives and any running Jobs. Chart 2 leaves older files on the retained volume, outside the new `encrypted-v1` download directory. It does not convert them.

For chart 2, configure `postgresBackup.recipientConfigMap` in each selected namespace with the recipient's public `certificate.pem`. Verify the certificate with its owner and keep the private key off the cluster. Confirm the suspended template runs `postgres-backup stage` and `postgres-backup collect`. The [collector](https://github.com/neurwerk/k8s_stack_tooling/blob/main/src/k8s_stack_tooling/postgres/backup.py) encrypts the database stream and manifest before publishing the archive.

Use `stack-backup` from a [Tooling checkout](https://github.com/neurwerk/k8s_stack_tooling/blob/main/docs/operations/README.md) that includes the command. `create` submits and downloads a backup. If only the transfer failed, retry `download` with the completed archive name. `verify` checks the local copy and both checksum layers offline. Confirm that an authorized recipient can decrypt both files before relying on the backup.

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
