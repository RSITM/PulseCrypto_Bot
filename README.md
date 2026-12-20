# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8565
First observation: 2026-11-21T00:01:27.749000+00:00
Latest observation: 2026-12-20T19:36:47.319000+00:00
5-minute slots captured: 8565 of 8588 expected (99.73% coverage); missing: 23
Trigger sources: schedule=31, workflow_dispatch=8534

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8565 | 8557 | 7 | 8564 | 0 | 0 | 0 | 0.5931 |
| ETHUSDT | 8565 | 8558 | 7 | 8565 | 0 | 1 | 0 | 0.9472 |
| SOLUSDT | 8565 | 8558 | 7 | 8565 | 0 | 2 | 2 | 2.1899 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
