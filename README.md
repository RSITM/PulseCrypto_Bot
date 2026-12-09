# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8524
First observation: 2026-11-10T00:01:21.165000+00:00
Latest observation: 2026-12-09T16:26:40.939000+00:00
5-minute slots captured: 8524 of 8550 expected (99.7% coverage); missing: 26
Trigger sources: schedule=30, workflow_dispatch=8494

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8524 | 8514 | 9 | 8523 | 0 | 0 | 0 | 0.4089 |
| ETHUSDT | 8524 | 8515 | 9 | 8524 | 0 | 0 | 0 | 0.7335 |
| SOLUSDT | 8524 | 8515 | 9 | 8524 | 0 | 1 | 1 | 2.0693 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
