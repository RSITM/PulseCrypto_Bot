# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8368
First observation: 2026-11-20T00:01:33.005000+00:00
Latest observation: 2026-12-19T02:51:30.211000+00:00
5-minute slots captured: 8368 of 8387 expected (99.77% coverage); missing: 19
Trigger sources: schedule=30, workflow_dispatch=8338

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8368 | 8361 | 6 | 8367 | 0 | 0 | 0 | 0.5892 |
| ETHUSDT | 8368 | 8362 | 6 | 8368 | 0 | 0 | 0 | 0.9321 |
| SOLUSDT | 8368 | 8362 | 6 | 8368 | 0 | 1 | 1 | 2.1899 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
