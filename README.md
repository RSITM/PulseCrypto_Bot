# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8481
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T11:51:34.311000+00:00
5-minute slots captured: 8481 of 8495 expected (99.84% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8455

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8481 | 8475 | 5 | 8480 | 0 | 0 | 0 | 0.5449 |
| ETHUSDT | 8481 | 8476 | 5 | 8481 | 0 | 0 | 0 | 0.8751 |
| SOLUSDT | 8481 | 8476 | 5 | 8481 | 0 | 1 | 1 | 2.1606 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
