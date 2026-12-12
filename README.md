# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8407
First observation: 2026-11-13T00:01:20.782000+00:00
Latest observation: 2026-12-12T06:16:34.576000+00:00
5-minute slots captured: 8407 of 8428 expected (99.75% coverage); missing: 21
Trigger sources: schedule=26, workflow_dispatch=8381

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8407 | 8400 | 6 | 8406 | 0 | 0 | 0 | 0.4655 |
| ETHUSDT | 8407 | 8401 | 6 | 8407 | 0 | 0 | 0 | 0.8054 |
| SOLUSDT | 8407 | 8401 | 6 | 8407 | 0 | 1 | 1 | 2.1255 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
