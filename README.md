# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8594
First observation: 2026-11-20T00:01:33.005000+00:00
Latest observation: 2026-12-19T21:41:32.249000+00:00
5-minute slots captured: 8594 of 8613 expected (99.78% coverage); missing: 19
Trigger sources: schedule=31, workflow_dispatch=8563

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8594 | 8587 | 6 | 8593 | 0 | 0 | 0 | 0.583 |
| ETHUSDT | 8594 | 8588 | 6 | 8594 | 0 | 1 | 0 | 0.9307 |
| SOLUSDT | 8594 | 8588 | 6 | 8594 | 0 | 2 | 2 | 2.1832 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
