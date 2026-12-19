# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8492
First observation: 2026-11-20T00:01:33.005000+00:00
Latest observation: 2026-12-19T13:11:25.562000+00:00
5-minute slots captured: 8492 of 8511 expected (99.78% coverage); missing: 19
Trigger sources: schedule=30, workflow_dispatch=8462

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8492 | 8485 | 6 | 8491 | 0 | 0 | 0 | 0.5849 |
| ETHUSDT | 8492 | 8486 | 6 | 8492 | 0 | 1 | 0 | 0.9319 |
| SOLUSDT | 8492 | 8486 | 6 | 8492 | 0 | 1 | 1 | 2.1859 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
