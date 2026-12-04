# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8394
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T06:06:32.217000+00:00
5-minute slots captured: 8394 of 8426 expected (99.62% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8360

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8394 | 8385 | 8 | 8393 | 0 | 0 | 0 | 0.148 |
| ETHUSDT | 8394 | 8386 | 8 | 8394 | 0 | 0 | 0 | 0.5551 |
| SOLUSDT | 8394 | 8386 | 8 | 8394 | 0 | 1 | 1 | 1.8688 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
