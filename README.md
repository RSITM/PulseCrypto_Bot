# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8579
First observation: 2026-11-12T00:01:36.007000+00:00
Latest observation: 2026-12-11T20:31:32.846000+00:00
5-minute slots captured: 8579 of 8599 expected (99.77% coverage); missing: 20
Trigger sources: schedule=27, workflow_dispatch=8552

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8579 | 8570 | 8 | 8578 | 0 | 0 | 0 | 0.4549 |
| ETHUSDT | 8579 | 8571 | 8 | 8579 | 0 | 0 | 0 | 0.7932 |
| SOLUSDT | 8579 | 8571 | 8 | 8579 | 0 | 1 | 1 | 2.109 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
