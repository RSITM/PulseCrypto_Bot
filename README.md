# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8436
First observation: 2026-11-14T00:01:35.728000+00:00
Latest observation: 2026-12-13T08:46:24.941000+00:00
5-minute slots captured: 8436 of 8458 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8412

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8436 | 8429 | 6 | 8435 | 0 | 0 | 0 | 0.4707 |
| ETHUSDT | 8436 | 8430 | 6 | 8436 | 0 | 0 | 0 | 0.8117 |
| SOLUSDT | 8436 | 8430 | 6 | 8436 | 0 | 1 | 1 | 2.1399 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
