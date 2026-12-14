# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8456
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T10:26:27.126000+00:00
5-minute slots captured: 8456 of 8478 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8432

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8456 | 8449 | 6 | 8455 | 0 | 0 | 0 | 0.4754 |
| ETHUSDT | 8456 | 8450 | 6 | 8456 | 0 | 0 | 0 | 0.8135 |
| SOLUSDT | 8456 | 8450 | 6 | 8456 | 0 | 1 | 1 | 2.1366 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
