# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8515
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T16:11:41.844000+00:00
5-minute slots captured: 8515 of 8547 expected (99.63% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8481

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8515 | 8506 | 8 | 8514 | 0 | 0 | 0 | 0.1597 |
| ETHUSDT | 8515 | 8507 | 8 | 8515 | 0 | 0 | 0 | 0.562 |
| SOLUSDT | 8515 | 8507 | 8 | 8515 | 0 | 1 | 1 | 1.8778 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
