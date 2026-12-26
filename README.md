# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8483
First observation: 2026-11-27T00:01:27.827000+00:00
Latest observation: 2026-12-26T12:51:40.114000+00:00
5-minute slots captured: 8483 of 8507 expected (99.72% coverage); missing: 24
Trigger sources: schedule=31, workflow_dispatch=8452

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8483 | 8474 | 8 | 8482 | 0 | 1 | 0 | 0.6356 |
| ETHUSDT | 8483 | 8475 | 8 | 8483 | 0 | 2 | 1 | 0.9803 |
| SOLUSDT | 8483 | 8475 | 8 | 8483 | 0 | 2 | 2 | 2.1412 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
