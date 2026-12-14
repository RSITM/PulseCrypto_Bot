# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8454
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T10:16:24.381000+00:00
5-minute slots captured: 8454 of 8476 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8430

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8454 | 8447 | 6 | 8453 | 0 | 0 | 0 | 0.4753 |
| ETHUSDT | 8454 | 8448 | 6 | 8454 | 0 | 0 | 0 | 0.8134 |
| SOLUSDT | 8454 | 8448 | 6 | 8454 | 0 | 1 | 1 | 2.1367 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
