# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8538
First observation: 2026-11-27T00:01:27.827000+00:00
Latest observation: 2026-12-26T17:26:40.328000+00:00
5-minute slots captured: 8538 of 8562 expected (99.72% coverage); missing: 24
Trigger sources: schedule=31, workflow_dispatch=8507

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8538 | 8529 | 8 | 8537 | 0 | 1 | 0 | 0.6325 |
| ETHUSDT | 8538 | 8530 | 8 | 8538 | 0 | 2 | 1 | 0.9778 |
| SOLUSDT | 8538 | 8530 | 8 | 8538 | 0 | 2 | 2 | 2.1401 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
