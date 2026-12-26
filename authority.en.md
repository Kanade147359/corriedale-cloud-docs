# Execution rights and write consistency

[日本語](authority.md) · **English** · [简体中文](authority.zh-CN.md)

*Updated December 26, 2026*

**In the current build, the registration Agent manages Work records and execution rights.** The goal is to survive the loss of that Agent without granting two nodes overlapping rights to the same work.

## Three decisions behind a single task

Consider a file conversion job. A disconnected machine might keep computing even after another machine takes over.

| Decision | Where it is made | Evidence |
| --- | --- | --- |
| Who may run this task now? | Work authority | Holder, generation, and lease expiry |
| Can this machine run it? | Local reservation ledger | Owner limits and remaining capacity |
| May this result be committed? | Write destination | Current generation and whether the operation already took effect |

The current Work execution path handles the first two decisions. The third requires cooperation from the destination. Expiring a lease cannot recall a write already in transit.

## Evidence from the current Agent

In the [RC6 restart test](console.en.md), generation 1 tried to update status and release its lease after generation 2 had started. Both requests returned HTTP 409. A valid invocation still returned 200 and the generation 2 reservation remained in place.

## Managing failures and external writes

The mechanisms below are under evaluation in isolated prototypes. The standard Agent does not provide these guarantees.

### What happens if the node managing execution rights stops?

In the [architecture diagram](architecture.en.md), node A keeps the Work record. If execution node B stops, A can use that record to decide whether to reassign the work. If A itself stops, the other nodes may be unable to tell which node currently holds the right to run it.

A prototype uses Raft across three processes to manage execution rights. Testing continues in isolation. The standard RC6 Agent still uses the existing mechanism.

### Protecting external writes

Even if the Agent rejects requests from an older generation, a database that receives writes directly from the application may be unaware that the holder has changed.

In a test destination, the generation check and the data update run in a single transaction. This lets the destination reject writes from a previous holder. Each external service also needs a way to recognize duplicate operations.

### A delayed release request

Suppose a completion notice from generation 1 arrives after generation 2 has started. The Work ID matches, but the generation differs. Rejecting the release prevents the delayed notice from clearing the current reservation. External destinations need to perform an equivalent check before accepting writes.

In this example, the test destination already knows that generation 2 is current.

```mermaid
sequenceDiagram
    participant O as Previous holder
    participant A as Work authority
    participant N as New holder
    participant S as Destination
    Note over A: Generation 1 expires
    A-->>N: Grant generation 2
    N->>S: Commit generation 2 result
    O->>S: Delayed generation 1 write
    S-->>O: Reject stale generation
```

## Results from isolated prototypes

| Condition | Observed behavior |
| --- | --- |
| Only one of three processes can respond | A single voter cannot complete grants, renewals, releases, or fresh committed reads. A holder unable to reach a majority loses its lease on expiry. |
| Part of the persisted log is missing | The prototype detected the tested gap and refused to start with an obsolete generation. |
| A stale result or duplicate operation arrives after a handover | The SQLite test destination rejected writes from the previous generation and duplicate operations. |
| The response is lost after a write | Automatic retries stop while the system checks verified history for the outcome. |

The isolated Raft suite passed 37 tests using one synthetic Work record. A separate evaluation of writes to external destinations covered 16 scenarios. Mock adapters alone left all 16 inconclusive.

Open questions include partitions across independent hosts, generation checks at real destinations, and detecting a complete disk rollback. These experiments do not establish exactly-once effects for arbitrary external services.

[Documentation index](README.en.md)
