# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8596
First observation: 2026-11-30T00:01:37.495000+00:00
Latest observation: 2026-12-29T23:06:40.389000+00:00
5-minute slots captured: 8596 of 8630 expected (99.61% coverage); missing: 34
Trigger sources: schedule=27, workflow_dispatch=8569

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8596 | 8587 | 9 | 8596 | 0 | 1 | 0 | 0.6368 |
| ETHUSDT | 8596 | 8587 | 9 | 8596 | 0 | 2 | 1 | 0.994 |
| SOLUSDT | 8596 | 8587 | 9 | 8596 | 0 | 2 | 2 | 2.1359 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
