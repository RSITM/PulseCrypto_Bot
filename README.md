# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8516
First observation: 2026-11-04T00:01:30.435000+00:00
Latest observation: 2026-12-03T16:51:34.038000+00:00
5-minute slots captured: 8516 of 8555 expected (99.54% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8481

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8516 | 8509 | 6 | 8515 | 0 | 0 | 0 | 0.1265 |
| ETHUSDT | 8516 | 8510 | 6 | 8516 | 0 | 0 | 0 | 0.5383 |
| SOLUSDT | 8516 | 8510 | 6 | 8516 | 0 | 1 | 1 | 1.8491 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
