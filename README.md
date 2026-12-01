# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8362
First observation: 2026-11-02T00:01:33.750000+00:00
Latest observation: 2026-12-01T04:06:31.416000+00:00
5-minute slots captured: 8362 of 8402 expected (99.52% coverage); missing: 40
Trigger sources: schedule=35, workflow_dispatch=8327

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8362 | 8354 | 7 | 8361 | 0 | 0 | 0 | 0.0933 |
| ETHUSDT | 8362 | 8355 | 7 | 8362 | 0 | 0 | 0 | 0.5024 |
| SOLUSDT | 8362 | 8355 | 7 | 8362 | 0 | 0 | 0 | 1.8138 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
