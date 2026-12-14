# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8444
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T09:26:34.113000+00:00
5-minute slots captured: 8444 of 8466 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8420

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8444 | 8437 | 6 | 8443 | 0 | 0 | 0 | 0.4757 |
| ETHUSDT | 8444 | 8438 | 6 | 8444 | 0 | 0 | 0 | 0.8135 |
| SOLUSDT | 8444 | 8438 | 6 | 8444 | 0 | 1 | 1 | 2.1366 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
