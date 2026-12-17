# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8414
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T06:16:28.800000+00:00
5-minute slots captured: 8414 of 8428 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8388

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8414 | 8408 | 5 | 8413 | 0 | 0 | 0 | 0.5434 |
| ETHUSDT | 8414 | 8409 | 5 | 8414 | 0 | 0 | 0 | 0.8732 |
| SOLUSDT | 8414 | 8409 | 5 | 8414 | 0 | 1 | 1 | 2.162 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
