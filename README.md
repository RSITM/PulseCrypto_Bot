# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8437
First observation: 2026-11-11T00:01:28.366000+00:00
Latest observation: 2026-12-10T09:11:23.671000+00:00
5-minute slots captured: 8437 of 8463 expected (99.69% coverage); missing: 26
Trigger sources: schedule=29, workflow_dispatch=8408

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8437 | 8427 | 9 | 8436 | 0 | 0 | 0 | 0.4366 |
| ETHUSDT | 8437 | 8428 | 9 | 8437 | 0 | 0 | 0 | 0.7636 |
| SOLUSDT | 8437 | 8428 | 9 | 8437 | 0 | 1 | 1 | 2.0884 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
