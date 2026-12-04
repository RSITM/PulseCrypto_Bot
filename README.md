# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8520
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T16:36:27.231000+00:00
5-minute slots captured: 8520 of 8552 expected (99.63% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8486

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8520 | 8511 | 8 | 8519 | 0 | 0 | 0 | 0.1601 |
| ETHUSDT | 8520 | 8512 | 8 | 8520 | 0 | 0 | 0 | 0.5623 |
| SOLUSDT | 8520 | 8512 | 8 | 8520 | 0 | 1 | 1 | 1.8779 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
