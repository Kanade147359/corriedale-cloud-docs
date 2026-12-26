# Corriedale Cloud architecture — building a distributed cloud from shared devices

[日本語](architecture.md) · **English** · [简体中文](architecture.zh-CN.md)

**Corriedale Cloud aims to turn spare capacity on participants’ PCs and servers into a general-purpose distributed cloud where users can combine compute, storage, and networking services.**

A developer may need a build environment for a few minutes after each code change. A researcher might run 1,000 simulations with different inputs. Both need to find available machines, reserve resources, run programs, and collect results. A shared platform reduces the effort of building a separate cluster for each use case.

## Services and the devices behind them

Users specify the work and resources they need. Device owners set limits on what they contribute. Each participating device is a **node**. Its **Agent** checks whether those requirements and limits are compatible.

The central box in this diagram represents functions shared across Agents.

```mermaid
flowchart TD
    U["User"] --> A["Today — jobs, web apps, static sites"]
    U -.-> B["Planned — CI/CD, HPC, distributed LLM inference"]
    A --> F["Shared platform — six Fabrics"]
    B -.-> F
    F --- N["Laptop Agent"]
    F --- D["Desktop Agent"]
    F --- S["Small server Agent"]
```

The **development build** runs one-off compute jobs and web applications, serves static sites, stores files, and supports communication between nodes. Configuring storage and networking as independent user services remains a goal.

## Six Fabrics

Each Fabric groups related responsibilities. One Agent can perform several roles, so a deployment does not require six dedicated servers.

| Fabric | Decision | Current examples |
| --- | --- | --- |
| Network | Which nodes are reachable, and over which paths? | [Peer discovery and connection fallback](network.en.md) |
| Resource | How much capacity remains within the owner’s limits? | Reserve and release CPU and memory |
| State | Where should definitions and data persist? | Application and Work records, file storage |
| Workload | What should run on which machine? | Claim work, start containers or Wasm, resolve endpoints |
| Event | What changed in execution or reservations? | Record changes and [display them in the Console](console.en.md) |
| Security | Whose code may run, and who may invoke it? | Identify nodes and operators, verify signatures and permissions |

A PC might advertise 32 MiB of available memory and then start another task. Advertisements help locate candidates. The PC checks its own ledger before accepting a reservation.

## Example — registering and using a web application

Consider a web app registered on small server A and run on laptop B. Users access the Agent API through the CLI or web Console. The Agent is written in Rust and the Console uses React and TypeScript.

An **Application** defines the app. **Work** represents a unit of execution created from that definition. Its **holder** is the node currently responsible for running it.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Registration node A
    participant B as Candidate node B
    participant R as Runtime on B
    U->>A: Submit manifest
    A->>A: Save Application and Work
    B->>A: Claim Work
    A-->>B: Grant lease with expiry and generation
    B->>B: Check limits and reserve resources
    B->>R: Start application
    B->>A: Report execution status
    U->>A: Request endpoint
    A-->>U: Return current endpoint
    U->>B: Send authorized HTTP request
    B-->>U: Return application response
```

This flow runs in a closed test environment. Internet access via a Public Gateway is a future design goal. Keep the management API private.

### Choosing a runtime

| Runtime | Execution | Prerequisites |
| --- | --- | --- |
| OCI container | Started by containerd | A container runtime and an image accessible to the node |
| WebAssembly (Wasm) | A WASI HTTP component runs inside the Agent | A Wasm-enabled Agent and the component |

For the Wasm version of Hello Web, users can upload a locally built component at registration. A development tool can test its HTTP responses without starting an Agent or containerd.

The system also supports sending one-off Jobs and legacy Services to a specific destination. The lease and reservation sequence above applies to Work created from an Application.

### Finding the same application after it moves

The endpoint may change when an app moves. Corriedale Cloud tracks names, application IDs, and current providers separately.

- An **Alias** is local. Two users can assign the same name to different applications.
- A **Namespace** lets users share signed name-to-application mappings.
- A **Provider Record** identifies where an application is served. Recipients verify its signature before using it.

Use `search` to find applications, `resolve` to look up records by ID, and `url` to retrieve the current endpoint. Searches cover only records that have reached the queried nodes. The `public: true` setting controls search visibility. Invocation permissions and internet exposure are separate decisions.

## What survives when a node leaves?

| Unavailable node | Impact and current behavior |
| --- | --- |
| Execution node B | A retains the Work record so another candidate can take over. The [recovery test](recovery.en.md) restarted the application without transferring in-memory state. |
| Registration node A | Other nodes may be unable to identify the current holder. [Distributed management of execution rights](authority.en.md) is an isolated prototype. |
| File storage node | Retrieval requires another copy. Automatic cluster-wide replication and repair remain future work. |

The holder must renew its lease before it expires. When responsibility changes hands, a new generation number lets the system recognize delayed release requests from the previous holder.

Content-addressable storage (CAS) identifies files by a hash of their contents. This distinguishes different versions under the same filename. The identifier alone cannot recover a lost file.

In development, `corriedale static deploy` uploads a directory containing HTML and JavaScript to an Agent for static hosting. Adding `--publish` creates a site ID and a signed provider record. This lets one node serve the interface while another runs the API.

[Documentation index](README.en.md)
