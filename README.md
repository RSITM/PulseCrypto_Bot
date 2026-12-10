# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8390
First observation: 2026-11-11T00:01:28.366000+00:00
Latest observation: 2026-12-10T05:16:30.570000+00:00
5-minute slots captured: 8390 of 8416 expected (99.69% coverage); missing: 26
Trigger sources: schedule=28, workflow_dispatch=8362

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8390 | 8380 | 9 | 8389 | 0 | 0 | 0 | 0.437 |
| ETHUSDT | 8390 | 8381 | 9 | 8390 | 0 | 0 | 0 | 0.7636 |
| SOLUSDT | 8390 | 8381 | 9 | 8390 | 0 | 1 | 1 | 2.0889 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
