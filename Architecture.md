# Architecture

One engine, several protocol personas, selected by `persona`. Package layout (from the README):

```text
cmd/chimera/          CLI: serve, selftest, print-config
internal/config/      config + environment overrides
internal/lab/         simulator lifecycle, TLS, HTTP persona start
internal/exportshim/  vSphere OVF/ExportVm/NFC compatibility
internal/fixture/     generated/real VMDK fixture registry
internal/gateway/     public proxy, admin APIs, Range, faults, embedded UX
internal/faults/      deterministic scenario state
internal/personas/    nutanix, hyperv, aws, azure + shared store
internal/selftest/    govmomi end-to-end probe
integration/          compatibility tests
```

```mermaid
flowchart LR
  C[Client / migration tool] --> G[Gateway: auth, Range/206, faults, bandwidth]
  G --> V[vSphere persona: govmomi simulator + export shim]
  G --> H[HTTP personas: Nutanix, Hyper-V, AWS, Azure]
  V --> F[(Fixture store)]
  CC[Command Center /__chimera/] --> G
  H --> N[(Nutanix NFS root + disk image)]
```

The vSphere persona embeds govmomi's simulator and adds OVF, `ExportVm`, `HttpNfcLease` and NFC. The Nutanix persona serves Prism v3 and Prism Central v4 (vmm, clustermgmt) and can write disks to an NFS-style tree that Transiva's pickup reads. The provider contract is in `docs/PROVIDER_ARCHITECTURE.md` in the repo.

Limit: the Command Center and fault admin APIs are described for the vSphere persona; the other personas are protocol surfaces only.
