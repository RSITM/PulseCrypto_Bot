# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8559
First observation: 2026-11-28T00:01:31.482000+00:00
Latest observation: 2026-12-27T19:16:39.014000+00:00
5-minute slots captured: 8559 of 8584 expected (99.71% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8530

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8559 | 8549 | 9 | 8558 | 0 | 1 | 0 | 0.6326 |
| ETHUSDT | 8559 | 8550 | 9 | 8559 | 0 | 2 | 1 | 0.9767 |
| SOLUSDT | 8559 | 8550 | 9 | 8559 | 0 | 2 | 2 | 2.1387 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
