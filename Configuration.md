# Configuration

Settings come from a JSON file (`-config`, example: `config.example.json`) with environment overrides.

| JSON key | Environment | Default (README) |
|---|---|---|
| `persona` | `CHIMERA_PERSONA` | `vsphere` (`nutanix`, `hyperv`, `aws`, `azure`) |
| `listen` | `CHIMERA_LISTEN` | `0.0.0.0:8989` |
| `public_host` | `CHIMERA_PUBLIC_HOST` | listener address |
| `tls` | `CHIMERA_TLS` | `false` |
| `username` | `CHIMERA_USERNAME` | `administrator@vsphere.local` |
| `password` | `CHIMERA_PASSWORD` | `vmware` |
| `datacenters`, `clusters` | `CHIMERA_DATACENTERS`, `CHIMERA_CLUSTERS` | `1` |
| `hosts_per_dc`, `hosts_per_cluster` | `CHIMERA_HOSTS_PER_DC`, `CHIMERA_HOSTS_PER_CLUSTER` | `0`, `1` |
| `datastores` | `CHIMERA_DATASTORES` | `1` |
| `vms_per_pool` | `CHIMERA_VMS_PER_POOL` | `3` |
| `soap_delay_ms` | `CHIMERA_SOAP_DELAY_MS` | `0` |
| `admin_token` | `CHIMERA_ADMIN_TOKEN` | `chimera-admin` |
| `admin_username` / `admin_password` | `CHIMERA_ADMIN_USERNAME` / `CHIMERA_ADMIN_PASSWORD` | `admin` / `admin` |
| `fixture_vmdk` | `CHIMERA_FIXTURE_VMDK` | generated fixture |
| `fixture_vmdk_dir` | `CHIMERA_FIXTURE_VMDK_DIR` | generated fixture |
| `fixture_vmdk_dirs` | `CHIMERA_FIXTURE_VMDK_DIRS` (comma-separated) | none |
| `fixture_size_mb` | `CHIMERA_FIXTURE_SIZE_MB` | `16` |

`config.example.json` also contains `autostart_vms` and sets `vms_per_pool` to 4 (the source references `CHIMERA_AUTOSTART_VMS`).

## Nutanix-only (environment only)

| Variable | Meaning |
|---|---|
| `CHIMERA_NUTANIX_NFS_ROOT` | Directory where per-VM disk files are materialised in a Nutanix storage-container layout |
| `CHIMERA_NUTANIX_DISK_IMAGE` | A real qcow2/raw/vmdk copied in place of filler bytes |

For the AWS and Azure personas, `CHIMERA_USERNAME`/`CHIMERA_PASSWORD` carry the access key/secret or subscription ID/token.

Other `CHIMERA_*` names appear in scripts (`CHIMERA_PORT`, `CHIMERA_URL`, `CHIMERA_BASE`, `CHIMERA_GIT_VERSION`, `CHIMERA_GIT_COMMIT`); see the scripts for their use. The default admin credentials are reachable on all interfaces: change them before exposing an instance.
