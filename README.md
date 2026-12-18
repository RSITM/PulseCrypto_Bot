# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8423
First observation: 2026-11-19T00:01:26.692000+00:00
Latest observation: 2026-12-18T07:01:37.697000+00:00
5-minute slots captured: 8423 of 8437 expected (99.83% coverage); missing: 14
Trigger sources: schedule=28, workflow_dispatch=8395

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8423 | 8417 | 5 | 8422 | 0 | 0 | 0 | 0.5663 |
| ETHUSDT | 8423 | 8418 | 5 | 8423 | 0 | 0 | 0 | 0.8983 |
| SOLUSDT | 8423 | 8418 | 5 | 8423 | 0 | 1 | 1 | 2.1763 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
