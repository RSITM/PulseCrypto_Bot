# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8490
First observation: 2026-11-10T00:01:21.165000+00:00
Latest observation: 2026-12-09T13:36:34.373000+00:00
5-minute slots captured: 8490 of 8516 expected (99.69% coverage); missing: 26
Trigger sources: schedule=30, workflow_dispatch=8460

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8490 | 8480 | 9 | 8489 | 0 | 0 | 0 | 0.4074 |
| ETHUSDT | 8490 | 8481 | 9 | 8490 | 0 | 0 | 0 | 0.731 |
| SOLUSDT | 8490 | 8481 | 9 | 8490 | 0 | 1 | 1 | 2.0691 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
