# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8523
First observation: 2026-11-10T00:01:21.165000+00:00
Latest observation: 2026-12-09T16:21:27.010000+00:00
5-minute slots captured: 8523 of 8549 expected (99.7% coverage); missing: 26
Trigger sources: schedule=30, workflow_dispatch=8493

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8523 | 8513 | 9 | 8522 | 0 | 0 | 0 | 0.409 |
| ETHUSDT | 8523 | 8514 | 9 | 8523 | 0 | 0 | 0 | 0.7331 |
| SOLUSDT | 8523 | 8514 | 9 | 8523 | 0 | 1 | 1 | 2.0694 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
