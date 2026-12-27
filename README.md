# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8571
First observation: 2026-11-28T00:01:31.482000+00:00
Latest observation: 2026-12-27T20:16:42.337000+00:00
5-minute slots captured: 8571 of 8596 expected (99.71% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8542

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8571 | 8561 | 9 | 8570 | 0 | 1 | 0 | 0.6323 |
| ETHUSDT | 8571 | 8562 | 9 | 8571 | 0 | 2 | 1 | 0.976 |
| SOLUSDT | 8571 | 8562 | 9 | 8571 | 0 | 2 | 2 | 2.1382 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
