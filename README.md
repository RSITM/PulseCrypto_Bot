# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8469
First observation: 2026-11-07T00:01:21.862000+00:00
Latest observation: 2026-12-06T11:56:34.545000+00:00
5-minute slots captured: 8469 of 8496 expected (99.68% coverage); missing: 27
Trigger sources: schedule=34, workflow_dispatch=8435

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8469 | 8461 | 7 | 8468 | 0 | 0 | 0 | 0.3286 |
| ETHUSDT | 8469 | 8462 | 7 | 8469 | 0 | 0 | 0 | 0.6651 |
| SOLUSDT | 8469 | 8462 | 7 | 8469 | 0 | 1 | 1 | 1.9975 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
