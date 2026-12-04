# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8413
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T07:41:24.894000+00:00
5-minute slots captured: 8413 of 8445 expected (99.62% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8379

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8413 | 8404 | 8 | 8412 | 0 | 0 | 0 | 0.1503 |
| ETHUSDT | 8413 | 8405 | 8 | 8413 | 0 | 0 | 0 | 0.556 |
| SOLUSDT | 8413 | 8405 | 8 | 8413 | 0 | 1 | 1 | 1.8699 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
