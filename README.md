# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8597
First observation: 2026-11-16T00:01:28.270000+00:00
Latest observation: 2026-12-15T22:11:30.563000+00:00
5-minute slots captured: 8597 of 8619 expected (99.74% coverage); missing: 22
Trigger sources: schedule=25, workflow_dispatch=8572

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8597 | 8590 | 6 | 8596 | 0 | 0 | 0 | 0.4999 |
| ETHUSDT | 8597 | 8591 | 6 | 8597 | 0 | 0 | 0 | 0.834 |
| SOLUSDT | 8597 | 8591 | 6 | 8597 | 0 | 1 | 1 | 2.1447 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
