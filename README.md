# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8345
First observation: 2026-11-16T00:01:28.270000+00:00
Latest observation: 2026-12-15T01:06:28.596000+00:00
5-minute slots captured: 8345 of 8366 expected (99.75% coverage); missing: 21
Trigger sources: schedule=24, workflow_dispatch=8321

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8345 | 8338 | 6 | 8344 | 0 | 0 | 0 | 0.4864 |
| ETHUSDT | 8345 | 8339 | 6 | 8345 | 0 | 0 | 0 | 0.8214 |
| SOLUSDT | 8345 | 8339 | 6 | 8345 | 0 | 1 | 1 | 2.1425 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
