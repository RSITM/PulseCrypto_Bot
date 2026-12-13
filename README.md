# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8602
First observation: 2026-11-14T00:01:35.728000+00:00
Latest observation: 2026-12-13T22:36:29.233000+00:00
5-minute slots captured: 8602 of 8624 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8578

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8602 | 8595 | 6 | 8601 | 0 | 0 | 0 | 0.4658 |
| ETHUSDT | 8602 | 8596 | 6 | 8602 | 0 | 0 | 0 | 0.8073 |
| SOLUSDT | 8602 | 8596 | 6 | 8602 | 0 | 1 | 1 | 2.1349 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
