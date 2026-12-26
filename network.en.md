# Network Fabric — peer discovery and path selection

[日本語](network.md) · **English** · [简体中文](network.zh-CN.md)

*Updated December 26, 2026*

**Network Fabric separates the identity of a peer from the path used to reach it.** A laptop moving from Ethernet to Wi-Fi may acquire a different address while remaining the same node.

## Selecting a path

```mermaid
flowchart TD
    A["Select target Node ID"] --> B["Read current candidates"]
    B --> C["Choose an eligible candidate"]
    C --> D{"Connected?"}
    D -->|"Yes"| E["Record path and result"]
    D -->|"No"| F["Record reason for failure"]
    F --> G{"Any untried candidates?"}
    G -->|"Yes"| C
    G -->|"No"| H["Report unreachable"]
```

Fallback tries another route to the same peer. Moving work to a different node requires a separate [execution rights decision](authority.en.md). A missing response also does not establish that repeating an operation is safe.

## Discovering peers

Each Agent saves its identity so that peers can recognize it after a restart. When joining a cluster, it contacts known nodes to exchange membership information and learn what each node can do.

A laptop can move to a different network and acquire a new address while retaining its identity. Corriedale Cloud therefore tracks candidate addresses and the outcomes of connection attempts separately from node identity. If one address fails, the Agent can try another.

## Why a fallback test behaved differently on Windows

The test lists a port with no listening application as the first candidate. It then checks whether the Agent connects to the next candidate.

The test passed on WSL2 but failed on native Windows. It expected an immediate connection refusal. On Windows, the two-second connection deadline sometimes expired before the operating system reported the refusal.

The proposed revision accepts either outcome for the first candidate on Windows and checks that the Agent tries the next one. A separate test checks that the Agent classifies the error it actually received correctly. The revised test still needs a run on a physical Windows machine.

### Scope of NAT traversal

Corriedale Cloud also implements authenticated QUIC for direct communication through NAT. Agent HTTP traffic and application URLs do not automatically use this path.

## What three Agents observed

A demonstration based on RC6 ran three authenticated processes on one Mac — a control Agent, a holder, and an observer.

| Stage | Observation | Interpretation |
| --- | --- | --- |
| After joining | Three Agents reported as `Alive` and six directions as `Direct` | Each Agent checked paths to the other two. |
| Holder absent | Both peers reported the holder as `Dead` and its path as `Unreachable` | Membership and path observations both changed. |
| After rejoining | Same Node ID, new incarnation | Peers recognized the same device and distinguished the new process. |

The six directions come from three pairs checked both ways. They share one host and do not represent six physical links. See [Console observations](console.en.md).

A development build containing the Windows test revision passed nine path integration tests, one error classification test, and twelve Fabric unit tests on Linux ARM64. Windows still requires its own run.

## Design questions and evaluation criteria

| Proposed feature | Question to measure |
| --- | --- |
| Maintain active peers and a reserve list | How reliably can nodes find replacement peers during repeated departures while keeping connections bounded? |
| Use multiple network interfaces | How much can we reduce downtime and reconnections when switching between Ethernet and Wi-Fi? |
| Route requests among running providers | Does combining network latency with queueing time reduce end-to-end response time? |

The next multi-host test focuses on authenticated communication in both directions, departure, and rejoining. Traversing home routers and using concurrent paths require separate tests.

[Documentation index](README.en.md)
