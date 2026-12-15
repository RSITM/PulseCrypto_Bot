# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8465
First observation: 2026-11-16T00:01:28.270000+00:00
Latest observation: 2026-12-15T11:06:36.527000+00:00
5-minute slots captured: 8465 of 8486 expected (99.75% coverage); missing: 21
Trigger sources: schedule=25, workflow_dispatch=8440

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8465 | 8458 | 6 | 8464 | 0 | 0 | 0 | 0.4905 |
| ETHUSDT | 8465 | 8459 | 6 | 8465 | 0 | 0 | 0 | 0.8253 |
| SOLUSDT | 8465 | 8459 | 6 | 8465 | 0 | 1 | 1 | 2.143 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
