# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8471
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T12:06:26.521000+00:00
5-minute slots captured: 8471 of 8498 expected (99.68% coverage); missing: 27
Trigger sources: schedule=29, workflow_dispatch=8442

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8471 | 8461 | 9 | 8470 | 0 | 1 | 0 | 0.6432 |
| ETHUSDT | 8471 | 8462 | 9 | 8471 | 0 | 2 | 1 | 0.9897 |
| SOLUSDT | 8471 | 8462 | 9 | 8471 | 0 | 2 | 2 | 2.1424 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
