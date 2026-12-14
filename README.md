# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8351
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T01:41:26.374000+00:00
5-minute slots captured: 8351 of 8373 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8327

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8351 | 8344 | 6 | 8350 | 0 | 0 | 0 | 0.4775 |
| ETHUSDT | 8351 | 8345 | 6 | 8351 | 0 | 0 | 0 | 0.8134 |
| SOLUSDT | 8351 | 8345 | 6 | 8351 | 0 | 1 | 1 | 2.1377 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
