# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8495
First observation: 2026-11-07T00:01:21.862000+00:00
Latest observation: 2026-12-06T14:06:34.590000+00:00
5-minute slots captured: 8495 of 8522 expected (99.68% coverage); missing: 27
Trigger sources: schedule=34, workflow_dispatch=8461

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8495 | 8487 | 7 | 8494 | 0 | 0 | 0 | 0.3333 |
| ETHUSDT | 8495 | 8488 | 7 | 8495 | 0 | 0 | 0 | 0.668 |
| SOLUSDT | 8495 | 8488 | 7 | 8495 | 0 | 1 | 1 | 1.9987 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
