# IBU (Image-Based Upgrade) Testing

Resources for testing cert-manager certificate behavior during OpenShift Image-Based Upgrade (IBU) operations. Includes MinIO object storage, OADP operator configuration, and Velero backup/restore manifests.

## Subdirectories

| Directory | Description |
|-----------|-------------|
| `minio/` | MinIO S3-compatible object storage for backup destination |
| `oadp/` | OADP (OpenShift API for Data Protection) operator installation |
| `backup/` | Velero Backup and Restore manifests for IBU simulation |

## Quick Start

```bash
# Install all IBU prerequisites (MinIO + OADP)
make install-ibu-prereqs

# Run the full IBU certificate loss simulation
make test-ibu-certs

# Or run the end-to-end test
make quick-ibu-test

# Clean up
make clean-ibu
```

## Components

### MinIO (`minio/`)
S3-compatible object storage used as the backup destination for Velero. Includes deployment, service, route, PVC, and credentials, plus an ImageStream and BuildConfig: MinIO no longer publishes container images, so `install-minio.sh` builds `minio` and `mc` from pinned upstream source tags in-cluster.

### OADP (`oadp/`)
OpenShift API for Data Protection operator. Configures Velero with the AWS and OpenShift plugins pointing to the MinIO instance (no CSI plugin: the tests back up no volumes, and CRC lacks the CSI snapshot CRDs).

### Backup (`backup/`)
Velero Backup and Restore CRs that simulate IBU behavior:
- `backup.yaml` / `restore.yaml` - Default behavior (certificates regenerated)
- `backup-preserved.yaml` / `restore-preserved.yaml` - LCA label preservation

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MINIO_NAMESPACE` | `minio` | Namespace for MinIO and its BuildConfig/ImageStream |
| `OADP_NAMESPACE` | `openshift-adp` | Namespace for the OADP operator |
| `MINIO_VERSION` | `RELEASE.2025-10-15T17-29-55Z` | MinIO source tag built in-cluster |
| `MINIO_MC_VERSION` | `RELEASE.2025-08-13T08-35-41Z` | MinIO client source tag built in-cluster |
| `MINIO_IMAGE` | `image-registry.openshift-image-registry.svc:5000/<ns>/minio:<tag>` | Built image reference |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | `minio` / `minio123` | Test credentials (not for production) |
| `BACKUP_NAME` | `ibu-preserved-backup`, or a timestamped name in the run scripts | Velero Backup name |
| `RESTORE_NAME` | `$BACKUP_NAME` | Velero Restore name |
| `TARGET_NAMESPACE` | `default` | Namespace holding the certificates under test |

## Test Scenarios

| Scenario | Backup CR | Result |
|----------|-----------|--------|
| **Scenario 1 (Default)** | `backup.yaml` | Certificates regenerated with new keys |
| **Scenario 2 (Preserved)** | `backup-preserved.yaml` | Certificates preserved via LCA labels |

## How It Works

1. **MinIO** provides S3-compatible storage within the cluster
2. **OADP/Velero** handles backup and restore operations
3. **Backup CRs** capture certificate resources (with or without TLS secrets)
4. **Restore CRs** restore resources, triggering cert-manager reconciliation

The key difference between scenarios is whether the `lca.openshift.io/backup` label is applied to TLS secrets, which determines if private key material is preserved.

## Related Documentation

- [IBU Testing](../../docs/ibu-testing.md) - Full IBU testing guide
- [IBU FAQ](../../docs/IBU-FAQ.md) - Frequently asked questions
- [Validation Report](https://gist.github.com/sebrandon1/71f33b35aea2aa4cf9edda855201c8fc)
