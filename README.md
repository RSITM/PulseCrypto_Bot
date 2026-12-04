# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8328
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T00:31:33.862000+00:00
5-minute slots captured: 8328 of 8359 expected (99.63% coverage); missing: 31
Trigger sources: schedule=34, workflow_dispatch=8294

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8328 | 8321 | 6 | 8327 | 0 | 0 | 0 | 0.1448 |
| ETHUSDT | 8328 | 8322 | 6 | 8328 | 0 | 0 | 0 | 0.5536 |
| SOLUSDT | 8328 | 8322 | 6 | 8328 | 0 | 1 | 1 | 1.8682 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
