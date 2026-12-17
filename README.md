# Reverse Engineering Lab

**The first question was where the analysis guest could send traffic.** I separated the research environment from my Windows domain lab and documented the paths that still needed checking before using it for analysis.

This case study covers the lab environment. It makes no claim of completed binary analysis, malware detonation or verified containment.

[Review the isolation checklist](docs/isolation-review.md)

## Historical architecture

```mermaid
flowchart LR
    G["Ubuntu analysis VM"] --- P["Private Hyper-V switch"]
    P --- R["Dedicated OpenWrt gateway"]
    R --- U["Hyper-V upstream NAT"]
```

Lines show documented attachments. The upstream connection means the design was not air-gapped. The intended guest path passed through a dedicated router, separate from the domain lab's firewall. Current adapter and routing state require a fresh check.

## Build record

| Component | What the history supports | What remains open |
| --- | --- | --- |
| Hyper-V | The Ubuntu guest and dedicated router appear in the VM inventory. The design records a private switch. | Confirm the switch type and exclude extra adapters or host sharing. |
| OpenWrt | Historical firewall notes show IPv4 forwarding rejects for private, link-local and shared address ranges. They also record disabling the router's web and SSH services. | Confirm current interface bindings, IPv6 policy and effective guest restrictions. |
| Ubuntu | The build notes describe guest routing and network configuration checks. | Repeat the checks against a controlled set of lab destinations. |
| Analysis tools | Later notes report Ghidra and Java installed, superseding the original tool plan. | Verify startup with a self-authored benign file. No integration or analysis result is established. |

## Engineering challenges

**A switch and a gateway solve different problems.** A private switch describes which interfaces can attach. An attached router introduces a forwarding path. A list of IPv4 reject rules leaves questions about other protocols, traffic addressed to the router itself and host integration features.

**An address plan can drift across projects.** A later management network proposal reused a range already assigned in the lab notes. I flagged the overlap in the design review. Any future management segment needs a distinct allocation checked against local and remote routes.

## Lessons and next steps

I use three separate questions when reviewing this environment. Does the guest exist? What is it connected to? Which boundaries have actually been tested? Only the first has direct inventory evidence, and the historical configuration helps answer the second.

Next, I would inventory the guest and gateway, validate the permitted and denied paths for both address families, and rehearse a clean reset. A small program I own would provide a reproducible first analysis exercise. That work remains planned.

No binaries, samples, decompiled third-party code, VM exports or live firewall configurations are distributed here.
