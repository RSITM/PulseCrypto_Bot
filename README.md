# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8537
First observation: 2026-11-21T00:01:27.749000+00:00
Latest observation: 2026-12-20T17:06:44.204000+00:00
5-minute slots captured: 8537 of 8558 expected (99.75% coverage); missing: 21
Trigger sources: schedule=31, workflow_dispatch=8506

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8537 | 8529 | 7 | 8536 | 0 | 0 | 0 | 0.5936 |
| ETHUSDT | 8537 | 8530 | 7 | 8537 | 0 | 1 | 0 | 0.9471 |
| SOLUSDT | 8537 | 8530 | 7 | 8537 | 0 | 2 | 2 | 2.1903 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
