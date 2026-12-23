# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8488
First observation: 2026-11-24T00:01:27.908000+00:00
Latest observation: 2026-12-23T13:41:31.265000+00:00
5-minute slots captured: 8488 of 8517 expected (99.66% coverage); missing: 29
Trigger sources: schedule=28, workflow_dispatch=8460

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8488 | 8480 | 7 | 8487 | 0 | 0 | 0 | 0.6298 |
| ETHUSDT | 8488 | 8481 | 7 | 8488 | 0 | 2 | 1 | 0.9752 |
| SOLUSDT | 8488 | 8481 | 7 | 8488 | 0 | 2 | 2 | 2.1647 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
