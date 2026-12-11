# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8559
First observation: 2026-11-12T00:01:36.007000+00:00
Latest observation: 2026-12-11T18:51:29.212000+00:00
5-minute slots captured: 8559 of 8579 expected (99.77% coverage); missing: 20
Trigger sources: schedule=27, workflow_dispatch=8532

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8559 | 8550 | 8 | 8558 | 0 | 0 | 0 | 0.4552 |
| ETHUSDT | 8559 | 8551 | 8 | 8559 | 0 | 0 | 0 | 0.7937 |
| SOLUSDT | 8559 | 8551 | 8 | 8559 | 0 | 1 | 1 | 2.1089 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
