# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8326
First observation: 2026-11-08T00:01:26.350000+00:00
Latest observation: 2026-12-07T00:01:23.154000+00:00
5-minute slots captured: 8326 of 8353 expected (99.68% coverage); missing: 27
Trigger sources: schedule=30, workflow_dispatch=8296

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8326 | 8318 | 7 | 8325 | 0 | 0 | 0 | 0.3572 |
| ETHUSDT | 8326 | 8319 | 7 | 8326 | 0 | 0 | 0 | 0.6895 |
| SOLUSDT | 8326 | 8319 | 7 | 8326 | 0 | 1 | 1 | 2.0222 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
