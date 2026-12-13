# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8472
First observation: 2026-11-14T00:01:35.728000+00:00
Latest observation: 2026-12-13T11:46:26.762000+00:00
5-minute slots captured: 8472 of 8494 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8448

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8472 | 8465 | 6 | 8471 | 0 | 0 | 0 | 0.4705 |
| ETHUSDT | 8472 | 8466 | 6 | 8472 | 0 | 0 | 0 | 0.8108 |
| SOLUSDT | 8472 | 8466 | 6 | 8472 | 0 | 1 | 1 | 2.1386 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
