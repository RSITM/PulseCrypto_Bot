# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8567
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T20:06:29.179000+00:00
5-minute slots captured: 8567 of 8594 expected (99.69% coverage); missing: 27
Trigger sources: schedule=29, workflow_dispatch=8538

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8567 | 8557 | 9 | 8566 | 0 | 1 | 0 | 0.6383 |
| ETHUSDT | 8567 | 8558 | 9 | 8567 | 0 | 2 | 1 | 0.9875 |
| SOLUSDT | 8567 | 8558 | 9 | 8567 | 0 | 2 | 2 | 2.1423 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
