# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8523
First observation: 2026-12-01T00:01:28.480000+00:00
Latest observation: 2026-12-30T17:01:33.124000+00:00
5-minute slots captured: 8523 of 8557 expected (99.6% coverage); missing: 34
Trigger sources: schedule=27, workflow_dispatch=8496

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8523 | 8514 | 9 | 8523 | 0 | 1 | 0 | 0.6449 |
| ETHUSDT | 8523 | 8514 | 9 | 8523 | 0 | 2 | 1 | 1.0002 |
| SOLUSDT | 8523 | 8514 | 9 | 8523 | 0 | 2 | 2 | 2.1338 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
