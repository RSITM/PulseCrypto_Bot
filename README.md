# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8604
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T23:12:02.247000+00:00
5-minute slots captured: 8604 of 8631 expected (99.69% coverage); missing: 27
Trigger sources: schedule=29, workflow_dispatch=8575

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8604 | 8594 | 9 | 8603 | 0 | 1 | 0 | 0.6361 |
| ETHUSDT | 8604 | 8595 | 9 | 8604 | 0 | 2 | 1 | 0.9864 |
| SOLUSDT | 8604 | 8595 | 9 | 8604 | 0 | 2 | 2 | 2.1431 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
