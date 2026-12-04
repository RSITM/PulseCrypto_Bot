# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8334
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T01:01:56.053000+00:00
5-minute slots captured: 8334 of 8365 expected (99.63% coverage); missing: 31
Trigger sources: schedule=34, workflow_dispatch=8300

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8334 | 8326 | 7 | 8333 | 0 | 0 | 0 | 0.1451 |
| ETHUSDT | 8334 | 8327 | 7 | 8334 | 0 | 0 | 0 | 0.5537 |
| SOLUSDT | 8334 | 8327 | 7 | 8334 | 0 | 1 | 1 | 1.8681 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
