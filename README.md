# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8326
First observation: 2026-11-04T00:01:30.435000+00:00
Latest observation: 2026-12-03T01:01:34.458000+00:00
5-minute slots captured: 8326 of 8365 expected (99.53% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8291

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8326 | 8319 | 6 | 8325 | 0 | 0 | 0 | 0.0962 |
| ETHUSDT | 8326 | 8320 | 6 | 8326 | 0 | 0 | 0 | 0.5264 |
| SOLUSDT | 8326 | 8320 | 6 | 8326 | 0 | 1 | 1 | 1.8351 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
