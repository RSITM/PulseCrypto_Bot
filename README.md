# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8571
First observation: 2026-11-08T00:01:26.350000+00:00
Latest observation: 2026-12-07T20:41:27.085000+00:00
5-minute slots captured: 8571 of 8601 expected (99.65% coverage); missing: 30
Trigger sources: schedule=30, workflow_dispatch=8541

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8571 | 8562 | 8 | 8570 | 0 | 0 | 0 | 0.3754 |
| ETHUSDT | 8571 | 8563 | 8 | 8571 | 0 | 0 | 0 | 0.7004 |
| SOLUSDT | 8571 | 8563 | 8 | 8571 | 0 | 1 | 1 | 2.0215 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
