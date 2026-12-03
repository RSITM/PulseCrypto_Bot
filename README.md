# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8460
First observation: 2026-11-04T00:01:30.435000+00:00
Latest observation: 2026-12-03T12:11:30.701000+00:00
5-minute slots captured: 8460 of 8499 expected (99.54% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8425

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8460 | 8453 | 6 | 8459 | 0 | 0 | 0 | 0.1088 |
| ETHUSDT | 8460 | 8454 | 6 | 8460 | 0 | 0 | 0 | 0.5302 |
| SOLUSDT | 8460 | 8454 | 6 | 8460 | 0 | 1 | 1 | 1.8438 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
