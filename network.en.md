# Connection candidates and fallback

[日本語](network.md) · **English** · [简体中文](network.zh-CN.md)

## Discovering peers

Each Agent saves its identity so that peers can recognize it after a restart. When joining a cluster, it contacts known nodes to exchange membership information and learn what each node can do.

A laptop can move to a different network and acquire a new address while retaining its identity. Corriedale Cloud therefore tracks candidate addresses and the outcomes of connection attempts separately from node identity. If one address fails, the Agent can try another.

## Why a fallback test behaved differently on Windows

The test lists a port with no listening application as the first candidate. It then checks whether the Agent connects to the next candidate.

The test passed on WSL2 but failed on native Windows. It expected an immediate connection refusal. On Windows, the two-second connection deadline sometimes expired before the operating system reported the refusal.

The proposed revision accepts either outcome for the first candidate on Windows and checks that the Agent tries the next one. A separate test checks that the Agent classifies the error it actually received correctly. The revised test still needs a run on a physical Windows machine.

Corriedale Cloud also implements authenticated QUIC for direct communication through NAT. Agent HTTP traffic and application URLs do not automatically use this path.

[Documentation index](README.en.md)
