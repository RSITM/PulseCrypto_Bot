# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8558
First observation: 2026-11-19T00:01:26.692000+00:00
Latest observation: 2026-12-18T18:16:38.889000+00:00
5-minute slots captured: 8558 of 8572 expected (99.84% coverage); missing: 14
Trigger sources: schedule=29, workflow_dispatch=8529

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8558 | 8552 | 5 | 8557 | 0 | 0 | 0 | 0.572 |
| ETHUSDT | 8558 | 8553 | 5 | 8558 | 0 | 0 | 0 | 0.9074 |
| SOLUSDT | 8558 | 8553 | 5 | 8558 | 0 | 1 | 1 | 2.1766 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
