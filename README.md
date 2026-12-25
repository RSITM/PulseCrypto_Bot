# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8469
First observation: 2026-11-26T00:01:35.159000+00:00
Latest observation: 2026-12-25T11:41:36.116000+00:00
5-minute slots captured: 8469 of 8493 expected (99.72% coverage); missing: 24
Trigger sources: schedule=28, workflow_dispatch=8441

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8469 | 8460 | 8 | 8468 | 0 | 1 | 0 | 0.6332 |
| ETHUSDT | 8469 | 8461 | 8 | 8469 | 0 | 2 | 1 | 0.9769 |
| SOLUSDT | 8469 | 8461 | 8 | 8469 | 0 | 2 | 2 | 2.1454 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
