# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8610
First observation: 2026-11-28T00:01:31.482000+00:00
Latest observation: 2026-12-27T23:31:30.424000+00:00
5-minute slots captured: 8610 of 8635 expected (99.71% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8581

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8610 | 8600 | 9 | 8609 | 0 | 1 | 0 | 0.631 |
| ETHUSDT | 8610 | 8601 | 9 | 8610 | 0 | 2 | 1 | 0.9772 |
| SOLUSDT | 8610 | 8601 | 9 | 8610 | 0 | 2 | 2 | 2.1403 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
