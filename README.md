# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8402
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T06:11:46.277000+00:00
5-minute slots captured: 8402 of 8427 expected (99.7% coverage); missing: 25
Trigger sources: schedule=29, workflow_dispatch=8373

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8402 | 8392 | 9 | 8401 | 0 | 1 | 0 | 0.6472 |
| ETHUSDT | 8402 | 8393 | 9 | 8402 | 0 | 2 | 1 | 0.9916 |
| SOLUSDT | 8402 | 8393 | 9 | 8402 | 0 | 2 | 2 | 2.1423 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
