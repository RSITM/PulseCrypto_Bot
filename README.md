# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8409
First observation: 2026-11-06T00:01:21.051000+00:00
Latest observation: 2026-12-05T07:01:34.073000+00:00
5-minute slots captured: 8409 of 8437 expected (99.67% coverage); missing: 28
Trigger sources: schedule=34, workflow_dispatch=8375

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8409 | 8401 | 7 | 8408 | 0 | 0 | 0 | 0.2548 |
| ETHUSDT | 8409 | 8402 | 7 | 8409 | 0 | 0 | 0 | 0.6105 |
| SOLUSDT | 8409 | 8402 | 7 | 8409 | 0 | 1 | 1 | 1.9608 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
