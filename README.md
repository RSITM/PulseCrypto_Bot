# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8494
First observation: 2026-11-17T00:01:21.370000+00:00
Latest observation: 2026-12-16T12:56:25.389000+00:00
5-minute slots captured: 8494 of 8508 expected (99.84% coverage); missing: 14
Trigger sources: schedule=25, workflow_dispatch=8469

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8494 | 8488 | 5 | 8493 | 0 | 0 | 0 | 0.5193 |
| ETHUSDT | 8494 | 8489 | 5 | 8494 | 0 | 0 | 0 | 0.8504 |
| SOLUSDT | 8494 | 8489 | 5 | 8494 | 0 | 1 | 1 | 2.1498 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
