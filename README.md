# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8353
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T02:36:39.378000+00:00
5-minute slots captured: 8353 of 8384 expected (99.63% coverage); missing: 31
Trigger sources: schedule=34, workflow_dispatch=8319

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8353 | 8344 | 8 | 8352 | 0 | 0 | 0 | 0.1458 |
| ETHUSDT | 8353 | 8345 | 8 | 8353 | 0 | 0 | 0 | 0.5544 |
| SOLUSDT | 8353 | 8345 | 8 | 8353 | 0 | 1 | 1 | 1.8681 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
