# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8491
First observation: 2026-11-08T00:01:26.350000+00:00
Latest observation: 2026-12-07T13:46:33.187000+00:00
5-minute slots captured: 8491 of 8518 expected (99.68% coverage); missing: 27
Trigger sources: schedule=30, workflow_dispatch=8461

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8491 | 8483 | 7 | 8490 | 0 | 0 | 0 | 0.366 |
| ETHUSDT | 8491 | 8484 | 7 | 8491 | 0 | 0 | 0 | 0.6946 |
| SOLUSDT | 8491 | 8484 | 7 | 8491 | 0 | 1 | 1 | 2.0207 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
