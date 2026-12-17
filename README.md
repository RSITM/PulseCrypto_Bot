# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8442
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T08:36:29.776000+00:00
5-minute slots captured: 8442 of 8456 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8416

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8442 | 8436 | 5 | 8441 | 0 | 0 | 0 | 0.5433 |
| ETHUSDT | 8442 | 8437 | 5 | 8442 | 0 | 0 | 0 | 0.8726 |
| SOLUSDT | 8442 | 8437 | 5 | 8442 | 0 | 1 | 1 | 2.1608 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
