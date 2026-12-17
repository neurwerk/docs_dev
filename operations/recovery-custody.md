# Recovery custody

Recovery custody defines who can authorize recovery, who controls access and how operators verify readiness. Agree on these responsibilities before [OpenBao bootstrap](openbao.md#bootstrap-and-resume).

## Storage

Keep recovery information encrypted, access-controlled and independent of the installation it protects. A failure of the cluster or loss of one workstation must not make recovery impossible. Keep custody records separate from application backups, source control, build artifacts and support tickets.

Assign responsibility for secure storage, access review and replacement. Record the responsible roles, last verification date and outcome without recording protected contents.

## Verification

Distinguish three checks:

- **Setup status** reports the installation's recorded state. It cannot establish that recovery will work.
- **Recovery verification** is an authorized live operation. Confirm that temporary access has ended before recording success.
- **Restore validation** checks that the application and its data can be recovered. It requires a separate restore test.

Before [reconciliation](openbao.md#reconcile-an-existing-installation), confirm that the custody record matches the intended installation. If records disagree, access is lost or verification fails, pause changes and notify the responsible operator. Resume only after the discrepancy is resolved and verification is recorded.
