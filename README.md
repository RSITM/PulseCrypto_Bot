# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8362
First observation: 2026-12-03T00:01:34.216000+00:00
Latest observation: 2027-01-01T03:36:32.099000+00:00
5-minute slots captured: 8362 of 8396 expected (99.6% coverage); missing: 34
Trigger sources: schedule=27, workflow_dispatch=8335

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8362 | 8353 | 9 | 8362 | 0 | 1 | 0 | 0.6652 |
| ETHUSDT | 8362 | 8353 | 9 | 8362 | 0 | 2 | 2 | 1.0102 |
| SOLUSDT | 8362 | 8353 | 9 | 8362 | 0 | 1 | 1 | 2.1481 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
