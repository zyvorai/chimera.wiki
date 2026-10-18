# Chimera

Chimera is a programmable infrastructure simulator (Go, single binary, Apache-2.0). It lets migration, discovery, export and automation software be integration-tested without the real platform. It is a test double, not VMware, Nutanix, Microsoft or AWS software, and not for production workloads.

It works in provider "personas": vSphere (the deepest, with a Command Center dashboard), and protocol-only Nutanix Prism, Hyper-V WS-Man, AWS EC2/EBS and Azure ARM. Proxmox VE and OpenStack are listed as planned, not started.

**Who it is for:** teams testing migration tooling such as Transiva, plus anyone who needs a repeatable fake endpoint with fault injection.

**In the Transiva family:** the Nutanix persona is used to test the Transiva Nutanix exit end to end (Prism v4 API, NFS disk layout). See [[Related Projects]].

## Quickstart

```bash
git clone https://github.com/zyvorai/chimera && cd chimera
go build -o bin/chimera ./cmd/chimera
CHIMERA_PERSONA=nutanix CHIMERA_USERNAME=admin CHIMERA_PASSWORD=secret ./bin/chimera serve -listen 0.0.0.0:8990
# Prism v3 at http://<host>:8990/api/nutanix/v3 ; v4 under /api/vmm/v4.x and /api/clustermgmt/v4.x
```

Requires Go 1.25+ (see `go.mod`).

## Pages

- [[Install]]
- [[Usage]]
- [[Configuration]]
- [[Architecture]]
- [[Releases]]
- [[Troubleshooting]]
- [[Contributing]]
- [[Related Projects]]

Source: https://github.com/zyvorai/chimera
