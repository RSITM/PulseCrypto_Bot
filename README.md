# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8494
First observation: 2026-11-12T00:01:36.007000+00:00
Latest observation: 2026-12-11T13:26:33.473000+00:00
5-minute slots captured: 8494 of 8514 expected (99.77% coverage); missing: 20
Trigger sources: schedule=27, workflow_dispatch=8467

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8494 | 8485 | 8 | 8493 | 0 | 0 | 0 | 0.4543 |
| ETHUSDT | 8494 | 8486 | 8 | 8494 | 0 | 0 | 0 | 0.7913 |
| SOLUSDT | 8494 | 8486 | 8 | 8494 | 0 | 1 | 1 | 2.1089 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
