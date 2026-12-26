# Execution rights and write consistency

[日本語](authority.md) · **English** · [简体中文](authority.zh-CN.md)

The mechanisms below are under evaluation in isolated prototypes. The standard Agent does not provide these guarantees.

## What happens if the node managing execution rights stops?

In the [architecture diagram](architecture.en.md), node A keeps the Work record. If execution node B stops, A can use that record to decide whether to reassign the work. If A itself stops, the other nodes may be unable to tell which node currently holds the right to run it.

A prototype uses Raft across three processes to manage execution rights. Testing continues in isolation. The standard RC6 Agent still uses the existing mechanism.

## Protecting external writes

Even if the Agent rejects requests from an older generation, a database that receives writes directly from the application may be unaware that the holder has changed.

In a test destination, the generation check and the data update run in a single transaction. This lets the destination reject writes from a previous holder. Each external service also needs a way to recognize duplicate operations.

## A delayed release request

Suppose a completion notice from generation 1 arrives after generation 2 has started. The Work ID matches, but the generation differs. Rejecting the release prevents the delayed notice from clearing the current reservation. External destinations need to perform an equivalent check before accepting writes.

[Documentation index](README.en.md)
