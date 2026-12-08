# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8407
First observation: 2026-11-09T00:01:26.731000+00:00
Latest observation: 2026-12-08T06:46:27.596000+00:00
5-minute slots captured: 8407 of 8434 expected (99.68% coverage); missing: 27
Trigger sources: schedule=30, workflow_dispatch=8377

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8407 | 8397 | 9 | 8406 | 0 | 0 | 0 | 0.3919 |
| ETHUSDT | 8407 | 8398 | 9 | 8407 | 0 | 0 | 0 | 0.7176 |
| SOLUSDT | 8407 | 8398 | 9 | 8407 | 0 | 1 | 1 | 2.0498 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
