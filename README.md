# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8531
First observation: 2026-11-26T00:01:35.159000+00:00
Latest observation: 2026-12-25T16:51:37.838000+00:00
5-minute slots captured: 8531 of 8555 expected (99.72% coverage); missing: 24
Trigger sources: schedule=29, workflow_dispatch=8502

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8531 | 8522 | 8 | 8530 | 0 | 1 | 0 | 0.6302 |
| ETHUSDT | 8531 | 8523 | 8 | 8531 | 0 | 2 | 1 | 0.9755 |
| SOLUSDT | 8531 | 8523 | 8 | 8531 | 0 | 2 | 2 | 2.1425 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
