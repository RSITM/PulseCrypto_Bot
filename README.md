# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8352
First observation: 2026-11-20T00:01:33.005000+00:00
Latest observation: 2026-12-19T01:26:35.987000+00:00
5-minute slots captured: 8352 of 8370 expected (99.78% coverage); missing: 18
Trigger sources: schedule=29, workflow_dispatch=8323

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8352 | 8345 | 6 | 8351 | 0 | 0 | 0 | 0.5889 |
| ETHUSDT | 8352 | 8346 | 6 | 8352 | 0 | 0 | 0 | 0.9289 |
| SOLUSDT | 8352 | 8346 | 6 | 8352 | 0 | 1 | 1 | 2.1907 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
