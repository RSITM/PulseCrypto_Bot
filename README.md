# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8578
First observation: 2026-11-26T00:01:35.159000+00:00
Latest observation: 2026-12-25T20:46:35.121000+00:00
5-minute slots captured: 8578 of 8602 expected (99.72% coverage); missing: 24
Trigger sources: schedule=29, workflow_dispatch=8549

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8578 | 8569 | 8 | 8577 | 0 | 1 | 0 | 0.6273 |
| ETHUSDT | 8578 | 8570 | 8 | 8578 | 0 | 2 | 1 | 0.9736 |
| SOLUSDT | 8578 | 8570 | 8 | 8578 | 0 | 2 | 2 | 2.1404 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
