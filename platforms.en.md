# Platform coverage — what has been verified?

[日本語](platforms.md) · **English** · [简体中文](platforms.zh-CN.md)

*Updated December 26, 2026*

**Independent review of RC6 limits development use to the isolated environments tested.** Running an Agent on one device, keeping a service available across hosts, and meeting production requirements are separate milestones.

## Evidence by use case

| Question | Current evidence | Still to verify |
| --- | --- | --- |
| Can one machine run an authenticated application? | Two Agents on macOS ARM64 demonstrated signed Wasm calls and a restart. | Repeat the same workflow on other operating systems. |
| Can peers detect a departure? | Three RC6 Agents passed membership and rejoin tests. A derivative build also displayed connectivity during a departure. | Physical host shutdown, network partitions, and recovery |
| Does contributed capacity return? | CPU and memory reservations returned to baseline after the application stopped. | Impact on the owner’s work under sustained load |
| Can smaller machines participate? | Lightweight tests on Fedora and a 32-bit build targeting Gentoo | Resident Agent overhead and sustainable contributions |

RC6 is an integration candidate. The results below also include earlier builds and variants with targeted changes.

## Results by platform

| Environment | Verified | Limitations and remaining work |
| --- | --- | --- |
| macOS arm64 | RC6 Rust suite with all features enabled — 1,452 passed, 0 failed, 9 ignored. Two Agents ran an authenticated Wasm application. | Exclusions included tests using real OCI containers. |
| Ubuntu 26.04.1 / WSL2 x86_64 | RC5 Rust suite with all features enabled — 1,531 passed, 0 failed, 10 ignored. | This run used RC5. Tests using real OCI containers were among the exclusions. |
| Native Windows x64 | A development build based on RC6 passed 12 signing and distribution tests and 35 ledger tests. | Some default configuration tests remain unresolved. The demo using a protected permissions file is on hold. |
| Physical Fedora machine | 5 Python tests and 3 standalone Rust tests passed. The inputs matched those in RC6. | Measure the minimum resources for a resident Agent and how much capacity the machine can contribute. |
| Gentoo i686 target | Cross-compiled the 32-bit Agent and CLI. Static checks covered executable format and required libraries. | Start the Agent and run Work on a physical Gentoo machine. |

Versions and test coverage differ, so pass counts cannot rank operating systems by speed or readiness. Starting a program on an older PC is only the first step. The machine also needs enough spare capacity to run an application without disrupting its owner.

## Windows restrictions

In RC6, the Agent cannot fully verify that Windows protects the file containing invocation permissions. It therefore refuses to start when that file is specified.

Connectivity across home routers, OS-specific resource controls, and user permissions still need testing. The current design assumes a closed environment with trusted participants. Keep the management API off the public internet.

## Linux ARM64 retest

The first all-features run lacked a Wasm standard library, preventing some tests from running. Independent reviewers checked the `wasm32-wasip2` target in advance and ran the full feature set on the same RC6 candidate. **1,540 passed, 0 failed, and 10 were ignored.** Enforcing CPU and memory limits on real OCI containers still requires separate validation.

## Next step — separate physical hosts

The initial candidates are macOS ARM64 and Ubuntu x86_64 under Hyper-V on a separate physical machine. Preparation included 57 passing Python tests for the tools, a Console build and type check, and a successful WASI Hello Web build. Once each owner approves the conditions, the planned test will cover the following steps.

1. Join both devices and verify [authenticated traffic in both directions](network.en.md).
2. Invoke the Wasm application and compare holder, generation, and reservations in the [Console](console.en.md) with the execution node’s ledger.
3. Observe departure and rejoining, then verify that shutdown releases the reservations and stops the test services.

The setup checks do not establish that this sequence works across hosts. Windows and WSL2 on one PC, for example, share the same power supply. Recovery tests therefore count independent physical hosts separately from operating systems.

[Documentation index](README.en.md)
