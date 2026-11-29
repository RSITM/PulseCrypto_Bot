# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8505
First observation: 2026-10-31T00:01:32.158000+00:00
Latest observation: 2026-11-29T15:56:31.272000+00:00
5-minute slots captured: 8505 of 8544 expected (99.54% coverage); missing: 39
Trigger sources: schedule=36, workflow_dispatch=8469

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8505 | 8497 | 7 | 8504 | 0 | 0 | 0 | 0.0938 |
| ETHUSDT | 8505 | 8498 | 7 | 8505 | 0 | 0 | 0 | 0.4808 |
| SOLUSDT | 8505 | 8498 | 7 | 8505 | 0 | 0 | 0 | 1.7889 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
