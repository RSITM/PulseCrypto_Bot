# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8390
First observation: 2026-11-10T00:01:21.165000+00:00
Latest observation: 2026-12-09T05:16:26.947000+00:00
5-minute slots captured: 8390 of 8416 expected (99.69% coverage); missing: 26
Trigger sources: schedule=30, workflow_dispatch=8360

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8390 | 8380 | 9 | 8389 | 0 | 0 | 0 | 0.4063 |
| ETHUSDT | 8390 | 8381 | 9 | 8390 | 0 | 0 | 0 | 0.7312 |
| SOLUSDT | 8390 | 8381 | 9 | 8390 | 0 | 1 | 1 | 2.0709 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
