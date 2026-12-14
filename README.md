# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8378
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T03:56:34.709000+00:00
5-minute slots captured: 8378 of 8400 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8354

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8378 | 8371 | 6 | 8377 | 0 | 0 | 0 | 0.4779 |
| ETHUSDT | 8378 | 8372 | 6 | 8378 | 0 | 0 | 0 | 0.8146 |
| SOLUSDT | 8378 | 8372 | 6 | 8378 | 0 | 1 | 1 | 2.1381 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
