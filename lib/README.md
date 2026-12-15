# Library

Shared shell library functions for cert-manager-scripts.

## Files

| File | Description |
|------|-------------|
| `common.sh` | Core library with logging, validation, and utility functions |

## Usage

Source `common.sh` at the top of scripts in `scripts/`:

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/../lib/common.sh"
```

Scripts in `scripts/troubleshooting/` and `scripts/workflows/` use `source "$SCRIPT_DIR/../../lib/common.sh"`. Most `scripts/ibu/` files set `SCRIPT_DIR` to the parent `scripts/` directory and then `source "$SCRIPT_DIR/../lib/common.sh"`.

## Available Functions

### Logging

| Function | Description |
|----------|-------------|
| `log_error "msg"` | Red error message (stderr) |
| `log_warn "msg"` | Yellow warning message |
| `log_info "msg"` | Blue informational message |
| `log_success "msg"` | Green success message |
| `log_debug "msg"` | Bold debug message (when LOG_LEVEL=debug) |
| `log_hint "msg"` | Indented "→" hint line (when LOG_LEVEL>=error) |

### Dependency Checking

| Function | Description |
|----------|-------------|
| `require_cmd oc yq jq` | Verify required commands exist |
| `require_cluster` | Verify OpenShift cluster connectivity |
| `require_cluster_admin` | Verify cluster-admin privileges |
| `require_cert_manager` | Verify cert-manager is installed in `CERT_MANAGER_NAMESPACE` |
| `require_ibu_prereqs` | Verify MinIO and OADP are present |
| `require_healthy_cluster [max_attempts] [interval]` | Wait for dns/network/ingress operators to be Available |
| `require_exported_vars file.yaml` | Fail if the template references unset variables |

### Environment

| Function | Description |
|----------|-------------|
| `load_env [path]` | Load .env file (searches script dir) |
| `detect_cluster_type` | Set `CLUSTER_TYPE` and `KUBE_CLI` from the reachable cluster |
| `kube_timed ...` | Run `$KUBE_CLI` with `KUBE_REQUEST_TIMEOUT` (default 20s) |

### Cleanup

| Function | Description |
|----------|-------------|
| `setup_cleanup` | Set up EXIT trap with timing |
| `register_temp_file /path` | Register file for cleanup on exit |
| `register_rollback fn` / `clear_rollback` | Register or cancel a rollback action on failure |
| `sed_inplace ...` | Portable in-place `sed` (GNU/BSD) |

### Utilities

| Function | Description |
|----------|-------------|
| `retry 3 5 cmd args...` | Retry command with exponential backoff |
| `wait_for_resource type/name ns timeout` | Wait for resource readiness (progress every 15s) |
| `wait_for_condition attempts interval cmd...` | Poll an arbitrary command until it succeeds |
| `wait_for_namespace_termination ns [timeout]` | Wait for a namespace to disappear |
| `wait_for_csv ns pattern attempts` | Wait for an OLM CSV to reach `Succeeded` |
| `wait_for_backup_restore type name ns attempts` | Wait for a Velero Backup/Restore |
| `print_header "Title"` | Section header |
| `print_summary "Key" "Val" ...` | Print formatted summary table |
| `apply_yaml_template file.yaml "Kind"` | envsubst + oc apply |
| `ensure_namespace ns` | Idempotently create a namespace (honors DRY_RUN) |
| `check_deployment_exists deploy ns` | Return 0 if a deployment is healthy |
| `confirm "prompt"` | Interactive yes/no (auto-confirms with SKIP_CONFIRM=1 or no TTY) |
| `check_help "$@"` | Print usage and exit when `-h`/`--help` is passed |

### Certificates & IBU

| Function | Description |
|----------|-------------|
| `operator_channel_for_version vX.Y.Z` | Print the minor OLM channel (`stable-vX.Y`) |
| `build_lca_annotations ns` | Build the `lca.openshift.io/apply-label` annotation value |
| `capture_secret_checksums ns out` | Capture TLS secret checksums and PEM types in one API call |
| `get_key_pem_type base64` | Return `EC PRIVATE KEY`, `RSA PRIVATE KEY`, `PRIVATE KEY`, or `UNKNOWN` |

### Diagnostics

| Function | Description |
|----------|-------------|
| `unhealthy_pods ns` | List non-ready pods in a namespace |
| `node_pressure_conditions` | Report MemoryPressure/DiskPressure/PIDPressure nodes |
| `dump_resource_diagnostics ns` | Print events and resource status for troubleshooting |
| `restore_crc_hosts_entry` | Restore the CRC host entry after a network check |

## Log Levels

Set via `LOG_LEVEL` environment variable:

| Level | Value | Output |
|-------|-------|--------|
| quiet | 0 | Nothing |
| error | 1 | Errors only |
| warn | 2 | Errors + warnings |
| info | 3 | Errors + warnings + info (default) |
| debug | 4 | Everything |

Example:
```bash
LOG_LEVEL=debug ./scripts/install-pebble.sh
```

## Example Script

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/../lib/common.sh"

setup_cleanup
load_env
require_cmd oc envsubst
require_cluster

export CERT_NAMESPACE="${CERT_NAMESPACE:-default}"

log_info "Starting deployment..."
# ... your code ...
log_success "Deployment complete"

print_summary "Namespace" "$CERT_NAMESPACE" "Status" "Ready"
```
