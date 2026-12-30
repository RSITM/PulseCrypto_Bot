# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8344
First observation: 2026-12-01T00:01:28.480000+00:00
Latest observation: 2026-12-30T02:06:47.568000+00:00
5-minute slots captured: 8344 of 8378 expected (99.59% coverage); missing: 34
Trigger sources: schedule=27, workflow_dispatch=8317

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8344 | 8335 | 9 | 8344 | 0 | 1 | 0 | 0.6536 |
| ETHUSDT | 8344 | 8335 | 9 | 8344 | 0 | 2 | 1 | 1.0025 |
| SOLUSDT | 8344 | 8335 | 9 | 8344 | 0 | 2 | 2 | 2.1353 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
