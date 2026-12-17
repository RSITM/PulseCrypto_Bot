# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8378
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T03:16:38.890000+00:00
5-minute slots captured: 8378 of 8392 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8352

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8378 | 8372 | 5 | 8377 | 0 | 0 | 0 | 0.5444 |
| ETHUSDT | 8378 | 8373 | 5 | 8378 | 0 | 0 | 0 | 0.874 |
| SOLUSDT | 8378 | 8373 | 5 | 8378 | 0 | 1 | 1 | 2.1627 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
