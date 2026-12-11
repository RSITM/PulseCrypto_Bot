# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8350
First observation: 2026-11-12T00:01:36.007000+00:00
Latest observation: 2026-12-11T01:26:33.464000+00:00
5-minute slots captured: 8350 of 8370 expected (99.76% coverage); missing: 20
Trigger sources: schedule=27, workflow_dispatch=8323

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8350 | 8341 | 8 | 8349 | 0 | 0 | 0 | 0.4544 |
| ETHUSDT | 8350 | 8342 | 8 | 8350 | 0 | 0 | 0 | 0.7894 |
| SOLUSDT | 8350 | 8342 | 8 | 8350 | 0 | 1 | 1 | 2.1091 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
