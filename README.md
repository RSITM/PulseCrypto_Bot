# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8438
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T09:46:31.788000+00:00
5-minute slots captured: 8438 of 8470 expected (99.62% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8404

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8438 | 8429 | 8 | 8437 | 0 | 0 | 0 | 0.152 |
| ETHUSDT | 8438 | 8430 | 8 | 8438 | 0 | 0 | 0 | 0.5572 |
| SOLUSDT | 8438 | 8430 | 8 | 8438 | 0 | 1 | 1 | 1.873 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
