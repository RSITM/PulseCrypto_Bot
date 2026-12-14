# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8410
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T06:36:25.185000+00:00
5-minute slots captured: 8410 of 8432 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8386

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8410 | 8403 | 6 | 8409 | 0 | 0 | 0 | 0.4764 |
| ETHUSDT | 8410 | 8404 | 6 | 8410 | 0 | 0 | 0 | 0.8139 |
| SOLUSDT | 8410 | 8404 | 6 | 8410 | 0 | 1 | 1 | 2.1369 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
