# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8574
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T20:41:38.576000+00:00
5-minute slots captured: 8574 of 8601 expected (99.69% coverage); missing: 27
Trigger sources: schedule=29, workflow_dispatch=8545

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8574 | 8564 | 9 | 8573 | 0 | 1 | 0 | 0.638 |
| ETHUSDT | 8574 | 8565 | 9 | 8574 | 0 | 2 | 1 | 0.9874 |
| SOLUSDT | 8574 | 8565 | 9 | 8574 | 0 | 2 | 2 | 2.1427 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
