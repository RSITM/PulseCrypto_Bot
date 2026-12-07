# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8600
First observation: 2026-11-08T00:01:26.350000+00:00
Latest observation: 2026-12-07T23:06:26.831000+00:00
5-minute slots captured: 8600 of 8630 expected (99.65% coverage); missing: 30
Trigger sources: schedule=30, workflow_dispatch=8570

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8600 | 8591 | 8 | 8599 | 0 | 0 | 0 | 0.3769 |
| ETHUSDT | 8600 | 8592 | 8 | 8600 | 0 | 0 | 0 | 0.7011 |
| SOLUSDT | 8600 | 8592 | 8 | 8600 | 0 | 1 | 1 | 2.0215 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
