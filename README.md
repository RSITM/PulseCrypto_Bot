# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8591
First observation: 2026-11-28T00:01:31.482000+00:00
Latest observation: 2026-12-27T21:56:35.337000+00:00
5-minute slots captured: 8591 of 8616 expected (99.71% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8562

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8591 | 8581 | 9 | 8590 | 0 | 1 | 0 | 0.6314 |
| ETHUSDT | 8591 | 8582 | 9 | 8591 | 0 | 2 | 1 | 0.9763 |
| SOLUSDT | 8591 | 8582 | 9 | 8591 | 0 | 2 | 2 | 2.1392 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
