# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8520
First observation: 2026-11-14T00:01:35.728000+00:00
Latest observation: 2026-12-13T15:46:32.810000+00:00
5-minute slots captured: 8520 of 8542 expected (99.74% coverage); missing: 22
Trigger sources: schedule=24, workflow_dispatch=8496

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8520 | 8513 | 6 | 8519 | 0 | 0 | 0 | 0.4684 |
| ETHUSDT | 8520 | 8514 | 6 | 8520 | 0 | 0 | 0 | 0.8094 |
| SOLUSDT | 8520 | 8514 | 6 | 8520 | 0 | 1 | 1 | 2.1367 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
