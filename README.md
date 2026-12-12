# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8539
First observation: 2026-11-13T00:01:20.782000+00:00
Latest observation: 2026-12-12T17:16:35.909000+00:00
5-minute slots captured: 8539 of 8560 expected (99.75% coverage); missing: 21
Trigger sources: schedule=26, workflow_dispatch=8513

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8539 | 8532 | 6 | 8538 | 0 | 0 | 0 | 0.4612 |
| ETHUSDT | 8539 | 8533 | 6 | 8539 | 0 | 0 | 0 | 0.8031 |
| SOLUSDT | 8539 | 8533 | 6 | 8539 | 0 | 1 | 1 | 2.1229 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
