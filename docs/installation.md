# Installation Guide

Detailed installation instructions for cert-manager-scripts components.

## Prerequisites

Before running any scripts, ensure you have:

- **OpenShift cluster** (4.20+)
- **`oc` CLI** installed and configured with cluster-admin privileges
- **`openssl`** for certificate inspection
- **`jq`** (`brew install jq` or `dnf install jq`)
- **`envsubst`** (gettext package)
  - macOS: `brew install gettext`
  - RHEL/Fedora: `dnf install gettext`
- **Bash**

## Quick Installation

### Option 1: Complete Setup (One Command)

Install everything with a single command:

```bash
make test-all
```

This will:
- Install cert-manager-operator
- Install Pebble (default: real challenge validation, `PEBBLE_ALWAYS_VALID=0`)
- Create an HTTP-01 ClusterIssuer pointing to Pebble
- Create test certificates (`test-cert-simple`, `test-cert-app`, `test-cert-api`)

For a smoke test that skips real ACME validation, use `make quick-http-test` instead (`PEBBLE_ALWAYS_VALID=1`).

On vanilla Kubernetes (no OLM), install cert-manager with `make install-cert-manager-helm` instead of the operator target.

### Option 2: Step-by-Step Installation

Install components individually:

```bash
# Step 1: Install cert-manager-operator
make install-cert-manager-operator

# Step 2: Install Pebble ACME server
make install-pebble

# Step 3: Create ClusterIssuer
make create-issuer

# Step 4: Create test certificates
make create-certs
```

## Installation Scripts

### cert-manager-operator

#### Script: `scripts/install-cert-manager-operator.sh`

Installs the cert-manager Operator for Red Hat OpenShift following the official documentation.

**Usage:**
```bash
# Using the script directly
./scripts/install-cert-manager-operator.sh

# Or using Make (recommended)
make install-cert-manager-operator

# Override OLM subscription channel (default: minor channel of CERT_MANAGER_VERSION, e.g. stable-v1.21)
CHANNEL=stable-v1.21 CERT_MANAGER_VERSION=v1.21.0 make install-cert-manager-operator
```

**Environment variables:**
- `CERT_MANAGER_VERSION` — requested startingCSV version (default: `v1.21.1`)
- `CHANNEL` — OLM Subscription channel (default: `stable-vX.Y` derived from `CERT_MANAGER_VERSION`; the floating `stable-v1` channel skips z-stream releases such as v1.19.2)

See the [Configuration Reference](configuration.md) for every variable, including component versions and namespace overrides.

**What it does:**
- Checks prerequisites (oc CLI, envsubst, cluster login, admin privileges)
- Creates the `cert-manager-operator` namespace
- Applies OperatorGroup and Subscription resources from YAML templates
- Uses `envsubst` for variable substitution in YAML files
- Uses manual OLM approval and approves only the InstallPlan for the requested startingCSV, preventing an automatic upgrade to a newer channel version
- Waits up to five minutes for the selected CSV to reach `Succeeded`, and retries once only if OLM has no terminal failure
- Requires the operator controller deployment to become available before reporting success
- Prints Subscription, InstallPlan, CSV, CatalogSource, and namespace event diagnostics when OLM fails or times out
- Verifies the installation
- Displays next steps
- **Idempotent**: Safe to run multiple times

**Reference:** [Red Hat OpenShift cert-manager Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/security_and_compliance/cert-manager-operator-for-red-hat-openshift)

---

### Pebble ACME Server

#### Script: `scripts/install-pebble.sh`

Installs Pebble, a local ACME test server, for testing cert-manager without hitting real Let's Encrypt servers.

**Usage:**
```bash
# Using the script directly
./scripts/install-pebble.sh

# Or using Make (recommended)
make install-pebble

# With custom configuration
PEBBLE_NAMESPACE=acme-test PEBBLE_ALWAYS_VALID=1 ./scripts/install-pebble.sh
```

**Configuration Options:**
| Variable | Default | Description |
|----------|---------|-------------|
| `PEBBLE_NAMESPACE` | `pebble` | Namespace for Pebble deployment |
| `DNS_SERVER` | `8.8.8.8:53` | DNS server Pebble uses for validation |
| `PEBBLE_ALWAYS_VALID` | `0` | Set to `1` to auto-validate all challenges |

**What it does:**
- Checks prerequisites
- Creates the Pebble namespace
- Deploys Pebble ACME server
- Creates a service for cluster-internal access
- Creates a route for external access (if needed)
- Waits for Pebble to be ready
- Displays ACME directory URL and next steps
- **Idempotent**: Safe to run multiple times

**When to use `PEBBLE_ALWAYS_VALID=1`:**
- Initial testing of cert-manager installation
- Testing certificate workflows without DNS/HTTP setup
- Quick validation of cert-manager configuration

**When to use `PEBBLE_ALWAYS_VALID=0`:**
- Testing real DNS-01 challenges
- Testing HTTP-01 challenges
- Validating your complete ACME setup

**Reference:** [Pebble GitHub Repository](https://github.com/letsencrypt/pebble)

**See also:** [Pebble Usage](./pebble-usage.md) for detailed usage guide, troubleshooting, and examples

---

### ClusterIssuer

#### Script: `scripts/create-issuer.sh`

Creates a cert-manager ClusterIssuer configured to use Pebble as the ACME server.

**Usage:**
```bash
# Using the script directly
./scripts/create-issuer.sh

# Or using Make (recommended)
make create-issuer

# With custom configuration
ISSUER_NAME=my-issuer ACME_EMAIL=admin@example.com ./scripts/create-issuer.sh
```

**Configuration Options:**
| Variable | Default | Description |
|----------|---------|-------------|
| `ISSUER_NAME` | `pebble-issuer` | Name for the ClusterIssuer |
| `ACME_SERVER_URL` | `https://pebble.pebble.svc.cluster.local:14000/dir` | ACME server URL |
| `ACME_EMAIL` | `test@example.com` | Email for ACME account registration |
| `INGRESS_CLASS` | `openshift-default` | Ingress class for HTTP-01 challenges |

**What it does:**
- Checks that cert-manager and Pebble are installed
- Creates a ClusterIssuer resource pointing to Pebble
- Configures HTTP-01 challenge solver
- Waits for issuer to be ready
- **Idempotent**: Safe to run multiple times

**Prerequisites:**
- cert-manager-operator must be installed
- Pebble should be installed (optional but recommended)

---

### Test Certificates

#### Script: `scripts/create-test-certificates.sh`

Creates multiple test certificates to verify cert-manager functionality.

**Usage:**
```bash
# Using the script directly
./scripts/create-test-certificates.sh

# Or using Make (recommended)
make create-certs

# With custom configuration
ISSUER_NAME=my-issuer CERT_NAMESPACE=test ./scripts/create-test-certificates.sh
```

**Configuration Options:**
| Variable | Default | Description |
|----------|---------|-------------|
| `ISSUER_NAME` | `pebble-issuer` | ClusterIssuer to use |
| `CERT_NAMESPACE` | `default` | Namespace for certificates |

**What it does:**
- Checks that cert-manager and ClusterIssuer exist
- Creates three test certificates:
  - `test-cert-simple` - Basic test certificate
  - `test-cert-app` - Application certificate
  - `test-cert-api` - API certificate
- Waits for certificates to be issued
- Displays status of all cert-manager resources
- **Idempotent**: Safe to run multiple times

**Note**: Certificates will only be issued if challenges can be validated. For quick testing, use `PEBBLE_ALWAYS_VALID=1` when installing Pebble.

---

### DNS-01 Challenges

For DNS-01 challenge testing with wildcard certificates, see [DNS-01 Setup](./dns01-setup.md) for detailed instructions on:
- Installing fake DNS API for air-gapped testing
- Configuring DNS forwarding
- Creating DNS-01 ClusterIssuers
- Testing wildcard certificates

---

### API Server Certificates

Replace the OpenShift API server's serving certificate with a certificate issued by cert-manager. The workflow has three steps:

```bash
# 1. Create the Certificate CR (name: apiserver-cert, namespace: openshift-config,
#    issuing into secret apiserver-cert-tls)
make create-apiserver-cert

# 2. Verify the certificate is Ready and the secret is populated
make verify-apiserver-cert

# 3. Patch APIServer/cluster to serve the certificate
make apply-apiserver-cert
```

> ⚠️ **Warning:** Applying the certificate patches `APIServer/cluster` and rolls the
> kube-apiserver pods. API connectivity may be briefly disrupted until the rollout
> completes, and this step is OpenShift-only. Use with caution on production clusters.
> If the certificate's CA differs from the cluster's built-in CA (for example, a
> Pebble-issued certificate), clients must trust the new CA or `oc`/`kubectl` calls
> fail with `x509: certificate signed by unknown authority` errors.

The apply script (`scripts/apply-apiserver-certificate.sh`):

- Requires the certificate to be `Ready` before patching — run `make create-apiserver-cert` first
- Backs up `APIServer/cluster` to `/tmp/apiserver-cluster-backup-<timestamp>.yaml` before patching
- Asks for confirmation before patching (set `SKIP_CONFIRM=1` for CI/automation; auto-confirms when not attached to a TTY)
- Is idempotent — if `APIServer/cluster` already references `apiserver-cert-tls`, it runs verification and exits without changes
- Waits for the `kube-apiserver` clusteroperator to become stable after patching
- Runs the verification script automatically after a successful apply (the same script as `make verify-apiserver-cert`)

**Rollback:** restore the previous API server certificate configuration with:

```bash
oc apply -f /tmp/apiserver-cluster-backup-<timestamp>.yaml
```

## Verification

After installation, verify everything is working:

```bash
# Check installations
oc get pods -n cert-manager-operator
oc get pods -n cert-manager
oc get pods -n pebble

# Check cert-manager resources
oc get clusterissuer
oc get certificate -A
oc get certificaterequest,order,challenge -A
```

## Uninstalling

To remove components:

```bash
# Clean up toolkit-owned certificates, issuers, monitoring, and test servers
make clean

# Uninstall cert-manager-operator (WARNING: use with caution)
make uninstall-cert-manager-operator
```

## Next Steps

After installing cert-manager-operator and Pebble, you can:

1. **Test certificate issuance:**
   - Create test certificates for applications
   - Test wildcard certificates with DNS-01 challenges
   - Verify HTTP-01 challenge handling

2. **Test production-like scenarios:**
   - Test API server certificate replacement (see [API Server Certificates](#api-server-certificates))
   - Test ingress certificate management
   - Test certificate renewal workflows

3. **Advanced testing:**
   - Configure DNS-01 challenges with custom DNS servers
   - Test IPv4, IPv6, and dual-stack configurations (see [Network Support](./network-support.md))
   - Set up monitoring and alerting for certificate expiry
