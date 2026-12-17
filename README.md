# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8413
First observation: 2026-11-18T00:01:36.613000+00:00
Latest observation: 2026-12-17T06:11:22.533000+00:00
5-minute slots captured: 8413 of 8427 expected (99.83% coverage); missing: 14
Trigger sources: schedule=26, workflow_dispatch=8387

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8413 | 8407 | 5 | 8412 | 0 | 0 | 0 | 0.5435 |
| ETHUSDT | 8413 | 8408 | 5 | 8413 | 0 | 0 | 0 | 0.8733 |
| SOLUSDT | 8413 | 8408 | 5 | 8413 | 0 | 1 | 1 | 2.1621 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
