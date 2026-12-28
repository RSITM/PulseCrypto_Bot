# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8328
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T00:01:27.942000+00:00
5-minute slots captured: 8328 of 8353 expected (99.7% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8299

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8328 | 8318 | 9 | 8327 | 0 | 1 | 0 | 0.6515 |
| ETHUSDT | 8328 | 8319 | 9 | 8328 | 0 | 2 | 1 | 0.993 |
| SOLUSDT | 8328 | 8319 | 9 | 8328 | 0 | 2 | 2 | 2.1431 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
