# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8561
First observation: 2026-11-26T00:01:35.159000+00:00
Latest observation: 2026-12-25T19:21:37.425000+00:00
5-minute slots captured: 8561 of 8585 expected (99.72% coverage); missing: 24
Trigger sources: schedule=29, workflow_dispatch=8532

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8561 | 8552 | 8 | 8560 | 0 | 1 | 0 | 0.6284 |
| ETHUSDT | 8561 | 8553 | 8 | 8561 | 0 | 2 | 1 | 0.9742 |
| SOLUSDT | 8561 | 8553 | 8 | 8561 | 0 | 2 | 2 | 2.1412 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
