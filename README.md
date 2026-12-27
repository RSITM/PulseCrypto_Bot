# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8575
First observation: 2026-11-28T00:01:31.482000+00:00
Latest observation: 2026-12-27T20:36:26.171000+00:00
5-minute slots captured: 8575 of 8600 expected (99.71% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8546

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8575 | 8565 | 9 | 8574 | 0 | 1 | 0 | 0.632 |
| ETHUSDT | 8575 | 8566 | 9 | 8575 | 0 | 2 | 1 | 0.976 |
| SOLUSDT | 8575 | 8566 | 9 | 8575 | 0 | 2 | 2 | 2.1383 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
