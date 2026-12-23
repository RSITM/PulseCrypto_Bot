# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8600
First observation: 2026-11-24T00:01:27.908000+00:00
Latest observation: 2026-12-23T23:01:39.354000+00:00
5-minute slots captured: 8600 of 8629 expected (99.66% coverage); missing: 29
Trigger sources: schedule=29, workflow_dispatch=8571

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8600 | 8592 | 7 | 8599 | 0 | 0 | 0 | 0.6248 |
| ETHUSDT | 8600 | 8593 | 7 | 8600 | 0 | 2 | 1 | 0.9729 |
| SOLUSDT | 8600 | 8593 | 7 | 8600 | 0 | 2 | 2 | 2.1631 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
