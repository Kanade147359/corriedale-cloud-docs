# Tracking execution generations and reservations in the Console

[日本語](console.md) · **English** · [简体中文](console.zh-CN.md)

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

[Documentation index](README.en.md)
