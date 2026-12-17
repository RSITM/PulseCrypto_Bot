# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8373
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T02:51:23.164000+00:00
5-minute slots captured: 8373 of 8387 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8347

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8373 | 8367 | 5 | 8372 | 0 | 0 | 0 | 0.5441 |
| ETHUSDT | 8373 | 8368 | 5 | 8373 | 0 | 0 | 0 | 0.8741 |
| SOLUSDT | 8373 | 8368 | 5 | 8373 | 0 | 1 | 1 | 2.1629 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
