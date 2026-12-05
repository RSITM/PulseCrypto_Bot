# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8560
First observation: 2026-11-06T00:01:21.051000+00:00
Latest observation: 2026-12-05T19:36:29.879000+00:00
5-minute slots captured: 8560 of 8588 expected (99.67% coverage); missing: 28
Trigger sources: schedule=34, workflow_dispatch=8526

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8560 | 8552 | 7 | 8559 | 0 | 0 | 0 | 0.306 |
| ETHUSDT | 8560 | 8553 | 7 | 8560 | 0 | 0 | 0 | 0.644 |
| SOLUSDT | 8560 | 8553 | 7 | 8560 | 0 | 1 | 1 | 1.9771 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
