# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8445
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T08:51:27.755000+00:00
5-minute slots captured: 8445 of 8459 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8419

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8445 | 8439 | 5 | 8444 | 0 | 0 | 0 | 0.5433 |
| ETHUSDT | 8445 | 8440 | 5 | 8445 | 0 | 0 | 0 | 0.8725 |
| SOLUSDT | 8445 | 8440 | 5 | 8445 | 0 | 1 | 1 | 2.1611 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
