# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8469
First observation: 2026-11-03T00:01:23.104000+00:00
Latest observation: 2026-12-02T12:56:28.277000+00:00
5-minute slots captured: 8469 of 8508 expected (99.54% coverage); missing: 39
Trigger sources: schedule=36, workflow_dispatch=8433

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8469 | 8462 | 6 | 8468 | 0 | 0 | 0 | 0.0938 |
| ETHUSDT | 8469 | 8463 | 6 | 8469 | 0 | 0 | 0 | 0.5179 |
| SOLUSDT | 8469 | 8463 | 6 | 8469 | 0 | 1 | 1 | 1.8248 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
