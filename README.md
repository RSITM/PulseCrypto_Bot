# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8512
First observation: 2026-11-21T00:01:27.749000+00:00
Latest observation: 2026-12-20T14:56:36.026000+00:00
5-minute slots captured: 8512 of 8532 expected (99.77% coverage); missing: 20
Trigger sources: schedule=31, workflow_dispatch=8481

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8512 | 8504 | 7 | 8511 | 0 | 0 | 0 | 0.594 |
| ETHUSDT | 8512 | 8505 | 7 | 8512 | 0 | 1 | 0 | 0.9448 |
| SOLUSDT | 8512 | 8505 | 7 | 8512 | 0 | 2 | 2 | 2.1903 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
