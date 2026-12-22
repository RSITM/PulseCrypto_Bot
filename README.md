# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8514
First observation: 2026-11-23T00:01:34.750000+00:00
Latest observation: 2026-12-22T15:51:36.352000+00:00
5-minute slots captured: 8514 of 8543 expected (99.66% coverage); missing: 29
Trigger sources: schedule=29, workflow_dispatch=8485

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8514 | 8506 | 7 | 8513 | 0 | 0 | 0 | 0.6204 |
| ETHUSDT | 8514 | 8507 | 7 | 8514 | 0 | 1 | 0 | 0.9656 |
| SOLUSDT | 8514 | 8507 | 7 | 8514 | 0 | 2 | 2 | 2.181 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
