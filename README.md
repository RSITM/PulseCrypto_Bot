# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8550
First observation: 2026-11-23T00:01:34.750000+00:00
Latest observation: 2026-12-22T18:51:31.952000+00:00
5-minute slots captured: 8550 of 8579 expected (99.66% coverage); missing: 29
Trigger sources: schedule=29, workflow_dispatch=8521

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8550 | 8542 | 7 | 8549 | 0 | 0 | 0 | 0.6185 |
| ETHUSDT | 8550 | 8543 | 7 | 8550 | 0 | 1 | 0 | 0.9652 |
| SOLUSDT | 8550 | 8543 | 7 | 8550 | 0 | 2 | 2 | 2.1808 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
