# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8335
First observation: 2026-11-14T00:01:35.728000+00:00
Latest observation: 2026-12-13T00:21:22.420000+00:00
5-minute slots captured: 8335 of 8357 expected (99.74% coverage); missing: 22
Trigger sources: schedule=23, workflow_dispatch=8312

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8335 | 8328 | 6 | 8334 | 0 | 0 | 0 | 0.4727 |
| ETHUSDT | 8335 | 8329 | 6 | 8335 | 0 | 0 | 0 | 0.8124 |
| SOLUSDT | 8335 | 8329 | 6 | 8335 | 0 | 1 | 1 | 2.1389 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
