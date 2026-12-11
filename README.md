# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8527
First observation: 2026-11-12T00:01:36.007000+00:00
Latest observation: 2026-12-11T16:11:30.136000+00:00
5-minute slots captured: 8527 of 8547 expected (99.77% coverage); missing: 20
Trigger sources: schedule=27, workflow_dispatch=8500

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8527 | 8518 | 8 | 8526 | 0 | 0 | 0 | 0.4555 |
| ETHUSDT | 8527 | 8519 | 8 | 8527 | 0 | 0 | 0 | 0.7926 |
| SOLUSDT | 8527 | 8519 | 8 | 8527 | 0 | 1 | 1 | 2.1094 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
