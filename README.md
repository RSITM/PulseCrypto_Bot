# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8519
First observation: 2026-11-11T00:01:28.366000+00:00
Latest observation: 2026-12-10T16:01:35.443000+00:00
5-minute slots captured: 8519 of 8545 expected (99.7% coverage); missing: 26
Trigger sources: schedule=29, workflow_dispatch=8490

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8519 | 8509 | 9 | 8518 | 0 | 0 | 0 | 0.4394 |
| ETHUSDT | 8519 | 8510 | 9 | 8519 | 0 | 0 | 0 | 0.7681 |
| SOLUSDT | 8519 | 8510 | 9 | 8519 | 0 | 1 | 1 | 2.0874 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
