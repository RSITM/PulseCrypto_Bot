# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8321
First observation: 2026-12-04T00:01:27.678000+00:00
Latest observation: 2027-01-02T00:11:27.096000+00:00
5-minute slots captured: 8321 of 8355 expected (99.59% coverage); missing: 34
Trigger sources: schedule=28, workflow_dispatch=8293

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8321 | 8312 | 9 | 8321 | 0 | 1 | 0 | 0.6246 |
| ETHUSDT | 8321 | 8312 | 9 | 8321 | 0 | 2 | 2 | 0.9978 |
| SOLUSDT | 8321 | 8312 | 9 | 8321 | 0 | 1 | 1 | 2.1399 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
