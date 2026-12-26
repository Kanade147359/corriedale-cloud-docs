# Platform coverage as of December 25, 2026

[日本語](platforms.md) · **English** · [简体中文](platforms.zh-CN.md)

Testing has expanded from macOS to Linux on WSL2, native Windows, Fedora, and a 32-bit Gentoo target. The results below cover each environment separately. They do not establish that these machines operated together in one cluster.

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

[Documentation index](README.en.md)
