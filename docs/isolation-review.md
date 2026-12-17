# Isolation review before analysis

[Back to the lab](../README.md)

This is a proposed acceptance checklist for a personally controlled lab. Each row needs fresh evidence. No result is implied by the expected behaviour.

| Boundary | Question | Evidence to retain privately |
| --- | --- | --- |
| Guest attachment | Is the analysis guest connected only to the intended private switch? | Guest adapter inventory compared with the hypervisor view |
| Host integration | Are clipboard, shared drives and folder mappings unavailable? | Integration settings and a benign transfer check |
| Gateway input | Are management services inaccessible from the analysis side? | Listener inventory and input policy for both address families |
| Forwarding | Do the guest's permitted and denied paths agree with policy? | A matched gateway record for controlled lab traffic, including IPv6 where enabled |
| Offline mode | When disconnected, is there any alternative route? | Adapter and route state captured after disconnection |
| Recovery | Can the guest return to a known clean state? | A disposable marker removed by restore and a baseline comparison |

## How a result could be misread

Suppose a request to a controlled lab endpoint times out. The endpoint might be offline, the route might be missing or policy might have stopped the request. A timeout alone leaves the cause unresolved. Confirm endpoint availability from an authorised comparison path and match the guest attempt with the gateway decision before crediting the firewall.

A successful check would apply only to that path and configuration. Record the observation time, address family and expected outcome. Revisit the affected checks whenever an adapter, integration feature or gateway policy changes.
