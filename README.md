# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8470
First observation: 2026-11-12T00:01:36.007000+00:00
Latest observation: 2026-12-11T11:26:35.554000+00:00
5-minute slots captured: 8470 of 8490 expected (99.76% coverage); missing: 20
Trigger sources: schedule=27, workflow_dispatch=8443

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8470 | 8461 | 8 | 8469 | 0 | 0 | 0 | 0.4552 |
| ETHUSDT | 8470 | 8462 | 8 | 8470 | 0 | 0 | 0 | 0.7919 |
| SOLUSDT | 8470 | 8462 | 8 | 8470 | 0 | 1 | 1 | 2.1091 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
