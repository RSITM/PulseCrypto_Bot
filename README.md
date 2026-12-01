# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8348
First observation: 2026-11-02T00:01:33.750000+00:00
Latest observation: 2026-12-01T02:51:24.866000+00:00
5-minute slots captured: 8348 of 8387 expected (99.53% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8313

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8348 | 8340 | 7 | 8347 | 0 | 0 | 0 | 0.0934 |
| ETHUSDT | 8348 | 8341 | 7 | 8348 | 0 | 0 | 0 | 0.502 |
| SOLUSDT | 8348 | 8341 | 7 | 8348 | 0 | 0 | 0 | 1.8128 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
