# Usage

## Serve

```bash
./bin/chimera serve -config config.example.json
./bin/chimera serve -listen 0.0.0.0:8990
```

The CLI has `serve`, `selftest` and `print-config` (see `cmd/chimera/`).

## Nutanix persona

```bash
CHIMERA_PERSONA=nutanix CHIMERA_USERNAME=admin CHIMERA_PASSWORD=secret \
  ./bin/chimera serve -listen 0.0.0.0:8990
```

Endpoints seen in the source (`internal/personas/nutanix/`):

- Prism v3: `GET /api/nutanix/v3/cluster`, `POST /api/nutanix/v3/vms/list`, `/api/nutanix/v3/vms/{id}`, `/api/nutanix/v3/tasks/{id}`, and a deterministic disk export per the test matrix (`.../vms/{id}/disks/{disk}/data`). Basic auth.
- Prism Central v4 (any minor version is accepted): `GET /api/vmm/v4.N/ahv/config/vms[/{id}]`, `GET /api/clustermgmt/v4.N/config/storage-containers`, and the version probe `/api/{vmm|clustermgmt}/unversioned/info`. A missing VM returns a vmm v4 `ErrorResponse` JSON 404 so the official SDK can decode it.

### NFS disk fixture and real disk image

Set `CHIMERA_NUTANIX_NFS_ROOT` (for example `/srv/chimera-nfs`) and each VM disk is written under
`<root>/default-container/.acropolis/vmdisk/<diskExtId>/`, mimicking a Nutanix storage container mounted over NFS. By default the file is filler bytes (`disk.raw`). If `CHIMERA_NUTANIX_DISK_IMAGE` names a qcow2/raw/vmdk file, that image is copied instead (`disk.img`) so it can be converted and booted downstream.

```bash
CHIMERA_PERSONA=nutanix CHIMERA_NUTANIX_NFS_ROOT=/srv/chimera-nfs \
CHIMERA_NUTANIX_DISK_IMAGE=/path/to/image.qcow2 ./bin/chimera serve -listen 0.0.0.0:8990
```

The task brief mentions running with TLS on port 8990; `CHIMERA_TLS=true` switches the listener to self-signed HTTPS (no plain-HTTP fallback on that port). I did not verify that exact combination end to end.

## vSphere persona and self-test

```bash
./bin/chimera selftest -url http://localhost:8989/sdk -user administrator@vsphere.local -pass vmware
```

Flags `-vm <name>` and `-save <path>` download a full disk. Dashboard: `http://localhost:8989/__chimera/` (default login `admin`/`admin`).

## Fault scenarios

```bash
./scripts/scenario.sh clean|slow|flaky|resume
```

Admin APIs under `/__chimera/` (`POST /__chimera/faults`, `/reset`, `/scenario/*`) need `Authorization: Bearer chimera-admin`. The README documents these for the vSphere persona.

## Other helpers

`make fixtures` (sample Alpine VMDK), `scripts/make-transiva-config.sh`, `scripts/verify-real-fixture.sh`.
