# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8527
First observation: 2026-11-13T00:01:20.782000+00:00
Latest observation: 2026-12-12T16:16:31.333000+00:00
5-minute slots captured: 8527 of 8548 expected (99.75% coverage); missing: 21
Trigger sources: schedule=26, workflow_dispatch=8501

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8527 | 8520 | 6 | 8526 | 0 | 0 | 0 | 0.4613 |
| ETHUSDT | 8527 | 8521 | 6 | 8527 | 0 | 0 | 0 | 0.8032 |
| SOLUSDT | 8527 | 8521 | 6 | 8527 | 0 | 1 | 1 | 2.1231 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
