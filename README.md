# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8406
First observation: 2026-11-14T00:01:35.728000+00:00
Latest observation: 2026-12-13T06:16:23.618000+00:00
5-minute slots captured: 8406 of 8428 expected (99.74% coverage); missing: 22
Trigger sources: schedule=23, workflow_dispatch=8383

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8406 | 8399 | 6 | 8405 | 0 | 0 | 0 | 0.472 |
| ETHUSDT | 8406 | 8400 | 6 | 8406 | 0 | 0 | 0 | 0.8118 |
| SOLUSDT | 8406 | 8400 | 6 | 8406 | 0 | 1 | 1 | 2.14 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
