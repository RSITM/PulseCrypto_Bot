# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8557
First observation: 2026-11-17T00:01:21.370000+00:00
Latest observation: 2026-12-16T18:11:41.605000+00:00
5-minute slots captured: 8557 of 8571 expected (99.84% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8531

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8557 | 8551 | 5 | 8556 | 0 | 0 | 0 | 0.5252 |
| ETHUSDT | 8557 | 8552 | 5 | 8557 | 0 | 0 | 0 | 0.8556 |
| SOLUSDT | 8557 | 8552 | 5 | 8557 | 0 | 1 | 1 | 2.1501 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
