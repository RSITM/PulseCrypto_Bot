# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8621
First observation: 2026-11-19T00:01:26.692000+00:00
Latest observation: 2026-12-18T23:41:40.387000+00:00
5-minute slots captured: 8621 of 8637 expected (99.81% coverage); missing: 16
Trigger sources: schedule=29, workflow_dispatch=8592

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8621 | 8615 | 5 | 8620 | 0 | 0 | 0 | 0.5719 |
| ETHUSDT | 8621 | 8616 | 5 | 8621 | 0 | 0 | 0 | 0.91 |
| SOLUSDT | 8621 | 8616 | 5 | 8621 | 0 | 1 | 1 | 2.1748 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
