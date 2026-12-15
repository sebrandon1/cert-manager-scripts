# Configuration Reference

All configuration is via environment variables (or a `.env` file loaded by
`load_env`). Every variable below is optional — the default shown is used when
the variable is unset. Defaults are read directly from the scripts, so this page
is the authoritative list.

Copy [`.env.example`](../.env.example) to `.env` to customize the most common
ones.

## Component versions

| Variable | Default | Used by |
|----------|---------|---------|
| `CERT_MANAGER_VERSION` | `v1.21.0` | Operator `startingCSV` (`install-cert-manager-operator.sh`) |
| `CHANNEL` | `stable-vX.Y` derived from `CERT_MANAGER_VERSION` | OLM Subscription channel |
| `PEBBLE_VERSION` | `2.10.3` | Pebble image tag |
| `PEBBLE_CHALLTESTSRV_VERSION` | `v2.10.3` | Pebble challenge test server image tag |
| `ACMEDNS_VERSION` | `v2.0.2` | acme-dns image tag |
| `UBI9_PYTHON_VERSION` | `9.9` | fake DNS API image tag (`ubi9/python-39`) |
| `MINIO_VERSION` | `RELEASE.2025-10-15T17-29-55Z` | MinIO source tag built for IBU tests |
| `MINIO_MC_VERSION` | `RELEASE.2025-08-13T08-35-41Z` | MinIO client source tag |

## Namespaces

| Variable | Default | Used by |
|----------|---------|---------|
| `OPERATOR_NAMESPACE` | `cert-manager-operator` | Operator install |
| `CERT_MANAGER_NAMESPACE` | `cert-manager` | cert-manager workloads, monitoring, root CA |
| `CERT_NAMESPACE` | `default` | Test certificates (API-server certificate scripts use `openshift-config`) |
| `TARGET_NAMESPACE` | `default` | IBU certificate tests |
| `PEBBLE_NAMESPACE` | `pebble` | Pebble deployment |
| `FAKEDNS_NAMESPACE` | `fake-dns` | fake-dns-api deployment |
| `ACMEDNS_NAMESPACE` | `acme-dns` | acme-dns deployment |
| `ROOT_CA_NAMESPACE` | `cert-manager` | Self-signed root CA |
| `MINIO_NAMESPACE` | `minio` | IBU prerequisites |
| `OADP_NAMESPACE` | `openshift-adp` | OADP operator |
| `INGRESS_TEST_NAMESPACE` | `ingress-tls-test` | Ingress TLS test |

## Behavior

| Variable | Default | Effect |
|----------|---------|--------|
| `LOG_LEVEL` | `info` | `quiet`, `error`, `warn`, `info`, `debug` |
| `DRY_RUN` | `false` | Print actions without applying them |
| `SKIP_CONFIRM` | `0` | Set to `1` to skip interactive confirmation (CI) |
| `PEBBLE_ALWAYS_VALID` | `0` | Set to `1` to auto-validate all ACME challenges |
| `DNS_SERVER` | `8.8.8.8:53` | Upstream DNS for Pebble validation; use `fake-dns-api.<ns>.svc.cluster.local:53` for air-gapped DNS-01 |
| `CERT_DURATION` | `6m` | Duration of the short-lived renewal test certificate |
| `CERT_RENEW_BEFORE` | `3m` | Renewal window for the short-lived renewal test certificate |
| `EXPIRY_DAYS` | `30` | Warn window for `make check-expiry` |
| `EXPORT_FORMAT` | `table` | `capture-cert-state.sh` accepts `table`/`json`/`csv`; `check-cluster-network.sh` emits JSON when set to `json` |
| `KUBE_REQUEST_TIMEOUT` | `20s` | `--request-timeout` for cluster calls made via `kube_timed` |

## Issuers and certificates

| Variable | Default | Notes |
|----------|---------|-------|
| `ISSUER_NAME` | depends on command | `pebble-issuer` (HTTP-01), `pebble-dns01-issuer` (DNS-01), `selfsigned-issuer`/`selfsigned-ca-issuer` (self-signed) |
| `ACME_SERVER_URL` | `https://pebble.<PEBBLE_NAMESPACE>.svc.cluster.local:14000/dir` | ACME directory URL |
| `ACME_EMAIL` | `test@example.com` | ACME account email |
| `INGRESS_CLASS` | `openshift-default` on OpenShift, empty on Kind | HTTP-01 solver ingress class |
| `SELFSIGNED_ISSUER_NAME` | `selfsigned-issuer` | Self-signed `ClusterIssuer` |
| `CA_ISSUER_NAME` | `selfsigned-ca-issuer` | `ClusterIssuer` backed by the root CA |
| `ROOT_CA_NAME` | `root-ca` | Root CA `Certificate` |
| `ROOT_CA_SECRET_NAME` | `root-ca-secret` | Root CA TLS secret |
| `ROOT_CA_COMMON_NAME` | `cluster-root-ca` | Root CA subject CN |
| `ROOT_CA_ORG` | `OpenShift` | Root CA subject O |
| `ROOT_CA_DURATION` | `87600h` | Root CA lifetime (10 years) |
| `ROOT_CA_RENEW_BEFORE` | `8760h` | Root CA renewal window (1 year) |

## OLM lookups

| Variable | Default | Used by |
|----------|---------|---------|
| `OPERATOR_PACKAGE` | `openshift-cert-manager-operator` | Bundle checks |
| `PYXIS_API` | `https://catalog.redhat.com/api/containers/v1/operators/bundles` | Bundle availability queries |

## IBU testing

| Variable | Default | Notes |
|----------|---------|-------|
| `MINIO_ACCESS_KEY` | `minio` | Credentials for the local MinIO (test only) |
| `MINIO_SECRET_KEY` | `minio123` | Credentials for the local MinIO (test only) |
| `BACKUP_NAME` | `ibu-preserved-backup`, or a timestamped name in the run scripts | Velero `Backup` for Scenario 2 |
| `RESTORE_NAME` | `$BACKUP_NAME` | Velero `Restore` name |
| `STATE_DIR` | `mktemp -d` | Directory holding before/after certificate state |
| `STATE_LABEL` | `before` | Label used for captured state |

## Cluster detection

`lib/common.sh` sets `CLUSTER_TYPE` (`openshift`, `kubernetes`, or `unknown`)
and `KUBE_CLI` (`oc` or `kubectl`) automatically on source. Override only when
detection cannot reach the cluster and you need to force a path.

`OCP_VERSION` is required only by `scripts/workflows/check-olm-operator-bundle.sh`
and is set by CI per matrix entry.
