# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8337
First observation: 2026-11-26T00:01:35.159000+00:00
Latest observation: 2026-12-25T00:41:29.027000+00:00
5-minute slots captured: 8337 of 8361 expected (99.71% coverage); missing: 24
Trigger sources: schedule=28, workflow_dispatch=8309

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8337 | 8329 | 7 | 8336 | 0 | 1 | 0 | 0.6389 |
| ETHUSDT | 8337 | 8330 | 7 | 8337 | 0 | 2 | 1 | 0.9805 |
| SOLUSDT | 8337 | 8330 | 7 | 8337 | 0 | 2 | 2 | 2.1499 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
