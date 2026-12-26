# Corriedale Cloud

[日本語](README.md) · **English** · [简体中文](README.zh-CN.md)

Corriedale Cloud is an experimental distributed platform that lets people pool spare CPU capacity and memory from their PCs and servers. The goal of this independent project is to give people another way to run cloud services using machines they already own.

**This repository contains design notes and test results.** The implementation and runtime images are private.

## How it works

Consider a numerical calculation submitted from a laptop and run on a home desktop.

1. The desktop owner sets a limit on how much CPU capacity and memory to share.
2. The user registers an application through the CLI or web console, specifying the program and its resource requirements.
3. The Agent on an eligible machine claims the work, reserves capacity in its local ledger, and starts the program.

The machine that registers an application can therefore differ from the one that runs it. The design groups responsibilities into six logical areas called Fabrics — Network, Resource, State, Workload, Event, and Security.

## Current capabilities and plans

The development build supports one-off compute jobs, web applications, and static site hosting. Execution options include OCI containers and WebAssembly (Wasm). Availability varies by operating system and build configuration.

The long-term goal is a general-purpose cloud platform where users can combine compute, storage, and networking services, as they can with [OpenStack](https://www.openstack.org/). Potential services include CI/CD runners, high-performance computing (HPC), and distributed inference for large language models.

## Behind the name

Corriedale is a breed of sheep. The Japanese word *hitsujigumo* (羊雲) describes a sky dotted with small clouds that resemble a flock of sheep. That image inspired the idea of individual machines coming together to form one cloud.

## Technical notes

Updated December 26, 2026. Start with [platform coverage](platforms.en.md) for the evidence and limits, then explore the [architecture](architecture.en.md).

| Document | Coverage |
| --- | --- |
| [Architecture](architecture.en.md) | Six Fabrics, execution rights, reservations, naming, and static hosting |
| [Networking](network.en.md) | Path selection, departure and rejoining in a three-Agent cluster, future tests |
| [Console and authenticated Wasm](console.en.md) | Reading the dashboard, authenticated execution, restart and reservation recovery |
| [Platform tests](platforms.en.md) | OS coverage, independent RC6 review, and planned multi-host tests |
| [Recovery measurements](recovery.en.md) | Time to restore HTTP responses after stopping an Agent |
| [Execution rights and external writes](authority.en.md) | Execution generations, the Raft prototype, and duplicate writes |

## Hello Web

The [sample Application manifest](hello-web.yaml) requests one OCI container, 100 mCPU, and 64 MiB of memory. It exposes HTTP on port 8080. The image reference is local to the development environment, so the manifest alone cannot start the application.

## Test scope

RC6 is an integration candidate under development. Each report identifies the version and environment tested. Use is limited to controlled test environments. Do not expose the management API to the internet or use the current build in production.
