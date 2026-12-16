# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8339
First observation: 2026-11-17T00:01:21.370000+00:00
Latest observation: 2026-12-16T00:01:22.521000+00:00
5-minute slots captured: 8339 of 8353 expected (99.83% coverage); missing: 14
Trigger sources: schedule=25, workflow_dispatch=8314

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8339 | 8333 | 5 | 8338 | 0 | 0 | 0 | 0.5153 |
| ETHUSDT | 8339 | 8334 | 5 | 8339 | 0 | 0 | 0 | 0.8463 |
| SOLUSDT | 8339 | 8334 | 5 | 8339 | 0 | 1 | 1 | 2.1508 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
