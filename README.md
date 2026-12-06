# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8421
First observation: 2026-11-07T00:01:21.862000+00:00
Latest observation: 2026-12-06T07:56:36.203000+00:00
5-minute slots captured: 8421 of 8448 expected (99.68% coverage); missing: 27
Trigger sources: schedule=33, workflow_dispatch=8388

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8421 | 8413 | 7 | 8420 | 0 | 0 | 0 | 0.3261 |
| ETHUSDT | 8421 | 8414 | 7 | 8421 | 0 | 0 | 0 | 0.6625 |
| SOLUSDT | 8421 | 8414 | 7 | 8421 | 0 | 1 | 1 | 1.9979 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
