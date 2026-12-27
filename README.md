# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8534
First observation: 2026-11-28T00:01:31.482000+00:00
Latest observation: 2026-12-27T17:11:32.391000+00:00
5-minute slots captured: 8534 of 8559 expected (99.71% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8505

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8534 | 8524 | 9 | 8533 | 0 | 1 | 0 | 0.6338 |
| ETHUSDT | 8534 | 8525 | 9 | 8534 | 0 | 2 | 1 | 0.9777 |
| SOLUSDT | 8534 | 8525 | 9 | 8534 | 0 | 2 | 2 | 2.1388 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
