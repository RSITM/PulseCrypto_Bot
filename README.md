# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8399
First observation: 2026-11-07T00:01:21.862000+00:00
Latest observation: 2026-12-06T06:06:53.295000+00:00
5-minute slots captured: 8399 of 8426 expected (99.68% coverage); missing: 27
Trigger sources: schedule=33, workflow_dispatch=8366

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8399 | 8391 | 7 | 8398 | 0 | 0 | 0 | 0.3243 |
| ETHUSDT | 8399 | 8392 | 7 | 8399 | 0 | 0 | 0 | 0.6621 |
| SOLUSDT | 8399 | 8392 | 7 | 8399 | 0 | 1 | 1 | 1.9977 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
