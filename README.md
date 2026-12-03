# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8388
First observation: 2026-11-04T00:01:30.435000+00:00
Latest observation: 2026-12-03T06:11:32.733000+00:00
5-minute slots captured: 8388 of 8427 expected (99.54% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8353

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8388 | 8381 | 6 | 8387 | 0 | 0 | 0 | 0.0978 |
| ETHUSDT | 8388 | 8382 | 6 | 8388 | 0 | 0 | 0 | 0.5273 |
| SOLUSDT | 8388 | 8382 | 6 | 8388 | 0 | 1 | 1 | 1.8359 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
