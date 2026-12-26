# Corriedale Console — interpreting cluster state and resource allocation

[日本語](console.md) · **English** · [简体中文](console.zh-CN.md)

*Updated December 26, 2026*

**The Console helps device owners and application users inspect the same cluster.** When an application stops responding, check whether the node is reachable, whether the task has started, and whether the caller has permission.

## Where to look

| Question | View | What to check |
| --- | --- | --- |
| Is capacity available? | Dashboard | Current allocations based on Agent reports |
| Which machines have joined? | Nodes / Node Details | Identity and membership state |
| Where is the application running? | Applications / Work | Compare the definition with the current holder, generation, and execution state |
| Can nodes reach each other? | Live Cluster | Compare observations in each direction. One direction can succeed while the other fails. |
| Did a build or test pass? | Compute → CI/CD | Open saved JSON reports. The automatic cluster feed is disconnected. |

### CPU allocation versus processor activity

If a node offers 8,000 mCPU and 7,900 mCPU remains available, it has allocated 100 mCPU, or 1.25%. This figure does not measure how much time the processor spent busy. Memory reflects the difference between total and available memory after Agent accounting.

In typed capacity reports, zero available means fully allocated. Missing availability is `Unknown`. The Dashboard polls for current values and keeps no historical time series.

## Demonstration — reservations across an Agent restart

Corriedale Console is a web interface for the Agent REST API. It displays nodes, Applications, and Jobs and lets users register applications from manifests.

For this RC6 demonstration, we started two Agents on macOS, one for control and one for execution. With authentication enabled, we invoked a Wasm application, restarted the execution Agent, then stopped the application.

The Console showed the following changes. The node offered 8,000 mCPU and 64 MiB of memory. Each execution reserved 100 mCPU and 32 MiB. One CPU core corresponds to 1,000 mCPU.

| Stage | Work status | Reservations | Available CPU | Available memory |
| --- | --- | --- | ---: | ---: |
| Before startup | Not started | None | 8,000 mCPU | 64 MiB |
| After first start | Generation 1 running | Generation 1 only | 7,900 mCPU | 32 MiB |
| After Agent restart | Generation 2 running | Generation 1 released, generation 2 granted | 7,900 mCPU | 32 MiB |
| After application stop | Generation 2 stopped | Both released | 8,000 mCPU | 64 MiB |

Available memory stayed at 32 MiB across the restart. If the ledger had retained the previous reservation while adding the new one, it would have shown 0 MiB available.

We also checked which requests the system accepted.

| Request | HTTP status |
| --- | --- |
| Signed invocation by an authorized operator | 200 |
| Anonymous invocation | 401 |
| Invocation with expired or revoked permission | 403 |
| Status update or release request from the previous generation | 409 |

After rejecting requests from the previous generation, the system still returned 200 for a valid invocation of the current generation. The old holder could not cancel the new holder’s work.

## Verification coverage

- **Interface tests.** RC6 passed 83 unit tests and 147 Chrome checks. The browser count represents the same 21 checks at each of seven viewport widths.
- **Live state.** The two-Agent demonstration compared Work and reservation state after startup, restart, and shutdown. A separate RC6-based demonstration ran three Agents on one Mac, observed the holder leave and rejoin, and passed three live-view checks.

## Next validation step

Across physical hosts, compare [network paths](network.en.md), [execution generations](authority.en.md), and the execution node’s ledger for the same event. Two key checks are excluding unobserved capacity from available totals and verifying that stale reservations do not survive rejoining.

[Documentation index](README.en.md)
