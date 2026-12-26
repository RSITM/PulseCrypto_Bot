# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8519
First observation: 2026-11-27T00:01:27.827000+00:00
Latest observation: 2026-12-26T15:51:44.986000+00:00
5-minute slots captured: 8519 of 8543 expected (99.72% coverage); missing: 24
Trigger sources: schedule=31, workflow_dispatch=8488

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8519 | 8510 | 8 | 8518 | 0 | 1 | 0 | 0.6336 |
| ETHUSDT | 8519 | 8511 | 8 | 8519 | 0 | 2 | 1 | 0.9788 |
| SOLUSDT | 8519 | 8511 | 8 | 8519 | 0 | 2 | 2 | 2.1402 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
