# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8599
First observation: 2026-12-02T00:01:26.940000+00:00
Latest observation: 2026-12-31T23:21:31.041000+00:00
5-minute slots captured: 8599 of 8633 expected (99.61% coverage); missing: 34
Trigger sources: schedule=28, workflow_dispatch=8571

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8599 | 8590 | 9 | 8599 | 0 | 1 | 0 | 0.6485 |
| ETHUSDT | 8599 | 8590 | 9 | 8599 | 0 | 2 | 2 | 1.0003 |
| SOLUSDT | 8599 | 8590 | 9 | 8599 | 0 | 1 | 1 | 2.1385 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
