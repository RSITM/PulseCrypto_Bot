# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8453
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T09:31:23.364000+00:00
5-minute slots captured: 8453 of 8467 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8427

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8453 | 8447 | 5 | 8452 | 0 | 0 | 0 | 0.5434 |
| ETHUSDT | 8453 | 8448 | 5 | 8453 | 0 | 0 | 0 | 0.8731 |
| SOLUSDT | 8453 | 8448 | 5 | 8453 | 0 | 1 | 1 | 2.1609 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
