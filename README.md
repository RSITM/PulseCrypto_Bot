# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8393
First observation: 2026-12-03T00:01:34.216000+00:00
Latest observation: 2027-01-01T06:11:27.664000+00:00
5-minute slots captured: 8393 of 8427 expected (99.6% coverage); missing: 34
Trigger sources: schedule=27, workflow_dispatch=8366

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8393 | 8384 | 9 | 8393 | 0 | 1 | 0 | 0.663 |
| ETHUSDT | 8393 | 8384 | 9 | 8393 | 0 | 2 | 2 | 1.0089 |
| SOLUSDT | 8393 | 8384 | 9 | 8393 | 0 | 1 | 1 | 2.1491 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
