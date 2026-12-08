# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8501
First observation: 2026-11-09T00:01:26.731000+00:00
Latest observation: 2026-12-08T14:36:23.623000+00:00
5-minute slots captured: 8501 of 8528 expected (99.68% coverage); missing: 27
Trigger sources: schedule=30, workflow_dispatch=8471

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8501 | 8491 | 9 | 8500 | 0 | 0 | 0 | 0.3923 |
| ETHUSDT | 8501 | 8492 | 9 | 8501 | 0 | 0 | 0 | 0.7184 |
| SOLUSDT | 8501 | 8492 | 9 | 8501 | 0 | 1 | 1 | 2.0492 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
