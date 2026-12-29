# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8355
First observation: 2026-11-30T00:01:37.495000+00:00
Latest observation: 2026-12-29T02:26:35.882000+00:00
5-minute slots captured: 8355 of 8382 expected (99.68% coverage); missing: 27
Trigger sources: schedule=27, workflow_dispatch=8328

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8355 | 8346 | 9 | 8355 | 0 | 1 | 0 | 0.6519 |
| ETHUSDT | 8355 | 8346 | 9 | 8355 | 0 | 2 | 1 | 0.9995 |
| SOLUSDT | 8355 | 8346 | 9 | 8355 | 0 | 2 | 2 | 2.1385 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
