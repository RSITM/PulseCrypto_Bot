# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8501
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T15:01:27.862000+00:00
5-minute slots captured: 8501 of 8533 expected (99.62% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8467

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8501 | 8492 | 8 | 8500 | 0 | 0 | 0 | 0.1584 |
| ETHUSDT | 8501 | 8493 | 8 | 8501 | 0 | 0 | 0 | 0.5604 |
| SOLUSDT | 8501 | 8493 | 8 | 8501 | 0 | 1 | 1 | 1.8772 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
