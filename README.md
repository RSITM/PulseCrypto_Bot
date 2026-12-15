# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8361
First observation: 2026-11-16T00:01:28.270000+00:00
Latest observation: 2026-12-15T02:26:29.938000+00:00
5-minute slots captured: 8361 of 8382 expected (99.75% coverage); missing: 21
Trigger sources: schedule=24, workflow_dispatch=8337

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8361 | 8354 | 6 | 8360 | 0 | 0 | 0 | 0.4861 |
| ETHUSDT | 8361 | 8355 | 6 | 8361 | 0 | 0 | 0 | 0.8216 |
| SOLUSDT | 8361 | 8355 | 6 | 8361 | 0 | 1 | 1 | 2.1429 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
