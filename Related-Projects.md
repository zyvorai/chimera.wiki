# Related Projects

Chimera is the simulator at the front of the Zyvor migration family. Flow:

```mermaid
flowchart LR
  CH[Chimera simulator] -->|stands in for| SRC[Nutanix / vSphere]
  SRC --> TR[Transiva: exports, dashboard]
  TR --> HK[h2kvm: fix and convert]
  HK --> GK[guestkit: inspection engine]
  HK --> TGT[libvirt / KubeVirt]
```

- [chimera](https://github.com/zyvorai/chimera): this repo. Fakes the Nutanix and vSphere endpoints so the rest of the chain can be tested without real platforms.
- [zyvor-transiva](https://github.com/zyvorai/zyvor-transiva): exports from Nutanix/vSphere and provides the dashboard. Chimera implements the exact boundaries its providers use (govmomi export for vSphere, Prism v4 plus the NFS disk layout for Nutanix).
- [h2kvm](https://github.com/zyvorai/h2kvm): fixes and converts exported disks for KVM.
- [guestkit](https://github.com/zyvorai/guestkit): the inspection engine used in that pipeline.
- libvirt / KubeVirt: the targets the converted VMs run on.
- [zyvor-kryton](https://github.com/zyvorai/zyvor-kryton) and [zyvor-machina](https://github.com/zyvorai/zyvor-machina): the machines and platform side.
- [zyvor-zorvia](https://github.com/zyvorai/zyvor-zorvia) and [zyvor-kairon](https://github.com/zyvorai/zyvor-kairon): the Kubernetes side.

I verified only the Chimera-to-Transiva-to-h2kvm-to-libvirt chain from this repo's README. The roles of the other repos come from the brief, not from reading them.
