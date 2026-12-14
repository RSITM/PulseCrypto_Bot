# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8615
First observation: 2026-11-15T00:01:36.934000+00:00
Latest observation: 2026-12-14T23:41:31.990000+00:00
5-minute slots captured: 8615 of 8637 expected (99.75% coverage); missing: 22
Trigger sources: schedule=25, workflow_dispatch=8590

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8615 | 8608 | 6 | 8614 | 0 | 0 | 0 | 0.4763 |
| ETHUSDT | 8615 | 8609 | 6 | 8615 | 0 | 0 | 0 | 0.8198 |
| SOLUSDT | 8615 | 8609 | 6 | 8615 | 0 | 1 | 1 | 2.1378 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
