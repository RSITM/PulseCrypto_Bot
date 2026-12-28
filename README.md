# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8592
First observation: 2026-11-29T00:01:28.107000+00:00
Latest observation: 2026-12-28T22:11:46.102000+00:00
5-minute slots captured: 8592 of 8619 expected (99.69% coverage); missing: 27
Trigger sources: schedule=29, workflow_dispatch=8563

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8592 | 8582 | 9 | 8591 | 0 | 1 | 0 | 0.6368 |
| ETHUSDT | 8592 | 8583 | 9 | 8592 | 0 | 2 | 1 | 0.9868 |
| SOLUSDT | 8592 | 8583 | 9 | 8592 | 0 | 2 | 2 | 2.1425 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
