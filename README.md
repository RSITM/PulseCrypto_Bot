# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8337
First observation: 2026-11-06T00:01:21.051000+00:00
Latest observation: 2026-12-05T01:01:31.041000+00:00
5-minute slots captured: 8337 of 8365 expected (99.67% coverage); missing: 28
Trigger sources: schedule=34, workflow_dispatch=8303

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8337 | 8329 | 7 | 8336 | 0 | 0 | 0 | 0.2232 |
| ETHUSDT | 8337 | 8330 | 7 | 8337 | 0 | 0 | 0 | 0.5927 |
| SOLUSDT | 8337 | 8330 | 7 | 8337 | 0 | 1 | 1 | 1.9506 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
